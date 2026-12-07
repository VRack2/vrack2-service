# 00 — AI Start (read me first)

Read this ONE file to start working with VRack2: the mental model, your tools, the workflows, and the traps. Depth lives in [01](./01-basics.md)–[04](./04-platform.md); follow the links when you need detail.

## 1. What VRack2 is (30-second model)

VRack2 is an attempt to **systematize automation** by drawing boundaries between **sufficiently large units** so the system reads top-down. Not a flow tool: in Node-RED the wires are the program; here the logic lives **inside devices** and the graph is only the map of their connections — a service diagram is an architecture map, not a spaghetti of small nodes. A **device** is a coarse-grained boundary modeled on a real device (ports, state, controls, metrics) — deliberately not a function; splitting logic into tiny reusable pieces is the anti-pattern. The model is **microservices inside one service**: isolation (per-vendor dependencies), mobility (devices move between services unchanged), predictability (explicit boundaries, observable state) — and running many services is the same principle at the next scale. **VRack2 runs on itself**: the platform master is just another service — the model has no privileged layer, and that is the proof it holds.

- **Service** = a set of **devices** (components with logic) wired by **connections** through **ports**, described in a JSON file. No code is needed to run one — only the device libraries (vendors).
- **Three layers**: `vrack2-core` (framework) → `vrack2-service` (runner: `node run/index.js [service.json]`) → the **VRack2 platform** (itself a service, `devices/vrack2/`) that runs other services in workers and exposes the API. core + runner + platform are **one instrument**, not three separable products.
- **You (the AI) work against a live platform through the MCP tools** (below). You don't need the platform internals for 95% of tasks.
- **A service has three facets** — keep them separate:
  1. **Structure** (the graph) — `services/<id>.json` (devices + connections). Readable.
  2. **Behavior** (what each node does) — device code in its vendor `devices/<vendor>/<Device>.js`. Readable.
  3. **Live state** (what's happening now) — `shares` (live values) + metrics + per-device status. Via MCP.

## 2. Your interface — the MCP tools

Three MCP tools — `commands_list`, `command_info`, `command_execute` — are **self-documenting**: their descriptions arrive with the tool registration, and the command surface is discovered at runtime, never memorized. The list reflects what the current session (its connection and API key) can execute; the access level is enforced by the platform on every call.

> Journal commands (`serviceLog*`, `serviceDeviceMetric`) are answered by the master for **any** service, running or not — `service="vrack2"` is the platform's own journal.

## 3. Diagnostic workflow (find "what's not working")

**The trap: "running + 0 errors" ≠ healthy.** A service can be `run: true` with every device `started` and still produce nothing — a device is `started` even when its target is unreachable. **Health here is not a status, it is a data flow**: the question is never "is it up?" but "did the data reach the end of the chain?"

So diagnose by descending top-down — platform → service → device → flow — until you find the hop where the data stops (commands: `command_execute {name, data}`, cards via `command_info`):

1. **Service level**: `serviceUpdateList` — is it `run: true` at all? `service` — errors, startedAt; `serviceErrors` — crashes/exits.
2. **Its own checklist** (if `services/<id>.verify.json` exists): `aiVerifyHealth` — "is it healthy per its own spec" in one command. On fail/stale: `aiVerifyEvidence` (pure read, drill freely), judge, ONE `aiVerifyReportAdd` — [Ai-Verify.md](../devices/vrack2/ai-docs/api/Ai-Verify.md).
3. **Graph level**: read `services/<id>.json` — find the **terminal device** (where data leaves the system: the output, the network, the hardware). That is where health is decided.
4. **Device level** (the terminal one first): `deviceStatus` → `lastError`, `lastAlert`, `alertCount`; `serviceDeviceShares` → live values (is it actually producing?).
5. **Trace back** from the terminal hop: source → … → output; the hop where values stop existing is the diagnosis — report *that*, not "the service is broken".

### Worked example — `argb-test`

`Sine1..8 → MatrixBars.param1..8 → MatrixBars.colors → OpenRGBProvider.zone2 → LED @ 192.168.88.35:6742`

Top level says healthy: `run: true`, `errors: 0`, 10 devices `started`. ❌ The terminal device `OpenRGBProvider` says otherwise: `deviceStatus.lastError: ECONNREFUSED 192.168.88.35:6742`, `alertCount: 16062`; its shares: `connected: false`, zones empty. Upstream `MatrixBars` shares show live values and a computed frame — the compute side is fine. **Verdict:** the flow dies at the last hop, the OpenRGB server is unreachable; code and wiring are correct, the fix is that server/IP — not the service.

## 4. Authoring workflow (build a service)

1. **Devices** (if new): `devices/<vendor>/<Device>.js` + register in the vendor `list.json`. Full API — [03](./03-device.md).
2. **Service file**: `services/<id>.json` (devices + options + connections) + `services/<id>.meta.json` (autoStart/autoReload/isolated). Syntax + examples — [02](./02-service.md).
3. **Run it** — two paths, pick by whether the platform is on this machine:
   - **Platform running** (`devices/vrack2`): manage through MCP — `serviceStart` / `serviceStop`, then live verification. This is the default way.
   - **No platform**: `node run/index.js services/<id>.json` — the service runs standalone; you lose the MCP layer (no commands, no journal, no shares reads) — verification is by console output only.

## 5. Event-flow model (how data moves)

```
input port → input<Port>() handler → [device logic] → output port.push(data)
   → connection "A.out -> B.in" → B's input port → B's input<Port>() …
```

- `standard` port: 1 output → N inputs, fire-and-forget. `return` port: 1→1, `const r = await push(data)` (you get the handler's reply). The two are **incompatible**.
- Device messages: `this.terminal/notify/event/alert/error(…)` — visible in Manager + journal, and as `device.*` Container events.
- Live data: set `this.shares.x = …` then `this.render()` (batched); read it back via `command_execute {name: "serviceDeviceShares", data: {service, device}}`.
- Trace: start at the source device's output, follow the connection string to the target input, read the target's `input<Port>` handler. Detail — [03](./03-device.md) § Ports, § Lifecycle.
