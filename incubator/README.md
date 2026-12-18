# Incubator

n8n workflow that orchestrates an AI-assisted software delivery pipeline through OpenCode agents running as Kubernetes Jobs. Project state and generated Markdown artifacts are stored in PostgreSQL; source changes are committed and pushed to Git branches on GitHub.

## Webhook stages

All triggers are HTTP `POST` webhooks. Except for the title response, stages use n8n’s default webhook response behavior.

| Path | Input | Current behavior |
|---|---|---|
| `/webhook/title` | `user_input` | Generates a short Git-style project name and returns `project_title` |
| `/webhook/requirements` | `project_id` | Creates the project branch/workspace, generates `spec.md`, saves it and pushes the changes |
| `/webhook/code` | `project_id` | Runs the coding agent, saves `coding-summary.md` and pushes the changes |
| `/webhook/test` | `project_id` | Runs the testing agent, saves `test-summary.md` and pushes the changes |
| `/webhook/review` | `project_id` | Runs the review agent, saves `review.md`, sets progress to 100% and pushes the changes |
| `/webhook/finalyze` | `project_id` | Incomplete finalization scaffold; the path is intentionally spelled `finalyze` in the export |

The requirements, coding, testing and review stages share the same project workspace. Generated files are stored under `.opencode-out`.

## Agent execution model

A typical agent stage:

1. Reads the project from `public.projects` and prepares the task.
2. Reads the n8n pod’s Kubernetes ServiceAccount token.
3. Creates a `batch/v1` Job in the `n8n` namespace through the Kubernetes API.
4. Runs the custom OpenCode CLI image with a stage-specific agent.
5. Mounts the shared workspace and the read-only OpenCode agent/skill configuration.
6. Calls `$execution.resumeUrl` when the agent finishes.
7. Reads the generated Markdown artifact, updates PostgreSQL and pushes the Git changes.

Jobs use `restartPolicy: Never` and a post-completion TTL. Workspaces are not automatically removed.

## Current limitations

- The `If` nodes checking the project’s `auto` flag have no connected outputs. Stages therefore do **not** automatically advance; call requirements → code → test → review with the same project ID.
- The finalization branch is incomplete and contains a disabled GitHub repository-creation node.
- Status and progress values indicate workflow progression, not necessarily successful tests or an approving review.
- Agent failures, missing artifacts, empty commits, callback failures and timeouts are not comprehensively handled.
- Re-running requirements against an existing workspace or remote branch can fail. Use a fresh project or clean it deliberately.

## Prerequisites

### PostgreSQL

Attach the `INCUBATOR_Postgres` credential after importing. The workflow expects a `public.projects` table containing project input, Git metadata, status/progress fields and generated artifact columns. Review the actual SQL nodes before provisioning or migrating the table.

### GitHub and command runtime

The runtime executing the shell nodes needs:

- `GITHUB_TOKEN` in its environment, with permission to clone, commit and push;
- shell, Git and Node.js;
- network access to GitHub;
- access to the same shared filesystem used by the agent Jobs.

The token is currently interpolated into Git commands. Review process, log and repository-metadata handling before using this workflow outside the trusted homelab.

### Kubernetes and OpenCode

Provision:

- a ServiceAccount token readable by n8n and RBAC permission to create/read Jobs in `n8n`;
- `n8n-shared-pvc`, mounted at `/data/shared`;
- `opencode-pvc`, containing `skills` and `agents` directories;
- the Kubernetes Secret `n8n-opencode-token` with key `OPENCODE_API_KEY`;
- the configured custom OpenCode image, agents, skills and model-provider access;
- network access from Job pods to `$execution.resumeUrl` and the model provider.

The same workspace must be visible to n8n and the Jobs. Registry pull credentials must be configured separately if the custom registry requires them.

### Timeouts and callbacks

Title, requirements and review waits are configured for 30 minutes. Coding and testing use an amount of `1.5` without an explicit exported unit; verify the effective unit in the n8n UI. Also verify ingress/proxy timeouts for the title request, which remains open while its Job runs.

## Setup and testing

1. Import the workflow and remap the PostgreSQL credential.
2. Adapt hard-coded repository, registry/image, model, Git identity and visibility settings.
3. Provision the database, GitHub token, RBAC, PVCs, OpenCode Secret and agent configuration.
4. Test `/webhook/title` independently and inspect the Job logs and callback if it does not respond.
5. Run requirements → code → test → review using a test project and verify the Markdown files, PostgreSQL state and branch commits after every stage.
6. Activate only after all environment-specific settings have been validated.

## Security notes

- The exported webhooks do not configure authentication. Protect them externally before exposing them.
- Dynamic values are interpolated into SQL, shell commands, paths and Kubernetes YAML. Validate project IDs and other input before using the workflow with untrusted callers.
- Kubernetes HTTP nodes relax certificate verification for the in-cluster API.
- Job specifications contain capability-like resume URLs and references to sensitive runtime configuration; restrict access to Jobs, Pods and logs.
- Keep provider tokens in Kubernetes Secrets and never add them directly to exported Job arguments or HTTP parameters.
