# N8N Workflows

Centralized repository for versioning and documenting the n8n workflows used in my homelab.

## Repository layout

Each automation has a dedicated directory containing its exported workflow and setup notes:

| Directory | Workflow | Main purpose |
|---|---|---|
| `incubator/` | Incubator | AI-assisted project pipeline orchestrated through Kubernetes Jobs |
| `mtrack/` | MTrack | Expense ingestion, reconciliation and Telegram reports |
| `myinves/` | MyInves | Portfolio snapshots and scheduled market-data updates |
| `postgres-backup/` | PostgreSQL Daily Backup to Drive | Daily PostgreSQL dumps uploaded to Google Drive |

`wow.json` is the optional workflow-of-workflows importer. `LICENSE` and this file are the only other root-level project files.

## Manual import

1. Open the workflow directory and read its `README.md` first.
2. Import its `workflow.json` into n8n.
3. Review environment-specific settings such as hosts, schedules, folders and destination identifiers.
4. Create or re-link the required credentials. Exports can retain credential **names and IDs**, but not the reusable credential configuration itself; IDs from another n8n instance normally need to be remapped.
5. Test manually before activating the workflow.

Several exports are marked active to reflect their production state. Importing them does not replace the setup and validation steps above.

## WOW importer

`wow.json` is an **inactive, manually triggered bootstrap importer**, not a synchronization mechanism. It:

1. Lists root-level entries in the hard-coded `AgostaGiorgio/N8N-workflows` GitHub repository.
2. Keeps directories and retrieves `<directory>/workflow.json` from each one.
3. Base64-decodes the export and calls the n8n **Create workflow** operation.

It does not recursively scan directories, update existing workflows, detect duplicates, activate workflows or configure credentials. Running it repeatedly can create duplicates. It requires:

- a GitHub credential with repository-content read access;
- an n8n API credential with permission to create workflows.

## Security and export hygiene

Before committing or sharing an export:

- Remove pinned execution data (`pinData`): it can contain request headers, IP addresses, personal data, database results and confidential prompts.
- Keep API keys, passwords and tokens in n8n credentials or Kubernetes Secrets, never in HTTP parameters, URLs, Code nodes or Job arguments.
- Check webhook authentication and authorization separately; a workflow can contain no embedded secret and still expose an unprotected endpoint.
- Review hard-coded chat IDs, folder IDs, internal hostnames, webhook IDs and instance metadata. They are not API keys, but can still be private information.
- If a real secret was committed or shared, remove it from the export **and rotate it**; deleting the current value does not revoke it or remove earlier copies.

The current exports use empty placeholders, credential references, dynamic token retrieval or Kubernetes `secretKeyRef` entries instead of embedded reusable secrets. Credential IDs and environment-specific resource identifiers are retained where required by the workflow.
