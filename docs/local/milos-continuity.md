# Milos Hermes Continuity

Last updated: 2026-05-21T10:30:00Z

This document is intentionally sanitized so it can travel with Milos's fork.
It contains no secrets, tokens, API keys, OAuth state, or `.env` values.

## Start Here From Another Machine

If Milos asks to continue the Hermes local control cockpit work from another
machine, do not start from upstream NousResearch and do not open an upstream PR.
Use Milos's fork branch:

```bash
git clone https://github.com/milosriki/hermes-agent.git
cd hermes-agent
git fetch origin codex/hermes-control-cockpit
git checkout codex/hermes-control-cockpit
```

If this repo already exists on the machine:

```bash
git remote -v
git fetch fork codex/hermes-control-cockpit || git fetch origin codex/hermes-control-cockpit
git checkout codex/hermes-control-cockpit
```

The canonical live Hermes configuration remains on Milos's Mac at:

```text
/Users/moneymakingactivities/.hermes
```

Do not guess or recreate credentials. If the remote machine needs access to
profile `.env` files, OAuth credentials, or messaging gateway tokens, ask Milos
for a secure sync path.

## Project State

- Canonical live repo on Milos's Mac:
  `/Users/moneymakingactivities/.hermes/hermes-agent`
- Working branch: `codex/hermes-control-cockpit`
- User-owned push target: `fork` / `milosriki/hermes-agent`
- Upstream source: `NousResearch/hermes-agent`
- Upstream PR `NousResearch/hermes-agent#29447` was closed because this work is
  for Milos's local/private Hermes setup only.

## Max Intelligence Fleet Baseline

The live local profiles on Milos's Mac were configured to:

- Use `gpt-5.5` through `openai-codex`
- Use `agent.reasoning_effort: xhigh`
- Show reasoning/thinking where supported
- Keep memory and session-history injection enabled
- Run the curator daily
- Guard agent-created skill writes

Profiles:

- `default`: main Hermes/operator
- `fullstackdev`: software builder
- `marketing`: PTD marketing intelligence
- `orchestrator`: Kanban-only decomposer/router
- `peer`: independent reviewer
- `vitesuite`: Client Vital Suite engineering

## Non-Negotiable Routing Rules

- Never push this local fleet work to `NousResearch/hermes-agent`.
- Never open/reopen an upstream PR for this local setup.
- Push only to Milos-owned/private remotes when publishing is needed.
- Do not commit secrets, `.env` files, OAuth files, profile credential stores,
  Telegram tokens, API keys, or provider tokens.
- Preserve existing dirty local files unless Milos explicitly asks to clean them.
- Use Kanban for work that must survive a machine/session change.

## Health Commands On The Canonical Mac

```bash
cd /Users/moneymakingactivities/.hermes/hermes-agent
git status --short --branch
git remote -v
hermes profile list
hermes gateway list
hermes kanban diagnostics --json
hermes curator status
```
