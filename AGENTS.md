# AGENTS.md — VRack2-Service

Repo map for AI agents; deep detail in [`ai-doc-en/`](./ai-doc-en/00-ai-start.md).

## What this repository is

`vrack2-service` is **not an application with a `src/`**. It is a **runner + workspace** for services built on `vrack2-core`:

```
vrack2-core (npm framework) → vrack2-service (this repo: run/index.js + workspace) → VRack2 platform (itself just a service: devices/vrack2/)
```

- `npm start` runs the **VRack2 platform** (`devices/vrack2/vrack2.json`): WS API on **4044**.
- `npm start ./path/to/service.json` runs any service **standalone** (without the platform).
- The same `run/index.js` runs as a child worker — that's how the platform launches every managed service in its own thread/process.
- The platform is **not a privileged layer** — the same model (devices + connections) running on itself.

## Repo layout

```
run/index.js        # entry: MainProcess from a service file (default: devices/vrack2/vrack2.json)
run/run-test.js     # runner for vendor tests
devices/<vendor>/   # device libraries ("vendors"); devices/vrack2/ = the platform itself
services/           # user services: <id>.json + <id>.meta.json (+ optional <id>.conf.json overrides)
structure/          # auto-generated service graphs (read these to understand a service fast)
storage/            # persistent device state (this.storage + this.save())
data/, journals/    # service-local sqlite/db artifacts, unified metrics journal
keys.json           # platform API keys — NEVER commit, NEVER print in logs/output
node_modules/vrack2-core/lib/*.d.ts   # GROUND TRUTH of the core API on any mismatch with docs
```

`devices/ services/ structure/ storage/ journals/ keys.json` are **gitignored** — live work, not repo-tracked code; this root repo's history explains nothing here. Each vendor is **its own git repo**: run `git` commands **inside** `devices/<vendor>` (its tests, cards, src and build are versioned there, not here). A fresh clone contains no vendors and no services — they are added by the user.

## The API (live platform)

No REST: the API is **commands registered by devices into `Master`**; the set depends on the running schema — **discover at runtime, never memorize**. MCP is a transparent proxy to this API: the client's session carries its own connection and API key, access levels apply as over WS. Platform down / standalone run → no API at all: work with files (`structure/`, `storage/`) and service logs.

## Routing

| Need | Where |
|---|---|
| Entities, ownership, glossary | [`01-basics`](./ai-doc-en/01-basics.md) |
| Service files, meta/conf | [`02-service`](./ai-doc-en/02-service.md) |
| **Device API**: data flow, ports, lifecycle, shares, metrics, actions, errors | [`03-device`](./ai-doc-en/03-device.md) |
| Platform: ServiceManager, workers, submaster, WS, levels | [`04-platform`](./ai-doc-en/04-platform.md) |
| Testing: binary device/graph tests — owned and run by the vendor (`npm test` inside `devices/<vendor>`; one test: `node run/run-test.js <file>` from the repo root), helper devices, device **cards** format (English, every line an assertion or command→expected) | [`devices/vrack2-test/README.md`](./devices/vrack2-test/README.md) |
| Platform prose docs (RU) | `devices/vrack2/docs/*.md` — map in `devices/vrack2/AGENTS.md` |
