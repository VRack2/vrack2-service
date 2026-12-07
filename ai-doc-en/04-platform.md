# 04 — Platform: how VRack2 works

## Starting the platform

VRack2 is a service (the schema `devices/vrack2/vrack2.json`), the default target of the runner `run/index.js` (what a runner is — [01-basics](./01-basics.md) § Entities): the runner takes a service file and starts it via `MainProcess` (core).

`npm start` → `run/index.js`:

```js
const { ImportManager, MainProcess, UniversalWorker } = require('vrack2-core');
const service = await ImportManager.importJSON('devices/vrack2/vrack2.json');
const MainProcessClass = await ImportManager.importClass('vrack2-core.MainProcess');
new MainProcessClass({ id: 'vrack2', service, confFile: 'devices/vrack2/vrack2.conf.json' }).run();
```

- `npm start ./path/to/service.json` — starts ANY service standalone (exactly what `ServiceManager` does for every service).
- `vrack2.conf.json` — an options override for the platform itself: `ServiceManager` options (`servicesDirs`, `autoStart`, `autoReload`) and extra devices merged into the schema.

## Main process composition (devices/vrack2/vrack2.json)

| Device | Role |
|---|---|
| **WSProvider** | The API WebSocket server (port 4044) |
| **ProvidersClients** | Provider/client multiplexing, request wrapping |
| **Guard** | Authorization: API keys, access levels, encrypted channels (ECDH + AES-256-GCM) |
| **Master** | The API command registry: data validation, levels, execution; unknown command → `submaster` |
| **Broadcaster** | Pub/Sub: broadcast channels for clients (`channelJoin`/`channelLeave`) |
| **KeyManager** | API key management. ⚠️ The device ID in the schema is `ApiKeyManager`, but events are named after the class: `KeyManager.key.*` |
| **WorkersManager** | Worker management: creation/stopping/queries |
| **ServiceManager** | Service lifecycle: directory watching, start/stop, events, API commands |
| **System** | System utilities (processes, CPU, etc.) |
| **DeviceInfo** | Device information (a separate process `device-info.json`) |
| **InterService** | Inter-service control (calling VRack2 commands from a service, e.g. `serviceStart`) |

API request chain:

```
client → WSProvider → ProvidersClients → Guard → Master → (submaster) ServiceManager → …
the reply returns the same way (return ports, await push)
```

> MCP clients reach the same Master through a separate entry point — § "MCP (HTTP)" below.

## ServiceManager

- Watches the service directories (`servicesDirs`): new/changed files → structure regeneration (`structure/`), `ServiceManager.service.*` events.
- `autoStart: true` (global) + `meta.autoStart: true` → the service starts together with VRack2.
- `autoReload` (the global `ServiceManager` option) — the **enabling switch** for restarting crashed services. A service restarts only if **both** this global option **and** the service's own `meta.autoReload` are on; the exception — the "ignored" init errors (the `ignoreAutoReloadErrors` option); the restart timer is 5000 ms.
- Each service is started via `WorkersManager` (a worker), with the data: the service file path, meta, conf, processPath.

### ServiceManager commands

ServiceManager registers the service-lifecycle commands (`service*`) in the Master. They are **not enumerated here** — discover them with `commands_list`, get parameters and return with `command_info`.

### ServiceManager events (the main process's Container)

`ServiceManager.service.{start,stop,convert,update,error,exit}` — full list with payloads: `devices/vrack2/docs/SystemEvents.md`.

Subscribing from another device of the main process:

```js
onStart() {
  this.Container.on('ServiceManager.service.stop', ({ service }) => {
    // service: { id, run, errors, filePath, metaPath, configPath, processPath, autoReload, startedAt }
  });
}
```

## How commands are executed inside a service (submaster)

A service runs in its own worker (`UniversalWorker`: a `worker_thread` of the main process by default, a separate `fork` process when `meta.isolated: true` — [02-service](./02-service.md) § `meta.json`). The service's commands (`service*`, e.g. `serviceDeviceAction`) are **not registered** in the main process's Master — they live in the service's worker. To invoke them, the `submaster` mechanism is used.

### Worker composition

The worker schema — the template `devices/vrack2/process.json` (can be replaced via `conf.processPath`): three devices — **`Master`** (the worker's own command registry), **`WorkerProvider`** (transport to the main process: receives requests, returns responses), **`Service`** — the service's "engine": starts the user service in a **nested `ServiceContainer`** (its id = the service id; that's where your devices live) and **registers the `service*` commands in the worker's Master** (connection `Service.register.command -> Master.register1`).

So the worker has its **own** Master with its own command registry — parallel to the main process's Master. Worker-level commands (e.g. `serviceDeviceAction`) are visible from outside only via the submaster.

### Routing: Master → submaster → ServiceManager → worker

The `Master.inputCommand` logic (`devices/vrack2/src/Master.ts`):

1. The command **is** in the registry → level check (`data.level > command.level` → `MASTER_ACCESS_DENIED`; 1 — highest, admin), `data` validated against `rules`, the handler is called.
2. The command **is not** in the registry → if the `submaster` output port is connected, the request is passed to it **as-is** (in the main process, `ServiceManager` sits on `submaster`).
3. `submaster` is not connected → `MASTER_COMMAND_NOT_FOUND`.

`ServiceManager.inputSubmaster` (`devices/vrack2/src/ServiceManager.ts`):

1. `data` must contain the **`service`** parameter (otherwise `SM_SUMBASTER_COMMAND_NOT_FOUND`);
2. the service must be in the registry (`SM_SERVICE_NOT_FOUND`) and **running** (`SM_SERVICE_NOT_RUN`);
3. the request is forwarded to the worker via the `worker.request` port.

In the worker: `WorkerProvider` → its Master → the same algorithm (registry → level → rules → handler).

The reply returns the other way (return ports, `await push`).

### Example: invoking a device action (`serviceDeviceAction`)

A submaster command registered by the `Service` device — parameters and return: `command_info {name: "serviceDeviceAction"}`. Execution is `Container.deviceAction` (vrack2-core) — the step-by-step chain with its error codes is in [03-device](./03-device.md) § Actions, not duplicated here.

Request (WS API):

```json
{
  "command": "serviceDeviceAction",
  "_pkgIndex": 1,
  "data": {
    "service": "music-player",
    "device": "MusicPlayer",
    "action": "set.volume",
    "data": { "volume": 50 }
  }
}
```

### Sibling commands

- `serviceDevicePush` — push into an input port (`device.ports.input[port].push(data)`): unlike an action — no `requirements` validation, no return value, fire-and-forget.
- `serviceDeviceShares` — returns `device.shares` as-is, without rendering and without a queue (unlike `serviceShares`, which queues all the service's data for rendering).

Cards — `command_info`.

### Metrics: `serviceDeviceMetric` (the single metrics read API)

NOT a submaster command — it is registered by the master's `Journal` device and answered by the main process, whether or not the service is running. All metrics of every container live in one unified journal: the worker forwards its containers' `device.metric` events to the master, and the master journals its own container too. **The container id in `service` is the namespace**: `<service-id>` — the service container's devices, `worker::<service-id>` — the service process itself (`Service` device metrics, e.g. `memory.rss`), `vrack2` — the master process. There is no separate `serviceMetric` / `systemMetric` command. Parameters and the time-series return — `command_info {name: "serviceDeviceMetric"}`.

### How to find out which actions a service has

- `structure/<serviceId>.json` — the `ServiceContainer` structure: per device `actions` with `requirements` / `returns` / `description` (regenerated on container load).
- The `structureGet {id: <containerId>}` command (level 3).

## WebSocket API

- Address: `ws://<host>:4044/`.
- Message format:

```json
{ "command": "serviceList", "_pkgIndex": 1004, "data": {} }
```

`_pkgIndex` — your request identifier; the reply comes back with the same index.

- **The API is dynamic**: the command set depends on the devices in the schema. `commandsList` returns all commands with their description, `rules` (input data validation), and `return` (response rule).

### Authorization

Access levels: **1** — admin, **2** — operator, **3** — dispatcher, **1000** — guest.

> **Access rule** (`Master.ts`, `MASTER_ACCESS_DENIED`): a command runs only if **the client's level ≤ the command's level**. Lower number = more rights. So: a command with `level: 1` — admin only; `level: 2` — admin+operator; `level: 3` — all authenticated; `level: 1000` — anyone, including guests.

1. `apiKeyAuth {key}`:
   - **plain key** → `{ level, cipher: false }` — authorization is complete, the channel stays plain;
   - **cipher key** → `{ verify, cipher: true, serverPub? }` — `verify` is a challenge nonce to prove; `serverPub` (present for asymmetric keys) is the server's P-256 public key: the channel key is derived via **ECDH** between the client's key pair and the server's ephemeral P-256 pair (generated at start, never persisted).
2. `apiPrivateAuth {frame}` — the challenge returned as a **GCM frame** (base64url `nonce‖ct‖tag`, the first inbound frame). A valid auth tag → `authorize: true`; further traffic is encrypted: **AES-256-GCM**, per-frame nonce, sequence numbers per direction (replay protection) — implemented in `Guard.ts`.

Don't implement a client by hand — auth, framing and encryption belong to `Guard` and the official client library.

### MCP (HTTP) — a separate entry point

A transparent proxy to the same Master as the WS API: on connect the client receives self-documenting tools, access levels apply as over WS. Nothing to memorize.

### Command levels

The level is set by the device that registers the command (typically: read commands — 3, control commands — 1). The access rule is the same as above (client level ≤ command level); the actual levels of all commands are always visible in the `commandsList` reply.

Channels and subscription:

- `channelJoin {channel: "services.<id>.devices.<DeviceID>.<channel>"}` — subscribe to a broadcast.
- Service statuses: `manager.service.<service-id>.update` (run/errors/paths/startedAt).

## Broadcast (Pub/Sub)

- Device channels: `services.{service-id}.devices.{DeviceID}.{channel}`, where channel is `render`, `terminal`, `notify`, `event`, `alert`, `error`, etc. (depends on the device).
- Format of an incoming broadcast message:

```json
{
  "command": "broadcast",
  "channel": "services.<service-id>.devices.<DeviceID>.render",
  "data": { "…": "…" },
  "target": "services.<service-id>",
  "providerId": 1,
  "clientId": 3
}
```

- If nobody is subscribed to a channel — nobody receives the message. The VRack2 Manager is the simplest "client" for checking.

## System events for your services

It is more convenient to handle top-level events not from the outside, but by "passing them through" into your own service:

1. In the service's `meta.json`, specify the channels you are interested in:

```json
{ "parentChannels": ["ServiceManager.service.update"] }
```

2. After startup, the ServiceManager passes the events of these channels into your service.
3. Inside the service, subscribe (preferably in `onStart()`):

```js
onStart() {
  this.Container.addListener('Service.parent.event', ({ channel, data }) => {
    // channel: 'ServiceManager.service.update'
    // data:    { service: { id, run, errors, filePath, … } }
  });
}
```

ℹ️ The `ServiceManager.service.{start,stop,convert,update,error,exit}` events and the `parentChannels`/`Service.parent.event` mechanism — full list and examples in `devices/vrack2/docs/SystemEvents.md`.

Other system events (the main process's Container):

| Source | Events |
|---|---|
| Broadcaster | `channel.join` / `channel.leave` |
| Guard | `client.register` / `client.unregister` / `client.autorize` / `client.command` / `client.command.error` / `client.command.success` |
| KeyManager | `key.add` / `key.update` / `key.delete` |

> ℹ️ `client.autorize` — the platform emits the event **exactly like this** (a typo in the Guard code). The event `client.authorize` does not exist.
