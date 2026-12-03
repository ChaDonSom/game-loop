# Plan: agent-requested deploys, then per-PR previews

Status: **draft, for owner review**.

## Goal

1. An agent can **request** a deploy of one exact commit. The owner approves it with one click. The agent never holds a key that opens a shell on the droplet.
2. Later: each PR can get a **preview** that the owner opens on a phone before merge. This supports the 60 fps phone target.

Part 1 comes first. Part 2 uses the same parts.

## Today

- `deploy-local.sh`: the owner runs it. It connects with SSH as `soapboxcar` and runs `deploy.sh`.
- `deploy.sh`: `git pull`, `npm ci`, `npm run build`, `pm2 startOrRestart node-transport/ecosystem.config.cjs`, `pm2 save`.
- `node-transport/server.ts`: reads `CERT_PATH`, `PRIV_KEY_PATH`, `WT_SECRET`, `WT_PORT` (default `4433`). It listens on UDP for HTTP/3. It has no HTTP health URL.
- `vue-client/src/shared/transport.ts`: reads `VITE_TRANSPORT_URL` at **build** time.
- The certbot hook copies the cert to the home directory and restarts pm2 (`notes/daily/2026-09-26-sat.md`).
- Nginx serves the built client. Its config is not in this repo.
- `.github/workflows/build.yml`: build and test only. No deploy.

## Risks this plan removes

- **The SSH key is a full shell.** Today, a person or agent with the key can do anything as `soapboxcar`. That includes reading `.env` and the TLS private key.
- **`git pull` deploys the branch head at run time.** That may not be the commit the owner reviewed.
- **No rollback path.** A bad build leaves the server down until a person fixes it.

## How this fits

No game code changes. No protocol change. New files: one or two GitHub workflows. Changed files: `deploy.sh`, `AGENTS.md`, `notes/diagram-legend.md`. Droplet and GitHub settings changes are **owner steps**. The agent writes them out exactly; the owner runs them.

## W0. Legend: infra nodes (needs an owner choice)

`notes/diagram-legend.md` knows only the three workspaces and the game wire. Deploy diagrams need more. The legend says: add new visuals there first.

Proposal (in the code PR, not this one):

| Add | Meaning |
| --- | --- |
| Subgraph `github` | GitHub Actions, secrets, environments |
| Subgraph `droplet` | Files, users, and processes on the droplet |
| Solid edge with a protocol label (`ssh`, `https`) | Infra traffic. Game messages keep their `type` label. |

**Decision for the owner:** accept this, or pick another way. The diagrams below use it.

## Part 1: gated deploy

### What's new

```mermaid
flowchart LR
  subgraph github
    wf[deploy.yml]
    gate[(environment production)]
    key[(secret DEPLOY_SSH_KEY)]
  end
  subgraph droplet
    ak[(authorized_keys forced command)]
    ds[deploy.sh]
    prev[(.deploy/previous-sha)]
    pm2[pm2 transport]
  end
  wf -.-> gate
  gate -.-> key
  wf -->|ssh| ak
  ak -.-> ds
  ds -.-> prev
  ds -.-> pm2
  class wf,gate,key,ak,prev new
  class ds changed
  class pm2 existing
  classDef new fill:#d9f2d9,stroke:#2e7d32,stroke-width:2px,color:#1b3d1d
  classDef changed fill:#fff4d6,stroke:#b7791f,stroke-width:2px,color:#4a3510
  classDef existing fill:#eeeeee,stroke:#9e9e9e,color:#616161
```

No game message crosses the network. The only new solid edge is `ssh`.

### W1. `deploy.yml` (agent writes)

- Trigger: `workflow_dispatch`, input `sha` (40 hex chars). See D1 for an auto trigger.
- The job sets `environment: production`. GitHub holds the run until the owner approves it.
- Steps: check the `sha` format. Check that `sha` is on `origin/soapbox-car` (`git merge-base --is-ancestor`). Then `ssh soapboxcar@<host> "deploy <sha>"`.
- `concurrency: deploy`, with no cancel. Two deploys never overlap.
- Host key: pin it in a secret `DEPLOY_KNOWN_HOSTS`. Do not use `StrictHostKeyChecking=no`.
- The agent starts it with the GitHub Actions tool. The owner sees the "Review deployments" button.

### W2. GitHub settings (owner steps)

1. Settings → Environments → New → `production`.
2. Required reviewers: the owner. Turn on "Prevent self-review" only if the owner starts runs too. (Decide in D2.)
3. Deployment branches: **only `soapbox-car`**. A workflow changed on another branch then cannot read the secret.
4. Add environment secrets `DEPLOY_SSH_KEY` (a **new** key, made only for this) and `DEPLOY_KNOWN_HOSTS`.

### W3. Forced command (owner step on the droplet)

One line in `~soapboxcar/.ssh/authorized_keys` for the new key:

```
command="/home/soapboxcar/soapbox-car/deploy.sh --from-ssh",no-pty,no-port-forwarding,no-agent-forwarding,no-X11-forwarding,no-user-rc ssh-ed25519 AAAA... deploy-from-github
```

With this line, the key runs `deploy.sh` and nothing else. The text after `ssh host` arrives in `$SSH_ORIGINAL_COMMAND`. `deploy.sh` reads only a SHA from it.

**Security warning.** The forced command limits the key, not the code that `deploy.sh` runs. A merged commit still runs as `soapboxcar` and can read `.env` and the TLS key. The gate is the owner's review of what is on `soapbox-car`, plus the approve click. Keep `deploy-local.sh` and the owner's own key as they are. They are the break-glass path.

### W4. `deploy.sh` changes (agent writes)

- With `--from-ssh`: read `$SSH_ORIGINAL_COMMAND`. Accept only `deploy <40 hex>` or `rollback`. Reject all else with exit code 2.
- Without `--from-ssh`: today's behavior for the owner. (Or the same SHA path. See D3.)
- `git fetch origin soapbox-car`, then `git checkout --detach <sha>`. No `git pull`.
- Before checkout: write the current `HEAD` to `.deploy/previous-sha`.
- After `pm2 startOrRestart`: run the health check (W5).
- If the health check fails: act per D4.
- Lock with `flock` so two runs never overlap on the box.
- Log each deploy (time, SHA, result) to `.deploy/log`.

Note: a detached HEAD means the owner's `git pull` habit on the box stops working. `deploy-local.sh` goes through `deploy.sh`, so it is not affected.

### W5. Health check (shape fixed, numbers are D5)

The server speaks only HTTP/3 on UDP. So the check is:

1. `pm2 jlist` shows `transport` as `online`, and its restart count did not climb during the wait.
2. The pm2 log since restart has the line `HTTP/3 listening on 0.0.0.0:<port>`.
3. `ss -lunp` shows a UDP listener on the port. (The 2026-09-26 note shows the log line can come before a real listen.)

A later option: a real WebTransport client check from the GitHub runner. Out of scope here.

### W6. `AGENTS.md` change (agent writes, owner decides wording)

Today: "Agents do not deploy." Proposed: "Agents may request a deploy of a merged `soapbox-car` commit through `deploy.yml`. The owner approves each run. Agents never hold droplet credentials." See D6.

## Part 2: per-PR previews

### Key facts

- WebTransport needs a TLS cert the browser trusts. Pinned hashes work only for certs valid ≤ 14 days. A phone needs a real cert.
- A cert covers a **hostname**, not a port. One hostname can serve many previews on many UDP ports.
- Nginx does not need to proxy WebTransport. Each preview server ends QUIC on its own UDP port.
- `VITE_TRANSPORT_URL` is fixed at build time. Each preview needs its own client build.

**Security warning.** Preview code is unreviewed code. If it runs as `soapboxcar` or can read the prod cert, a PR can steal the prod TLS private key and `WT_SECRET`. So previews use: a separate Unix user, a separate subdomain with its **own** cert, and their own `.env`. Never run previews for fork PRs. Use `pull_request` or a manual trigger, never `pull_request_target`.

### What's new

```mermaid
flowchart LR
  subgraph github
    pw[preview.yml]
    pgate[(environment preview)]
  end
  subgraph droplet
    pds[preview.sh]
    pcert[(cert preview subdomain)]
    pproc[pm2 preview-pr-N]
    pweb[(nginx /pr-N/ static)]
  end
  pw -.-> pgate
  pw -->|ssh| pds
  pds -.-> pproc
  pds -.-> pweb
  pproc -.-> pcert
  class pw,pgate,pds,pcert,pproc,pweb new
  classDef new fill:#d9f2d9,stroke:#2e7d32,stroke-width:2px,color:#1b3d1d
  classDef changed fill:#fff4d6,stroke:#b7791f,stroke-width:2px,color:#4a3510
  classDef existing fill:#eeeeee,stroke:#9e9e9e,color:#616161
```

### W7. Layout on the box

- User `preview`. No sudo. No read access to `/home/soapboxcar`.
- Hostname `preview.<domain>`, own certbot cert, a hook that copies it into `~preview` (same pattern as prod).
- PR N: checkout in `~preview/pr-N`. Server on UDP port `BASE + N mod RANGE`. Process `preview-pr-N` under the `preview` user's pm2.
- Client: `VITE_TRANSPORT_URL=https://preview.<domain>:<port>/wt npx vite build --base=/pr-N/`. Output to `~preview/www/pr-N/`. Nginx serves `~preview/www` at `preview.<domain>`.
- Firewall: open the UDP range once.
- A second forced-command key for `preview`, which accepts only `up <N> <sha>` and `down <N>`.

### W8. `preview.yml`

- `up`: when the trigger fires (D8), after approval if D9 says so. It comments the URL on the PR.
- `down`: on PR close, and by a nightly sweep for previews older than the limit (D10).
- One preview per PR. A new push replaces it.

## Decisions for the owner

- **D0.** Legend addition in W0: accept, or another form?
- **D1.** Deploy trigger: manual dispatch only, or also auto on each merge to `soapbox-car` (still behind the approve click)?
- **D2.** Who may start a run: agents only, or the owner too? This sets "Prevent self-review".
- **D3.** The owner's own path (`deploy-local.sh`): keep `git pull`, or move it to the same SHA path?
- **D4.** On a failed health check: auto rollback to `previous-sha`, or stop and leave it for the owner? Look at what a half-up server costs a player versus a hidden rollback.
- **D5.** Health check wait and pass rule (seconds, how many restarts count as a crash loop). Look at how long `npm run build` plus Rapier init takes on the box today.
- **D6.** `AGENTS.md` wording for agent deploys.
- **D7.** Previews: same droplet with a `preview` user, or a second small droplet? Look at droplet RAM and CPU while the prod server runs. Each preview runs its own physics loop.
- **D8.** Preview trigger: every PR, a `preview` label, or manual dispatch?
- **D9.** Previews behind an approval gate too, or not? Preview code is unreviewed code, even when an agent wrote it.
- **D10.** Port range, the most previews at once, and preview lifetime.

## Out of scope

- Nginx config in the repo. (Could be a later plan.)
- A WebTransport health probe from CI.
- Any game code change.

## Test plan (for the code PRs)

- `deploy.sh` argument checks: a shell test with bad and good `SSH_ORIGINAL_COMMAND` values, run in CI with no SSH.
- `deploy.yml`: run once against a dry-run mode (`deploy.sh --dry-run`) before the first real deploy.
- Rollback: deploy a commit that fails the health check on purpose, on a preview first.
- Not testable by an agent: the droplet steps (W3, W7) and the GitHub settings (W2). The owner runs them.
