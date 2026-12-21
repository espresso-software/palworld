# palworld

Palworld server deploy: `deploy.yml` (first play "Open Firewall Ports") and `roles/`. Workspace doc: `~/Projects/espresso-software/AGENTS.md`; skill `homelab-ops`.

## Triggers
`.github/workflows/deploy.yml`: `workflow_dispatch` only (input `tags`, default `server`). The push-to-main trigger is commented out, so push/PR deploys nothing.

## Traps
- Group `gamers` appears only at `deploy.yml:4` and the inventory has no such group (confirmed), so the first play matches no hosts. Play 2 targets `k3s_managers`.
- Pod selector label `kubernetes.io/role: gamer` (`roles/deploy/templates/deployment.yml.j2:70`) differs from the `espresso.software/gamer` label in `group_vars` (file name only; values not opened), so it likely does not match. Live node labels: unverified.
- Workflow uses `with_vault: 'false'` and `inventory/hosts.ini`, which does not exist (confirmed).

## Validate
`ansible` not installed locally; no syntax-check possible. Inventory and vars are submodules.
