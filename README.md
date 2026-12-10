# OpenRiti: OpenChoreo support knowledge base

Reference material for OpenChoreo support engineers. Today it is one troubleshooting guide; the
directory layout leaves room for more guides and, later, for packaging them as agent skills.

## Contents

| Path | What it is |
|---|---|
| [docs/openchoreo/troubleshooting-guide.md](docs/openchoreo/troubleshooting-guide.md) | How the control, workflow and data planes work, and the `occ` and `kubectl` commands to find the cause of a failure in each. OpenChoreo 1.3.x. |

## Layout

```
docs/
  openchoreo/          guides about OpenChoreo, one topic per file
    diagrams/          Mermaid sources (.mmd) of the diagrams, plus the render config
    images/            the rendered SVGs that the guides embed
```

Diagrams are committed as rendered SVGs, not as Mermaid code blocks. GitHub's in-page Mermaid
renderer sizes each box from the browser's text measurement, and in some browsers that comes
back wrong and the text is cut off; a rendered SVG looks the same everywhere.

To change a diagram:

1. edit the `.mmd` file in `diagrams/`;
2. render it with Mermaid 11.17.2 or newer and `diagrams/config.json` (plain SVG text labels);
3. commit the `.mmd` and the `.svg` together.

Planned, not yet present: `skills/` for agent-skill packaging of the guides.

## Conventions

- Kubernetes namespaces in the guide are `openchoreo-control-plane`, `openchoreo-workflow-plane`,
  `openchoreo-data-plane`. The OpenChoreo namespace (the org unit) is written `<org>`.
- `(run)` next to a command means it was run on a live 1.3.4 installation and the output shown is
  real, trimmed. Example names and ids come from that installation; replace them with yours.
