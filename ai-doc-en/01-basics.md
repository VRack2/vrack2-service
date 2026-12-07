# 01 — Basics

Systematization of the system: entities, ownership, terminology. Workflows and traps — [00](./00-ai-start.md). This file duplicates nothing: every fact has exactly one home, the "documented" column points to it.

## Entities

| Entity | What it is | What it provides | Works without the others? | Documented |
|---|---|---|---|---|
| **vrack2-core** | npm framework | classes to build and run services — inventory lives in its own docs, not enumerated here | yes — a service can run on core alone | `vrack2-core/AGENTS.md`, `node_modules/vrack2-core/lib/*.d.ts` (ground truth) |
| **vrack2-service** | runner + workspace | `run/index.js` — start any service from a file; workspace dirs (`devices/`, `services/`, `structure/`, `storage/`) | yes — `node run/index.js <service.json>` runs a service standalone | root `AGENTS.md` |
| **VRack2** (`devices/vrack2`) | a service whose job is to run other services | service lifecycle in workers, API with validation and access levels, unified journal (events, port pushes, metrics), `structure/` generation | itself is just a service — nothing depends on it, but platform features stop without it | [04-platform](./04-platform.md), `devices/vrack2/AGENTS.md`, `devices/vrack2/ai-docs/api/` |

## Command path

Every API command takes the same route: `client → Guard (level check) → Master (rules validation) → submaster → ServiceManager → worker of the target service → the service's own Master → device`. Submaster commands are routed by the `service` parameter; the running service's own API is discovered with `serviceCommandsList`. This recursion (the platform is a service with its own Master) is the model applied to itself — details: [04-platform](./04-platform.md).

## Extending

| Level | Recipe | Documented |
|---|---|---|
| Model (no platform needed) | **New device**: `devices/<vendor>/<Device>.js` + `list.json` entry | [03-device](./03-device.md) |
| Model | **New service**: `services/<id>.json` + `.meta.json` | [02-service](./02-service.md) |
| Platform | **New API command**: device with `register.command` / `command` ports, connected to free `Master.registerN` / `Master.commandN` — the command appears in `commandsList` with description, level and validation automatically | [04-platform](./04-platform.md) |
| Platform | **New transport**: device implementing provider ports (`send`, `command`, `register`), wired into `ProvidersClients` (`provider%d.send` / `client%d.*`); `Guard`/`Master`/`Broadcaster` unchanged | [04-platform](./04-platform.md) |
| Platform | **System device**: subscribes to Container events (`ServiceManager.service.*`, `Guard.client.*`, `KeyManager.key.*`) — notifications, auditing, integrations | [04-platform](./04-platform.md) |
| Inside a service | **`InterService`**: a `command` port — a service executes platform commands on itself | [04-platform](./04-platform.md) |

## Glossary

| Term | Layer | Documented |
|---|---|---|
| Service | model | [02](./02-service.md) |
| Service file (`<id>.json` + `.meta.json` + optional `.conf.json`) | model | [02](./02-service.md) |
| Device | model | [03](./03-device.md) |
| Vendor (`devices/<vendor>/`, own git repo, own dependencies) | repo convention | root `AGENTS.md` |
| Port (`standard` 1→N fire-and-forget; `return` 1→1 with reply; dynamic) | model | [03](./03-device.md) |
| Connection (`"A.out -> B.in"`) | model | [02](./02-service.md) |
| Container, MainProcess, Bootstrap, UniversalWorker | core mechanisms | `vrack2-core/AGENTS.md` |
| Shares (`this.shares` + `this.render()`) | model mechanism; **reading it back — platform** | [03](./03-device.md) |
| Storage (`this.storage` + `this.save()`, files in `storage/`) | model | [03](./03-device.md) |
| Metric (numeric series) | model mechanism; **persistence — platform's `Journal`** | [03](./03-device.md), [04](./04-platform.md) |
| Action (async device method) | model mechanism; **invocation via API — platform** | [03](./03-device.md), [04](./04-platform.md) |
| `terminal` / `notify` / `event` / `alert` / `error` (device messages) | model mechanism; **journaling — platform** | [03](./03-device.md) |
| Platform devices (Master, Guard, Journal, ServiceManager, …) | platform | inventory — `devices/vrack2/ai-docs/api/`, live list — `commands_list` |
| Submaster (routing of unknown commands down the chain) | platform | [04](./04-platform.md) |
| Broadcast (`services.{id}.devices.{dev}.{channel}`) | platform | [04](./04-platform.md) |
| `structure/` (auto-generated graphs) | platform output | [04](./04-platform.md) |

## Rules

1. One device — one zone of responsibility; the name alone says what it does, without reading the code: simple — `Interval`, `SNMPTrap`; compound — `MusicLibraryManager`, `OwenSlaveRTU` (subject + role); suffixes `Manager`/`Adapter`/`Transmitter`/`Provider`/`Slave` refine the role.
2. First extend an existing device with an option; create a new device only when unavoidable.
3. Shared logic — into a separate device (or a stateless helper, if one vendor).
4. API-like device-to-device interaction — `return` ports: command list + one handler.
5. Describe ports/options/metrics in code — that is the documentation for the API and for AI.
