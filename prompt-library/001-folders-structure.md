We've agreed on a 4×2 state matrix: workloads (network, apps, data, security) 
× environments (dev, prod).

Generate the complete folder structure for this project using this layout logic:
- Root folder: infra/
- A bootstrap/ directory for the backend provisioning workspace (local state, runs once)
- A modules/ directory (empty for now — we'll populate it in a later section)
- A workloads/ directory with one subdirectory per workload, each containing 
  dev/, prod/ subdirectories

Also generate a naming convention table covering:
- Resource group names (pattern: rg-{project}-{workload}-{env})
- Storage account names (pattern: st{project}{workload}{env}tf — no hyphens, 
  max 24 chars, lowercase)
- Blob container names (pattern: {workload}-{env})

Use "lz" as the project abbreviation throughout.

Show me the folder structure as a tree, then the naming table as markdown.