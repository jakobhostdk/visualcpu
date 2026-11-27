# visualcpu

A comparison deck for the four phosphor-lab processor visualizations —
[Z80](https://visualz80.traeck.it),
[8086](https://visualx86.traeck.it),
[68000](https://visualm68000.traeck.it) and
[ARM1](https://visualarm.traeck.it) — side-by-side in resizable iframes.

- Toggle which chips are visible from the top bar.
- Switch between **Grid / Row / Column** layouts.
- State is reflected in the URL hash (`#cpu=z80,x86&layout=row`) so
  specific views are shareable.
- Each iframe scales to fit its pane while preserving the native 1280×800
  working area.

## Run locally

```bash
open index.html
# or
docker build -t visualcpu . && docker run --rm -p 8080:80 visualcpu
```

## Deploy

Pushes to `main` build and deploy to the Hetzner swarm at
[visualcpu.traeck.it](https://visualcpu.traeck.it) via
`.github/workflows/deploy.yml` — identical pattern to the four sibling
repos.

### One-time setup

1. **DNS.** `visualcpu.traeck.it` CNAME → `fixit.traeck.it`.
2. **GitHub secrets** on the repo:
   - `SWARM_HOST` — `fixit.traeck.it`
   - `SWARM_USER` — `jaho`
   - `SWARM_SSH_KEY` — dedicated private SSH key authorized on the swarm
   - `SWARM_KNOWN_HOSTS` — `ssh-keyscan fixit.traeck.it`
