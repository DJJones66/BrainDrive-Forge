# BrainDrive Forge CLI Examples

Basic usage:

```bash
braindrive-forge prd "A lightweight uptime monitor (Hono app), deployed on Cloudflare, with email alerts via AWS SES"
braindrive-forge prd --prompt ./spec.md
braindrive-forge run 1 # one Forge run
braindrive-forge run 1 --no-commit # one Forge run
braindrive-forge overview
```

Agent override:

```bash
braindrive-forge ping --agent=codex # check agent is installed + responsive
braindrive-forge run 1 --agent=codex # one Forge run
braindrive-forge run 1 --agent=claude # one Forge run
braindrive-forge run 1 --agent=droid # one Forge run
```

PRD overrides:

```bash
braindrive-forge prd "..." --out .agents/tasks/prd-api.json
braindrive-forge run 1 --prd .agents/tasks/prd-api.json # one Forge run
braindrive-forge overview --prd .agents/tasks/prd-api.json
```

Progress override:

```bash
braindrive-forge run 1 --progress .forge/progress-api.md # one Forge run
```

Pause/resume:

```bash
braindrive-forge pause "Taking a break"
braindrive-forge resume
```

Inspect/replay:

```bash
braindrive-forge inspect STORY-07
braindrive-forge replay iter-12
```

Install templates:

```bash
braindrive-forge install
braindrive-forge install --force
```

Install skills:

```bash
braindrive-forge install --skills
```
