# palworld

Palworld server deploy: `deploy.yml` (first play "Open Firewall Ports") and `roles/`. Workspace doc: `~/Projects/espresso-software/AGENTS.md`; skill `homelab-ops`.

## Triggers
`.github/workflows/deploy.yml`: `workflow_dispatch` only (input `tags`, default `server`). The push-to-main trigger is commented out, so push/PR deploys nothing.

## Traps
- Group `gamers` appears only at `deploy.yml:4` and the inventory has no such group (confirmed), so the first play matches no hosts. Play 2 targets `k3s_managers`.
- `deployment.yml.j2:69-70` sets a **nodeSelector** `kubernetes.io/role: gamer`; the Deployment only schedules if a node in the target cluster carries that label. `group_vars` uses `espresso.software/gamer` (file name only; values not opened); the two keys can coexist, so the file name proves nothing. Live node labels: unverified. Check with `kubectl get nodes -l kubernetes.io/role=gamer` on the target cluster.
- Workflow uses `with_vault: 'false'` and `inventory_path: inventory/hosts.ini`, which does not exist (confirmed). The shared `run-playbook` action runs `ansible-playbook -i inventory/hosts.yml -i <inventory_path>`, so `hosts.yml` is always loaded and a missing `hosts.ini` likely only warns; the deploy can still run. The workflow also omits `hosts:`, so the action passes `-l all`, which adds no limit beyond each play's host pattern (`k3s_managers` in play 2, so it can match managers outside `game-k3s`). Add `hosts:` to the workflow step.

## Validate
`ansible` not installed locally, so this was not run. With Ansible and the needed collections: `ansible-playbook -i inventory/hosts.yml deploy.yml --syntax-check` (does not connect or deploy). Inventory and vars are submodules.
