# Lumberyard Entities, Components, Slices, and Prefabs — Gotchas

Recurring failure modes when relying on the Lumberyard Entities, Components, Slices, and Prefabs reference, and what to do instead. Read alongside `SKILL.md`.

- AWS Lumberyard is archived and was succeeded by Open 3D Engine (O3DE); treat its tooling, AWS / Cloud Canvas integrations, and versions as historical, and verify against the actual build or current O3DE docs before relying on anything live.
- Lumberyard/CryEngine behavior, parameters, and file formats vary across versions; verify version-sensitive tools, component names, and material/shader parameters against the actual build and project in use.
- Treat component names, EBus calls, material/shader parameters, file extensions (`.mtl`, `.cga`, `.caf`, `.chrparams`), enum values, and numbers as exact reference facts; verify project-specific behavior against actual assets and editor state. `(Figure: …)` markers are captions only — the images are not bundled.