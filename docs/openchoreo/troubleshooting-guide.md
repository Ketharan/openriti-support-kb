# OpenChoreo troubleshooting guide: control plane, workflow plane, data plane

For support engineers. OpenChoreo 1.3.x.
---

## 0. The big picture

### 0.1 How a request moves through the planes

Every action a user takes in the portal or with `occ` follows the same path. The API server is the
front door. It checks the token and the permission, then writes a custom resource (CR). The
controller-manager watches that CR and does the real work. When the work has to happen on another
plane, the controller-manager sends it through the cluster-gateway to the agent that runs on that plane.

```
  user (portal / occ)
        |
        v
  [Envoy public gateway]  gateway-default            . . . . . . . . . . . . . . . . . . CONTROL PLANE
        |                                                                                  namespace
        v                                                                        openchoreo-control-plane
  [openchoreo-api]  checks token + permission, writes the CR, logs ACCESS-LOG / AUDIT-LOG
        |
        |  writes CR (Component, WorkflowRun, ReleaseBinding, ...)
        v
  [Kubernetes API of the control plane]  <--- the CR and its status.conditions live here
        ^
        |  watches the CR, renders, updates status
  [controller-manager]
        |
        |  "apply these resources on plane X"
        v
  [cluster-gateway]  hub; agents connect to it from the other planes
        |                                      |
        |  tunnel (requestId gw-...)           |  tunnel (requestId gw-...)
        v                                      v
  [cluster-agent-workflowplane]            [cluster-agent-dataplane]           . . . OTHER PLANES
        |                                      |
        v                                      v
  Argo Workflow -> build pods               Deployments, Services, HTTPRoutes, ...
  (namespace workflows-<org>)               (namespace dp-<org>-<project>-<env>-<hash>)
```

Three things about this picture matter for troubleshooting:

1. **The API server only sees the request.** It accepts or rejects it. If it accepts, it writes the
   CR and answers 2xx. Anything that fails after that does not show up as an API error. It shows up
   in the CR's `status.conditions` and in the controller-manager log.
2. **The request id does not travel.** The API server gives each request an id and logs it in its
   access log and audit record. It does not return the id to the user, and it does not pass it to
   the controller-manager or the cluster-gateway. The cluster-gateway makes its own ids (`gw-...`).
   So we pivot on the resource name and the time, not on the request id, as soon as we leave the
   API server.
3. **Agents dial in, not out.** The cluster-gateway never connects to a plane. The agent on the plane
   opens the connection to the cluster-gateway. If a plane is "not connected", look at the agent on
   that plane and at the cluster-gateway, in that order.

### 0.2 Which log answers which question

| The question | Where the answer is | Section |
|---|---|---|
| Was the request accepted? What status came back? | `openchoreo-api` access log | 1.3 |
| Who did what, and was it allowed? | audit log (`occ auditlogs`, portal Audit Logs page) | 1.3, Appendix A |
| Request accepted, but nothing happened | the CR's `status.conditions`, then `controller-manager` | 1.4 S2 |
| Controller tried, but the other plane said no | `controller-manager` ERROR, then `cluster-gateway`, then the agent | 1.4 S3 |
| Build created but no Argo Workflow / build never starts | `WorkflowRun` conditions, `controller-manager`, workflow-plane agent | 2.3 |
| Build runs but fails | Argo `Workflow` status, step logs (`occ workflowrun logs`) | 2.3 S5 |
| Deployment shows an error / pod not healthy | `ReleaseBinding` conditions, `controller-manager`, data-plane agent, the pod | 3.3 |
| A plane shows "not connected" | the plane's `cluster-agent-*`, then `cluster-gateway` | 2.3 S6, 3.3 S9 |
| Portal shows old data after a change | `event-forwarder`, then `backstage` | Appendix B |
| Platform Logs / Audit Logs page is empty | observability plane: `fluent-bit` config, `observer` | Appendix B, open items |

### 0.3 The two tools

**`occ`** works from any laptop with a login. Two commands give logs:

```
occ cop logs default [filters]              # platform logs: raw container logs of any pod the collector sees
occ auditlogs [filters]                     # who did what through the API
occ workflowrun logs <run> -n <org>         # build step logs
```

`occ cop logs` needs the cluster-scoped `platformlogs:view` action; `occ auditlogs` needs
`auditlogs:view`. On the VM the `platform-engineer` and `admin` roles have both. `developer` and `sre`
have neither **(run)**: `kubectl get clusterauthzrole platform-engineer -o json | jq '.spec.actions'`.

**`kubectl`** works when you have the kubeconfig of the plane. The container names matter:

| Deployment | Container | Namespace |
|---|---|---|
| `openchoreo-api` | `api-server` | `openchoreo-control-plane` |
| `controller-manager` | `manager` | `openchoreo-control-plane` |
| `cluster-gateway` | `cluster-gateway` | `openchoreo-control-plane` |
| `cluster-agent-workflowplane` | (single container) | `openchoreo-workflow-plane` |
| `argo-workflow-controller` | (single container) | `openchoreo-workflow-plane` |
| `cluster-agent-dataplane` | (single container) | `openchoreo-data-plane` |

All of these names were read from the VM **(run)**: `kubectl get deploy -A`.

---

## 1. Control plane

### 1.1 Diagram

```
                     +---------------------------------------------------------------+
  portal / occ ----> | gateway-default (Envoy)                                        |
                     |   TLS, routing to api./console./thunder. hosts                 |
                     |   no access log, replaces any client X-Request-ID              |
                     +------------------------------+--------------------------------+
                                                    |
                                                    v
                     +---------------------------------------------------------------+
                     | openchoreo-api  (container api-server)                        |
                     |   1. validate token (Thunder JWKS)                             |
                     |   2. check permission (authz roles + bindings)                 |
                     |   3. validate body, write/read the CR                          |
                     |   logs: ACCESS-LOG (every call), AUDIT-LOG (every write)       |
                     +------------------------------+--------------------------------+
                                                    |  CR written
                                                    v
                     +---------------------------------------------------------------+
                     | controller-manager  (container manager)                       |
                     |   one reconciler per CR kind: component, componentrelease,    |
                     |   releasebinding, renderedrelease, workflowrun, ...           |
                     |   renders templates, sets status.conditions                   |
                     +------------------------------+--------------------------------+
                                                    |  apply on plane X
                                                    v
                     +---------------------------------------------------------------+
                     | cluster-gateway                                               |
                     |   holds the connections from every plane agent                |
                     |   proxies k8s calls to them, one gw-<id> per call             |
                     +---------------------------------------------------------------+
                                        ^                       ^
                              agent on workflow plane     agent on data plane

  also in the control plane:  event-forwarder (CR change -> webhook -> backstage)
                              backstage (the portal)
                              kgateway (controller that configures gateway-default)
```

The Envoy gateway and the cluster-gateway are different things. The first one is the public entry.
The second one is the hub for the plane agents. When someone says "the gateway" ask which one.

### 1.2 Components and the failures that land in their logs

| Component | What it does | What failure lands here | Log format and the field to grep |
|---|---|---|---|
| `openchoreo-api` | front door; token, permission, validation; writes CRs | every 401, 403, 404, 409, 422, 5xx a user sees; build trigger refused; deploy request refused | JSON. `msg` is `ACCESS-LOG`, `AUDIT-LOG` or a handler message. Grep `request_id`, `path`, `status` |
| `controller-manager` | watches CRs, renders, applies to planes, writes `status.conditions` | request was accepted but nothing happened; `RenderingFailed`; `ResourceApplyFailed`; WorkflowRun never starts | text, tab separated: `<time>  LEVEL  message  {json}`. Grep the resource `name`, then `reconcileID` |
| `cluster-gateway` | hub for plane agents; proxies k8s calls | plane "not connected"; apply reached the plane and the plane's k8s API said no | JSON. `requestId: gw-...`, `planeType`, `planeID`, `path`, `method`, `statusCode` |
| `event-forwarder` | sends CR changes to Backstage as webhooks | portal shows old data | JSON. `url`, `kind`, `name`, `attempt`, `error` |
| `backstage` | the portal | portal page errors | JSON (winston). `level`, `message`, `status`. No request id |


### 1.3 Finding the request in the API server

Start here for any "I clicked and got an error" report. We need three things from the user: roughly
when, what they did (the page or the `occ` command), and who they were logged in as.

**Step 1. Find the failed call in the access log.** Filter by time and status, then by path.

```bash
# (run) all non-2xx calls in the last 6 hours
kubectl logs -n openchoreo-control-plane deploy/openchoreo-api -c api-server --since=6h \
  | jq -c 'select(.msg=="ACCESS-LOG" and .status>=400) | {time,status,method,path,user_agent,request_id}'
```

Sample query output:

```
{"time":"2026-12-09T16:52:17.938968382Z","status":401,"method":"POST","path":"/api/v1/namespaces/boutique/workflowruns","user_agent":"cs-cheatsheet-probe","request_id":"b989a858-a13f-4e34-b905-05e10ffa5b48"}
{"time":"2026-12-09T16:01:46.918653631Z","status":409,"method":"POST","path":"/api/v1/namespaces/boutique/workloads","user_agent":"curl/8.19.0","request_id":"63f6e333-286c-4ac2-9550-4a0a74ccdd28"}
```

Same thing with OpenChoreo CLI

```bash
occ cop logs default --pod-namespace openchoreo-control-plane --container api-server --since 6h -o json \
  | jq -r '.log' | jq -c 'select(.msg=="ACCESS-LOG" and .status>=400) | {time,status,method,path,request_id}'
```

**Step 2. Pull everything with that request id.** Only the API server has it. You get the access log line, the audit record (if it was a write).

```bash
# (run)
RID=63f6e333-286c-4ac2-9550-4a0a74ccdd28
kubectl logs -n openchoreo-control-plane deploy/openchoreo-api -c api-server --since=24h | grep "$RID"
```

### 1.4 Scenarios

Each scenario has the same shape: what the user sees, where to look first, the commands, what the
log looks like, and the usual causes.

#### S1. The API server rejected the request

**User sees:** an error straight away. In the portal a red toast; with `occ` a message such as
`You do not have permission to perform this operation` or `Workflow not found`.

**Where to look first:** the API access log (section 1.3, step 1). Nothing was written, so the
controller-manager, the cluster-gateway and the other planes have nothing about it.

**What the status code means for a build trigger** (`POST .../workflowruns`):

| Status | Error body | Audit `result` | Handler log line in the same second | Usual cause |
|---|---|---|---|---|
| 401 | `MISSING_TOKEN` | none (not audited) | none | token expired, `occ login` needed, portal session dead |
| 403 | `You do not have permission...` | `denied` | none | role binding missing `workflowrun:create` |
| 404 | `Workflow not found` | `failure` | `WARN Referenced workflow not found` | the component's workflow name points at nothing |
| 409 | conflict | `failure` | `WARN Workflow run already exists` | double click, retry with the same run name |
| 400 / 422 | validation message | `failure` | `ERROR Failed to convert create request` | bad body from a script |

#### S2. The API accepted the request, but nothing happened

**User sees:** the portal said OK, but the build never starts or the deployment never changes.

**Where to look first:** the CR's `status.conditions`. Then the controller-manager, filtered by the
resource name and the time of the request.

**Step 1. Confirm the API accepted it.** Access log shows 200 or 201 and, for a write, the audit
record names the resource:

```bash
# (run) the real trigger of build business-portal-1796830330703
kubectl logs -n openchoreo-control-plane deploy/openchoreo-api -c api-server --since=72h \
  | grep AUDIT-LOG | jq -c 'select(.resource.name=="business-portal-1796830330703") | {event_time,result,action,request_id,actor:.actor.id}'
{"event_time":"2026-12-09T15:30:34.14290948Z","result":"success","action":"create_workflow_run","request_id":"01a25b6d-861e-7b39-b32e-463393599031","actor":"admin@estore.com"}
```

**Step 2. Read the CR's conditions.** This is faster than any log and usually names the problem.

```bash
# (run) one line per condition
kubectl get workflowrun -n boutique business-portal-1796830330703 \
  -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}: {.message}{"\n"}{end}'
kubectl get releasebinding -n boutique insights-api-production-us \
  -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}: {.message}{"\n"}{end}'
```

The reasons the controllers can write (from `controller_conditions.go` at `v1.3.4`):

| CR | Reasons that mean "stuck in the control plane" | Reasons that mean "the other plane failed" |
|---|---|---|
| `WorkflowRun` | `WorkflowPending`, `WorkflowResolutionFailed`, `WorkflowPlaneNotFound`, `WorkflowPlaneResolutionFailed`, `ComponentValidationFailed`, `WorkflowRenderingFailed` | `WorkflowFailed` (Argo ran it and it failed, section 2) |
| `ReleaseBinding` | `ComponentReleaseNotFound`, `EnvironmentNotFound`, `DataPlaneNotFound`, `DataPlaneNotConfigured`, `ComponentNotFound`, `ProjectNotFound`, `InvalidReleaseConfiguration`, `RenderingFailed`, `ReleaseOwnershipConflict` | `ResourceApplyFailed`, `ResourcesNotReady`, `ResourcesDegraded` (section 3) |

**Step 3. Read the controller-manager for that resource.** Pivot on the name and the time. The id
to follow from here on is `reconcileID`, one per reconcile loop.

```bash
# (run) everything about one resource, in a time window
kubectl logs -n openchoreo-control-plane deploy/controller-manager -c manager --since=72h \
  | grep '"name": "promotions"' | awk '$1>="2026-12-09T14:30:49Z" && $1<="2026-12-09T14:31:10Z"'
2026-12-09T14:30:49Z  INFO  Reconciling Component  {"controller": "component", "namespace": "boutique", "name": "promotions", "reconcileID": "f6948f8f-13fb-4966-a886-88d2396658a4", "componentType": "deployment/service"}
2026-12-09T14:30:49Z  INFO  ComponentRelease hash diff detected, creating new release  {... "reconcileID": "f6948f8f-...", "oldHash": "7c855d75d6", ...}
2026-12-09T14:30:49Z  INFO  ComponentRelease updated to restore correct content  {... "name": "promotions-9fbffb694", "hash": "9fbffb694"}

# (run) only the errors
kubectl logs -n openchoreo-control-plane deploy/controller-manager -c manager --since=1h | awk -F'\t' '$2=="ERROR"'
```


Same through `occ` **(needs `platformlogs:view` permissions)**:

```bash
occ cop logs default --pod-namespace openchoreo-control-plane --container manager --search business-portal-1796830330703 --since 6h
occ cop logs default --pod-namespace openchoreo-control-plane --container manager --level ERROR --since 1h
```

#### S3. The controller tried, but the other plane said no

**User sees:** the CR stays `Ready=False` with `ResourceApplyFailed`, or the build is "Pending" for
ever.

**Where to look first:** the controller-manager ERROR line names the resource that failed and the
target plane. Then the cluster-gateway shows the call going out, and the agent on the plane shows
it arriving and what the plane's Kubernetes API answered.

The `insights-api` deployment to `production-us` **(run)**:

```
$ kubectl get releasebinding -n boutique insights-api-production-us \
    -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}: {.message}{"\n"}{end}'
ReleaseSynced=True ReleaseSynced: Dataplane Release "insights-api-production-us" is up to date (...)
Ready=False ResourceApplyFailed: Failed to apply resources to target plane: failed to apply resource agentgatewaybackend-insights-api-production-us-c884d05a: agentgatewaybackends.agentgateway.dev "insights-api-production-us-fa7da87b-insights-api-mcp-federation" not found

$ kubectl logs -n openchoreo-control-plane deploy/controller-manager -c manager --since=48h | grep ERROR | grep insights-api-production-us | tail -1
2026-12-09T16:47:20Z  ERROR  Failed to apply resources to target plane  {"controller": "renderedrelease", "namespace": "boutique", "name": "insights-api-production-us", "reconcileID": "71ceee20-eff2-4b8a-9031-c2194f12748b", "targetPlane": "dataplane", "error": "failed to apply resource agentgatewaybackend-...: agentgatewaybackends.agentgateway.dev \"...\" not found"}

$ kubectl logs -n openchoreo-control-plane deploy/cluster-gateway --since=3h | grep insights-api-production-us-fa7da87b | tail -1
{"time":"2026-12-09T16:47:20.130789301Z","level":"INFO","msg":"HTTP proxy request received","requestId":"gw-8bf2c69faa0b9f3f","planeType":"dataplane","planeID":"default","target":"k8s","path":"/apis/agentgateway.dev/v1alpha1/namespaces/dp-boutique-insights-production-u-f85c4bc6/agentgatewaybackends/insights-api-production-us-fa7da87b-insights-api-mcp-federation","method":"PATCH"}

$ kubectl logs -n openchoreo-data-plane deploy/cluster-agent-dataplane --since=2h | grep insights-api-production-us | tail -1
{"time":"2026-12-09T16:47:20.131035082Z","level":"INFO","msg":"agent routing request to backend","component":"router","requestId":"gw-8bf2c69faa0b9f3f","target":"k8s","method":"PATCH","path":"...","url":"https://10.43.0.1:443/apis/agentgateway.dev/v1alpha1/..."}
```

How to read it: the controller wanted to apply an `AgentgatewayBackend`. The call went through the
cluster-gateway as `gw-8bf2c69faa0b9f3f`, the data-plane agent passed it to the data plane's
Kubernetes API, and that API said "not found". So the data plane is missing the
`agentgateway.dev` CRD or the referenced object. The `gw-` id is the same on both sides, which is
how you match the gateway line with the agent line. The controller retries every few minutes, so
the same ERROR repeats.

The one-line form for any resource:

```bash
# (run) controller -> gateway -> agent, by resource name
NAME=insights-api-production-us
kubectl logs -n openchoreo-control-plane deploy/controller-manager -c manager --since=6h | grep ERROR | grep "$NAME" | tail -3
kubectl logs -n openchoreo-control-plane deploy/cluster-gateway --since=6h | grep "$NAME" | jq -c '{time,requestId,planeType,method,path,statusCode}' | tail -3
kubectl logs -n openchoreo-data-plane deploy/cluster-agent-dataplane --since=6h | grep "$NAME" | tail -3
```

Same through `occ`:

```bash
occ cop logs default --pod-namespace openchoreo-control-plane --container cluster-gateway --search "$NAME" --since 6h
occ cop logs default -l openchoreo.dev/plane=dataplane --search "$NAME" --since 6h
```

**Usual causes:** a CRD missing on the plane, RBAC of the agent's service account, the agent not
connected (then the controller error says so and the gateway has no `HTTP proxy request received`
line for it), a namespace on the plane that does not exist yet.

### 1.5 Filtering the same thing in the portal

Left for the portal walkthrough. The fields to filter on are the ones above: `request_id` and
`path` for the API server, resource `name` and `reconcileID` for the controller-manager,
`requestId` (`gw-...`) and `planeType` for the cluster-gateway.

---

## 2. Workflow plane

### 2.1 Diagram

```
  CONTROL PLANE                                        WORKFLOW PLANE  (namespace openchoreo-workflow-plane)

  openchoreo-api                                       cluster-agent-workflowplane
    POST .../workflowruns  --> WorkflowRun CR            |  dialled in to cluster-gateway
                                   |                     |  passes k8s calls to the plane's API server
  controller-manager               |                     v
    workflowrun reconciler <-------+                   Kubernetes API of the workflow plane
      1. resolve the Workflow (template)                 |
      2. find the workflow plane for the org             |   namespace workflows-<org>
      3. render the Argo Workflow                        |     Workflow <run-name>          (Argo CR)
      4. make sure namespace, SA, Role exist   --------> |     pod <run>-checkout-<hash>
      5. apply the Argo Workflow               (via      |     pod <run>-build-image-<hash>
      6. watch it, copy phase and tasks back    gateway) |
                                                         v
  cluster-gateway  (gw-<id> per call)                  argo-workflow-controller
                                                         runs the pods, sets Workflow.status
```

### 2.2 Components

| Component | What it does | What failure lands here | Log format |
|---|---|---|---|
| `controller-manager` (control plane, `workflowrun` reconciler) | turns the WorkflowRun into an Argo Workflow on the plane; copies the result back | run never starts; conditions `WorkflowPlaneNotFound`, `WorkflowRenderingFailed`, ... | text; grep the run name, messages `created run resource`, `failed to apply rendered run resource`, `Workflow completed` |
| `cluster-agent-workflowplane` | the plane's end of the tunnel | plane not connected; Argo API rejected the Workflow | JSON; `requestId: gw-...`, `path` contains `argoproj.io` |
| `argo-workflow-controller` | runs the Workflow as pods | step pod failed, image pull, timeouts | `time= level= msg=` text; grep `workflow=<run>` |
| step pods in `workflows-<org>` | checkout, build, push | the actual build error | the tool's own output; `occ workflowrun logs` reads it |

### 2.3 Scenarios

#### S4. WorkflowRun exists, but no Argo Workflow appears

**User sees:** build stays "Pending" in the portal; `occ workflowrun get <run> -n <org>` shows no
tasks.

**Where to look first:** the WorkflowRun conditions. Then the controller-manager for the run name.
The gateway and the agent only matter once the controller has got as far as applying the Workflow.

```bash
# conditions on the run
kubectl get workflowrun -n boutique <run> -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}: {.message}{"\n"}{end}'
# is there an Argo Workflow for it?  (run) a missing one answers:
kubectl get workflow -n workflows-boutique <run>
Error from server (NotFound): workflows.argoproj.io "<run>" not found
# what the controller did with it
kubectl logs -n openchoreo-control-plane deploy/controller-manager -c manager --since=1h | grep '<run>'
```

What the reasons mean:

| Condition reason | Controller log message | Meaning |
|---|---|---|
| `WorkflowResolutionFailed` (or a not-found condition) | `failed to resolve Workflow` | the component's `spec.workflow.name` points at no Workflow / ClusterWorkflow, or it could not be read |
| `WorkflowPlaneNotFound` | `No workflow plane found for workflow` | no WorkflowPlane / ClusterWorkflowPlane for the org |
| `WorkflowPlaneResolutionFailed` | `failed to get workflow plane` | the plane CR exists but could not be read |
| unchanged (stays `WorkflowPending`) | `failed to get workflow plane client` | the controller could not get a client to the plane through the gateway. No condition is written for this; the log line is the only sign. Usual cause: agent not connected (S6) |
| `ComponentValidationFailed` | | component inputs do not pass the workflow's schema |
| `WorkflowRenderingFailed` | `failed to render workflow`, `failed to resolve externalRefs`, `failed to extract namespace from rendered resource` | template or externalRef error |
| unchanged (stays `WorkflowPending`) | `failed to ensure prerequisite resources`, `failed to apply rendered resources`, `failed to apply rendered run resource` | the apply on the plane failed; continue to the gateway and agent as in S3 |

Same through `occ`:

```bash
occ workflowrun get <run> -n boutique
occ cop logs default --pod-namespace openchoreo-control-plane --container manager --search <run> --since 1h
```

#### S5. The build runs and fails

**User sees:** build "Failed" in the portal.

**Where to look first:** `occ workflowrun logs`. It prints the step output, which is where the
real error is. Everything else below is for when that is not enough.

Real failed build on the VM, `business-portal-1796875098814`, 2026-12-10 03:56 UTC **(run)**:

```
$ kubectl get workflowrun -n boutique business-portal-1796875098814 \
    -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}: {.message}{"\n"}{end}'
WorkflowCompleted=True WorkflowFailed: Workflow has completed with failure
WorkflowRunning=False WorkflowRunning: Argo Workflow running has completed
WorkflowFailed=True WorkflowFailed: Workflow execution failed

$ kubectl get workflowrun -n boutique business-portal-1796875098814 -o json | jq -c '.status.tasks[] | {name,phase}'
{"name":"checkout-source","phase":"Succeeded"}
{"name":"build-image","phase":"Failed"}

$ kubectl get workflowrun -n boutique business-portal-1796875098814 -o json | jq -c .status.runReference
{"apiVersion":"argoproj.io/v1alpha1","kind":"Workflow","name":"business-portal-1796875098814","namespace":"workflows-boutique"}
```

So the control plane already tells us which step failed and where the Argo Workflow lives. Now the
workflow plane:

```
$ kubectl get workflow -n workflows-boutique business-portal-1796875098814 -o json \
    | jq -c '.status.nodes[] | select(.phase=="Failed") | {name,type,phase,message}'
{"name":"business-portal-1796875098814","type":"Steps","phase":"Failed","message":"child 'business-portal-1796875098814-3610605615' failed"}
{"name":"business-portal-1796875098814[1].build-image","type":"Pod","phase":"Failed","message":"main: Error (exit code 1)"}

$ kubectl logs -n openchoreo-workflow-plane deploy/argo-workflow-controller --since=4h \
    | grep workflow=business-portal-1796875098814 | grep -i fail | head -1
time=2026-12-10T03:57:12.502Z level=INFO msg="Pod failed" namespace=workflows-boutique workflow=business-portal-1796875098814 message="main: Error (exit code 1)" displayName=build-image pod=business-portal-1796875098814-build-image-3610605615

$ kubectl get pods -n workflows-boutique -l workflows.argoproj.io/workflow=business-portal-1796875098814
NAME                                                   READY   STATUS      RESTARTS   AGE
business-portal-1796875098814-build-image-3610605615   0/2     Error       0          125m
business-portal-1796875098814-checkout-414793616       0/2     Completed   0          125m
```

The step's own output is in the `main` container of the failed pod:

```bash
# (run; the two Argo side containers init/wait only say "Main container completed")
kubectl logs -n workflows-boutique business-portal-1796875098814-build-image-3610605615 -c main --tail=50
# the same, without a kubeconfig (unverified live; needs workflowrun:view)
occ workflowrun logs business-portal-1796875098814 -n boutique
```

`occ workflowrun logs` reads live logs from the workflow plane while the run is active and archived
logs from the observer after it finishes (its own `--help` says so). Flags: `-n`, `-f`, `--since`.

**Usual causes:** the build tool exits non-zero (compile error, test failure, Dockerfile), image
pull of the builder image, registry push credentials (`<run>-registry-push-secret` is an
ExternalSecret the agent fetches, seen in its log on the VM), timeouts.

#### S6. The workflow plane is not connected

**User sees:** every build in the org stays Pending with no condition change; the controller
logs `failed to get workflow plane client` for each run.

**Where to look first:** the plane CR's `status.agentConnection`. Then the agent pod on the plane.
Then the cluster-gateway.

```bash
# (run) the control plane's view
kubectl get clusterworkflowplane default -o jsonpath='{.status.agentConnection}{"\n"}'
# the plane's view: is the agent running, did it restart?
kubectl get pods -n openchoreo-workflow-plane
kubectl logs -n openchoreo-workflow-plane deploy/cluster-agent-workflowplane --since=1h | grep -i -E 'connect|GOAWAY|failed'
# the hub's view
kubectl logs -n openchoreo-control-plane deploy/cluster-gateway --since=1h | grep -i -E 'registered|unregistered|rejected'
```


| Side | Message | Meaning |
|---|---|---|
| agent | `connecting to control plane` ... `connected to control plane` | normal start |
| agent | `connection failed` / `connection lost, reconnecting` | gateway unreachable: URL, TLS, network policy |
| agent | `received GOAWAY from gateway, reconnecting` | gateway restarted or drained; normal during an upgrade |
| gateway | `agent registered` / `agent unregistered` | normal connect / disconnect |
| gateway | `connection rejected: missing planeType parameter`, `invalid planeType` | agent misconfigured |
| gateway | `no CRs found for connecting agent` | the plane CR the agent claims does not exist in the control plane |

**Usual causes:** the agent's gateway URL or CA is wrong after a reinstall, the plane CR was
deleted or renamed, the gateway pod restarted (agents reconnect on their own).

---

## 3. Data plane

### 3.1 Diagram

```
  CONTROL PLANE                                              DATA PLANE  (namespace openchoreo-data-plane)

  Component  --> ComponentRelease   (controller renders        cluster-agent-dataplane
                                     the component)              |  dialled in to cluster-gateway
       promote / deploy                                          v
  ReleaseBinding (per environment)                             Kubernetes API of the data plane
       |                                                         |
  controller-manager                                             |  namespace dp-<org>-<project>-<env>-<hash>
    releasebinding reconciler: resolve env, data plane,          |    Deployment, Service, HTTPRoute,
      connections; produce the RenderedRelease                   |    ConfigMap, AgentgatewayBackend, ...
    renderedrelease reconciler: apply every resource   --------> |
      on the target plane, watch their health          (via      |  gateway-default (Envoy) serves the
                                                        gateway) |    app's public endpoint
  cluster-gateway  (gw-<id> per call)
```

The data-plane namespace for a component is found by labels, not by name. The hash at the end is
not predictable **(run)**:

```bash
kubectl get ns -l openchoreo.dev/namespace=boutique,openchoreo.dev/project=insights,openchoreo.dev/environment=development -o name
namespace/dp-boutique-insights-development-9daa59ce
```

### 3.2 Components

| Component | What it does | What failure lands here | Log format |
|---|---|---|---|
| `controller-manager` (control plane, `releasebinding` and `renderedrelease` reconcilers) | renders and applies; watches health | `RenderingFailed`, `ResourceApplyFailed`, `ResourcesDegraded` | text; messages `Failed to apply resources to target plane`, `Reconciler error`, `Successfully applied the Release resources to the target plane` |
| `cluster-agent-dataplane` | the plane's end of the tunnel | plane not connected; the plane's API rejected a resource | JSON; `requestId: gw-...` |
| the workload itself (Deployment, pods) | runs the app | `ImagePullBackOff`, crash loops, failing probes, app errors | whatever the app writes |
| `gateway-default` on the data plane | public endpoint of the app | 404 / 503 on the app URL | Envoy text; access logging off on the VM |

### 3.3 Scenarios

#### S7. Deployment fails to apply (`ResourceApplyFailed`)

**User sees:** the environment card shows an error; the ReleaseBinding is `Ready=False`.

**Where to look first:** the ReleaseBinding conditions. The message names the resource that
failed and what the data plane's API said. Then controller-manager, cluster-gateway, agent, as in
S3.

Real case on the VM, 2026-12-10 **(run)**:

```
$ kubectl get releasebinding -n boutique business-portal-production-us \
    -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}: {.message}{"\n"}{end}'
ReleaseSynced=True ReleaseSynced: Dataplane Release "business-portal-production-us" is up to date (...)
Ready=False ResourceApplyFailed: Failed to apply resources to target plane: failed to apply resource configmap-business-portal-production-us-env-configs-d198978f: namespaces "dp-boutique-insights-production-u-f85c4bc6" not found
ResourcesReady=False ResourceApplyFailed: (same message)

$ kubectl logs -n openchoreo-control-plane deploy/controller-manager -c manager --since=1h | grep business-portal-production-us | grep ERROR | tail -1
2026-12-10T05:58:27Z  ERROR  Failed to apply resources to target plane  {"controller": "renderedrelease", "namespace": "boutique", "name": "business-portal-production-us", "reconcileID": "7c20cb84-5a92-4845-83cd-23191cfabd9c", "targetPlane": "dataplane", "error": "failed to apply resource configmap-...: namespaces \"dp-boutique-insights-production-u-f85c4bc6\" not found"}

$ kubectl logs -n openchoreo-control-plane deploy/cluster-gateway --since=1h | grep business-portal-production-us-env-configs | tail -1
{"time":"2026-12-10T05:58:26.976348451Z","level":"INFO","msg":"HTTP proxy request received","requestId":"gw-58fb9d9b6fd52b58","planeType":"dataplane","planeID":"default","cr":"/boutique-us","target":"k8s","path":"/api/v1/namespaces/dp-boutique-insights-production-u-f85c4bc6/configmaps/business-portal-production-us-env-configs-d198978f","method":"PATCH"}
```

Reading: `ReleaseSynced=True` means the control plane did its part. The apply of a ConfigMap into
the project's production namespace failed because that namespace does not exist on the data plane.
The namespace is created by the project-level RenderedRelease (the namespace carries the label
`openchoreo.dev/rendered-release-name: p-<project>-<env>-<hash>`), so the next thing to check is
that project release. The matching agent line was not in the agent's log for this call
**(unverified; see the note on log retention in Appendix B)**. The same three-hop trace with the
agent line present is in section 1.4 S3.

Same through `occ` **(unverified; needs login)**:

```bash
occ releasebinding get business-portal-production-us -n boutique
occ cop logs default --pod-namespace openchoreo-control-plane --container manager --search business-portal-production-us --level ERROR --since 1h
```

**Usual causes:** a CRD or namespace missing on the data plane, RBAC of the agent's service
account, a resource owned by someone else (`ReleaseOwnershipConflict`), an invalid rendered object.

#### S8. Applied, but the workload is not healthy (`ResourcesDegraded`)

**User sees:** the deployment "succeeded" but the app is down or only partly up.

**Where to look first:** the ReleaseBinding message names the Deployment. Go to that Deployment and
its pods on the data plane. The controller-manager has nothing more to say here; the problem is
inside the plane.

Real case on the VM **(run)**:

```
$ kubectl get releasebinding -n boutique business-portal-development \
    -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}: {.message}{"\n"}{end}' | grep Ready=
Ready=False ResourcesDegraded: Primary workload Deployment/business-portal-development-87148582 is degraded
ResourcesReady=False ResourcesDegraded: Primary workload Deployment/business-portal-development-87148582 is degraded

$ NS=$(kubectl get ns -l openchoreo.dev/namespace=boutique,openchoreo.dev/project=insights,openchoreo.dev/environment=development -o name | cut -d/ -f2)
$ kubectl get deploy -n $NS business-portal-development-87148582 \
    -o jsonpath='{.status.replicas} {.status.readyReplicas} {range .status.conditions[*]}{.type}={.status}/{.reason} {end}{"\n"}'
2 1 Available=True/MinimumReplicasAvailable Progressing=False/ProgressDeadlineExceeded

$ kubectl get pods -n $NS | grep business-portal
business-portal-development-87148582-74cbb9dfb7-wln56   1/1     Running            0          43h
business-portal-development-87148582-75c4889596-9mdkj   0/1     ImagePullBackOff   0          10h
```

Reading: a new image was rolled out, the new pod cannot pull it, the old pod is still serving. So
the app is up but on the old version, and the rollout is stuck. From here it is ordinary
Kubernetes work:

```bash
kubectl describe pod -n $NS business-portal-development-87148582-75c4889596-9mdkj | grep -A3 -i 'failed\|back-off'
kubectl logs -n $NS business-portal-development-87148582-74cbb9dfb7-wln56 --tail=50     # the running one
kubectl logs -n $NS <pod> --previous --tail=50                                           # after a crash loop
```

Same through `occ` **(unverified; flags checked)**: the data-plane pods carry the component as a
label, so platform logs can be filtered by it. The exact label keys on the pod were not read;
`-l openchoreo.dev/component=business-portal` is a guess based on the namespace labels and should
be confirmed with `kubectl get pod -n $NS <pod> -o jsonpath='{.metadata.labels}'`.

```bash
occ cop logs default --pod-namespace $NS --since 1h --level ERROR
```

**Usual causes:** image tag does not exist or the registry needs credentials (`ImagePullBackOff`),
app crashes on start (`CrashLoopBackOff`, read `--previous`), readiness probe failing, resource
limits too low (`OOMKilled`).

#### S9. Endpoint not reachable

**User sees:** the app URL returns 404 or 503, or does not resolve.

**Where to look first:** the ReleaseBinding `status.endpoints` gives the URL the platform thinks
it published. Then the HTTPRoute and Service in the data-plane namespace, then the pod (S8).

```bash
# (unverified; field exists in the type, not read on the VM)
kubectl get releasebinding -n boutique <name> -o jsonpath='{.status.endpoints}{"\n"}'
kubectl get httproute,svc -n $NS
kubectl logs -n openchoreo-data-plane deploy/gateway-default --since=10m | grep -v -E '\[(info|debug)\]'
```

Envoy access logging is off on the VM, so the gateway log only has warnings and config lines.
A 404 from Envoy with no matching warning usually means no HTTPRoute for that host; a 503 means
the route exists but the Service has no ready endpoints (back to S8).

#### A plane shows "not connected"

Same as S6 with the data-plane names: `kubectl get clusterdataplane <name> -o jsonpath='{.status.agentConnection}'`,
`kubectl logs -n openchoreo-data-plane deploy/cluster-agent-dataplane`, and the cluster-gateway.

---
