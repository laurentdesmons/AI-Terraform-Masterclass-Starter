The structure and naming conventions from the previous conversation look good — let's build it.

The repo already exists with a basic .gitignore and README.md from 
Section 1. Don't overwrite those — extend them where needed.

Generate the following:

1. infra/setup.sh — bash script that creates the complete folder 
   structure for our 4×2 state matrix (workloads: network, apps, 
   data, security · environments: dev, prod)

   Requirements:
   - Safety guard at the top: exit with a clear error message if 
     infra/workloads already exists
   - Use mkdir -p for all directories
   - Create an empty .gitkeep in every workload/environment directory
   - Create infra/bootstrap/ and infra/modules/ directories
   - Comment header explaining: what it does, run once from repo root,
     do not run if infra/ already exists

2. infra/setup.ps1 — PowerShell equivalent for Windows users with 
   identical safety guard and .gitkeep logic

3. CONVENTIONS.md at the repo root containing the exact output of the previous conversation:
   - Project abbreviation: lz
   - Environment list: dev, prod
   - Workload list: network, apps, data, security
   - Naming convention table: resource groups, storage accounts, 
     blob containers
   - Azure rules callout: storage account names are lowercase, 
     no hyphens, max 24 characters
   - A note that this is the single source of truth for naming — 
     update it before introducing any new resource type

4. Additions to the existing .gitignore — output only the lines 
   to append, not the full file. Add:
   - .env and .env.*
   - terraform.tfvars
   - **/.terraform/
   - *.tfstate and *.tfstate.backup
   - crash.log (Terraform crash logs)

Label every file with its full path:
--- path/to/file ---
[content]