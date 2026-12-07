# 03 — Device (component)

> Home of the core API reference — `node_modules/vrack2-core/docs/` (`11-API.md` — public API surface, pinned by a strict test; `08-Errors.md` — codes; `04-Ports-Actions-Metrics.md`, `05-Validator.md`, `03-Device.md` — per-subject) and `lib/*.d.ts`. This file is the device **authoring guide**: skeleton, rules, lifecycle, traps — it duplicates no API tables.

## Vendor and device registration

```
devices/<vendor>/
├── list.json          # Device registry (REQUIRED)
├── package.json       # The vendor's npm dependencies (optional)
├── helpers/           # Static helpers (optional)
├── MyDevice.js        # A device file, CamelCase
└── src/ + tsconfig.json   # For TypeScript: src/*.ts → devices/*.js (+.d.ts)
```

Rules:

- vendor name — lowercase Latin, hyphens allowed;
- device file — `CamelCase.js`;
- `list.json` — two formats:
  - a plain array: `["Device1", "Device2"]`;
  - an object with paths (if the files are not at the vendor root): `{ "Master": "devices/Master" }`.
- **A device not listed in `list.json` is invisible** — its type will not be found.
- TypeScript: see the "TypeScript" section below (that's how the platform itself is built — `devices/vrack2`).

## Device skeleton

> A device = a class extending `Device` from `vrack2-core`. All the logic — in input handlers, actions, and lifecycle hooks.

```js
const { Device, Port, Rule, Action, Metric } = require('vrack2-core');

class MyDevice extends Device {

  // ── OPTIONS: validation + defaults. this.options is available in all methods
  checkOptions() {
    return {
      timeout: Rule.number().integer().min(100).default(1000).description('Interval, ms'),
      enabled: Rule.boolean().default(true),
    };
  }

  // ── PORTS: standard = fire-and-forget (1→N); return = request/response (1→1)
  inputs()  { return { 'trigger': Port.standard().description('Start signal') }; }
  outputs() { return { 'result':  Port.standard().description('Result'),
                       'api':     Port.return().description('API port') }; }

  // ── INPUT HANDLER: input + the port name in CamelCase ('trigger' → inputTrigger)
  inputTrigger(data) {
    if (!this.options.enabled) return;
    this.terminal('trigger received', data);          // a service message (visible in Manager)
    if (this.ports.output['result'].connected)        // ALWAYS check connected
      this.ports.output['result'].push({ ...data, at: Date.now() });
  }

  // ── LIFECYCLE (call order, see the "Lifecycle" section below)
  onRegister() {}                                       // before ports exist: dynamic handlers
  onStart() {}                                          // sync start (timers, subscriptions)
  async onStartAsync() {}                               // async start; the container WAITS for all
  onStop() {}                                           // optional: when the container stops the device
  async onStopAsync() {}                                // optional: async counterpart of onStop()
  onBeforeAction(action, data) { return true; }         // veto an action by returning false
  onDestroy() {}                                        // when the device is removed from the service
}

module.exports = MyDevice;
```

Rules that break startup/runtime if violated:

| Where | Rule | Example |
|---|---|---|
| port name | one word, lowercase Latin, no leading digits; 1 level of groups via `.` | ✅ `timers.gate1` ❌ `gate-1`, `a.b.c` |
| input handler | `input` + CamelCase of the port name | `control.start` → `inputControlStart` |
| action handler | `action` + CamelCase of the action name | `set.value` → `actionSetValue` |
| connections | only `source.output -> target.input`; the port types must match | `A.out -> B.in` |
| device id | CamelCase, unique in the service, short | `Interval1` |
| handlers | **every input must have a handler** (otherwise `CONT_INPUT_HANDLER_NF` and the service will not start) | — |

## Options and Rule

`checkOptions()` returns an object of rules — a map `{ [name: string]: BasicType }`, where `BasicType` is the result of the `Rule.*()` factories (e.g. `Rule.number().default(10)`). **It is not callable**: the container applies the rules itself (`Validator.validate(rules, options)`); the result is available as `this.options.<name>`.

Full Rule API (factories + fluent methods) — `vrack2-core/docs/05-Validator.md`. Traps:

- absent key (`undefined`) gets a `default`, or fails `required()`; an explicit `null` is a "present" value and is rejected by type rules (except `Rule.any()`);
- `default(v)` is applied as a value; `example(v)` is documentation only.

## Ports

Ports are the only way devices interact with each other (plus API/actions — for the outside).

| | `Port.standard()` | `Port.return()` |
|---|---|---|
| Connections | 1 output → **N** inputs | 1 output → **1** input |
| Return value | none | `const res = await out.push(data)` |
| Typical use | passing data, logging, statuses, triggers | local services, API-like interaction, DB |

**Ports of different types are incompatible** — you cannot connect a standard to a return (`CONT_INCOMPATIBLE_PORTS`).

### Port API

Full fluent API (`.description`, `.requirement`, `.dynamic(N)`, `.return(rule)`; the rule-carrying methods are **documentation-only**, NOT validated at runtime; `.dynamic` requires a `%d` mask in the name) — `vrack2-core/docs/04-Ports-Actions-Metrics.md`.

Access to ports: `this.ports.input['name']`, `this.ports.output['name']`. Each port is a `DevicePort`: `id`, `type`, `connected` (read-only), `connections[]`, `bind`, `listens`. Sending:

```js
if (this.ports.output['result'].connected) {
  this.ports.output['result'].push(data);                        // standard
  const res = await this.ports.output['api'].push({command, data}); // return — wait for the reply
}
```

A stopped device (`running === false`) drops inbound `push` data; a not-yet-started (`registered`) device still accepts it, so start-traffic (e.g. command registration) passes.

### Dynamic ports

The number of ports depends on an option. The `%d` mask is replaced by the number 1..N:

```js
inputs() {
  return {
    'console.log%d': Port.standard().dynamic(this.options.logs).description('…'),
    'group%d.log':   Port.standard().dynamic(this.options.groups),  // groups: group1.log, group2.log …
  };
}

// Handlers for dynamic inputs are assigned in onRegister() (ports do not exist yet — only handlers):
onRegister() {
  for (let i = 1; i <= this.options.logs; i++)
    this.addInputHandler('console.log' + i, (data) => this.inputConsoleLog(data, i));
}
```

⚠️ **Every input port must have a handler — otherwise `CONT_INPUT_HANDLER_NF` and the service will not start.**

## Container resources (publish/resolve)

Ports carry data over time; **resources** hand over a live object once at start:
`publish(key, value)` / `resolve(key)` work on the container registry, and the
schema's `publish` / `resolve` maps are a contract enforced at three points
(vrack2-core 2.0.0):

- the consumer's `resolve` map must declare every key its code will call —
  resolving an undeclared one throws `CONT_RESOURCE_NOT_REQUIRED`;
- the provider's `publish` map must declare every key it publishes — an
  undeclared one throws `CONT_RESOURCE_NOT_DECLARED`;
- graph **load** statically pairs the maps: a resolve entry whose provider does
  not declare it fails with `SLDR_RESOURCE_MISSING` before any device starts.

A device that declares no map publishes/resolves the raw key as-is. Practical
consequence: wiring a resource is **three** schema edits — the provider's
`publish`, the consumer's `resolve`, and the provider listed before the
consumer in the devices array (publish happens at start, in order).

## Lifecycle

```
onRegister()  →  [ports created, handlers bound]  →  [connections]  →  onStart()  →  onStartAsync()  →  RUNNING
▲ dynamic handlers (addInputHandler/addActionHandler)          ▲ sync start: timers, subscriptions      ▲ async start; the container WAITS for ALL
```

Order is fixed by the core:

1. Constructor — `id`, `type`, `Container` are set.
2. `prepareOptions()` — prepare options **before** validation (derived values, transforms).
3. `Validator.validate(this.checkOptions(), this.options)` — options validation; on failure → `VR_NOT_PASS` (wrapped into `SLDR_ERROR_PREPARE_OPTIONS` → `SLDR_ERROR_INIT_DEVICE`).
4. `Container.registerDevice()`: `onRegister()` (ports not created yet — assign dynamic handlers), action-handler check, metric registration, input/output port creation, input-handler binding.
5. Connections created.
6. `onStart()` — **the start entry point**: all of the above is done; here you start the main work (timers, subscriptions, connections).
7. `await onStartAsync()` — async initialization the loader waits for on **every** device (e.g. opening file bases).

Stopping (reversible): `Container.stopDevice(id)` / `stopAll()` call `onStop()`, then `await onStopAsync()`, and set the device state to `stopped` (hence `running = false`). The device is **not destroyed** — restart it with `Container.startDevice(id)` (re-runs `onStart()` + `onStartAsync()`, ports and actions are enabled again).

Termination (irreversible): `onDestroy()` is called when the device is removed from a running service (`ServiceLoader.removeDevice()` → `Container.removeDevice()`). If it was running, it is stopped first (`onStop()` + `onStopAsync()`), and **only then** `onDestroy()`. On a plain process exit it is not called.

| Hook | Async | When it is called |
|---|---|---|
| `prepareOptions()` | no | before options validation |
| `checkOptions()` | no | returns the option rules |
| `onRegister()` | no | in `registerDevice()`, before start (assign dynamic handlers) |
| `onStart()` | no | in `runStart()` / `startDevice()`, step 1 |
| `onStartAsync()` | yes | in `runStart()` / `startDevice()`, step 2, awaited |
| `onStop()` | no | on stop (`stopDevice()` / `stopAll()`), only if the device was running |
| `onStopAsync()` | yes | on stop, awaited, after `onStop()` |
| `onBeforeAction(action, data)` | no | in `deviceAction()` **after** argument validation, **before** the action handler; returning `false` vetoes the action (`CONT_DEVICE_ACTION_VETOED`, fail-closed) |
| `onDestroy()` | no | on removal (after stop, if it was running) |

State machine: `CREATED → RUNNING → STOPPED → RUNNING …` (stop is reversible), and from any of those — `DESTROYED` (removal is irreversible). State is controlled **only** by the container.

## State and data

### storage — persistent state

```js
class MyDevice extends Device {
  inputs()  { return { 'set.cache': Port.standard() }; }
  storage   = { cache: {} };                    // automatically restored before onStart()

  inputSetCache(data) {
    this.storage.cache = data;
    this.save();                                // written to storage/<service-id>/<DeviceID>.json (default dir: ./storage)
  }
}
```

- Only JSON-serializable data.
- ⚠️ **Don't save often** — it's bad for the SSD.

### shares + render — live data for the UI

`shares` is a **plain object** (no reactivity). The subclass declares it as its own typed field — initial state + shape:

```js
class MyDevice extends Device {
  shares = { count: 0 };                        // the full structure right away (typed in the IDE)

  onStart() { this.render(); }                  // send the initial state

  inputConsoleLog(data) {
    this.shares.count++;
    this.render();                              // REQUIRED — mutating shares emits nothing
  }
}
```

How it works:

1. Describe the `shares` structure fully at creation (the UI relies on it).
2. **No auto-render**: mutating `shares` (writing a field, adding a key, `delete`, or reassigning the whole object) sends **nothing** — the device calls `render()` after the change.
3. In the `device.render` event, `trace` is a **live reference** to `shares`: the subscriber must treat it as read-only (mutating it changes the device state) and clone it itself (`structuredClone`) before sending it across a serialization boundary (postMessage, worker reply).
4. Keep only plain JSON data in `shares` (`Date`, `Map`, class instances pass as-is — no wrapper).
5. Sends are **queued** and not instant: batched per device (service option `renderDelay` — platform layer, [04](./04-platform.md)).
6. `render()` works at any point in the lifecycle, even after `removeDevice()`.

The data goes to clients over the `services.<id>.devices.<DeviceID>.render` channel.

## Metrics

Every `this.metric()` call emits a `device.metric` container event. On the VRack2 platform the worker forwards it to the master, where the unified journal stores it; reading — the `serviceDeviceMetric` command ([04-platform](./04-platform.md)). Started without the platform, the core boot-class `DeviceMetrics` stores metrics in the service itself.

```js
metrics() {
  return {
    'test.metric': Metric.one().descriptions('Metric description'),
    'boilers.*':   Metric.group()                        // wildcard key: * matches one dot-separated segment
      .descriptions('Per-boiler metrics')
      .list({ temp: Metric.one().descriptions('Boiler temperature') }),  // known members — not exhaustive, any name matching the pattern is accepted
  };
}

onStart() {
  setInterval(() => this.metric('test.metric', Math.sin(Date.now() / 100000)), 1000);
}
```

### Metric API

`Metric.one()` (exact key) / `Metric.group()` (wildcard key), `.descriptions(text)`, `.additional(obj)`, `.list({ member: Metric.one() })` — full reference: `vrack2-core/docs/04-Ports-Actions-Metrics.md`. Declaration is **metadata only**: storage, retention and the time unit (always ms) belong to the metrics engine (`JournalDbMetrics` / `VrackDbMetrics` boot classes), not to the device; retention is their option, aggregation over a period is `avg`.

**Writing a value**: `this.metric(path, value)` — `path` is a metric name (exact or a member of a declared group), `value` a number; returns `boolean`.

- Name: `[a-zA-Z0-9._*]`, short; concrete values go **into** the name (`boilers.42.temp`, `boilers.7.temp` — both admitted by the declared group `boilers.*`).
- Viewing — in the VRack2 Manager.

## Actions

Async methods of a device, invoked via the API (including from Manager):

```js
actions() {
  return {
    'test.action': Action.global()
      .requirements({ num: Rule.number().integer().default(1) }),   // input data validation (checked on EVERY call)
  };
}

// Name = 'action' + CamelCase: 'test.action' → actionTestAction
async actionTestAction(data) {
  // data is ALWAYS a single object; you can switch on data.command
  return { ok: true, echo: data };    // you must return something JSON-serializable
}
```

### Actions API

`Action.global()` (the only factory), `.requirements({key: Rule})` (input `data` validation — **checked on every call**, fail-closed), `.returns({key: Rule})` (recommended reply structure, documentation only), `.description(md)` — full reference: `vrack2-core/docs/04-Ports-Actions-Metrics.md`.

Handler: the method `action` + CamelCase (`get.state` → `actionGetState`) **or** `this.addActionHandler('get.state', fn)` in `onRegister()`.

Invocation (`Container.deviceAction(device, action, data)`), in order:

1. the device exists (`CONT_DEVICE_NF`);
2. the device is running (`CONT_DEVICE_STOPPED` if stopped);
3. the action is declared (`CONT_DEVICE_ACTION_NF`);
4. the handler exists (`CONT_DEVICE_ACTION_HANDLER_NF`);
5. `Validator.validate(action.requirements, data)` — fail-closed;
6. the `onBeforeAction(action, data)` hook runs — returning `false` vetoes the action (`CONT_DEVICE_ACTION_VETOED`);
7. the handler is called; its return value is the reply.

**Invoked from outside** (platform API, MCP, Manager): the running service's own commands are discovered with `serviceCommandsList`; routing and `data` formats — [04-platform](./04-platform.md), the "How commands are executed inside a service (submaster)" section.

## Service messages

The purposes of `terminal`/`notify`/`event`/`alert`/`error` — in the "Methods to CALL" table above.

- On the platform they are written to the unified journal **by default** (toggle: `journalEvents` in meta — [02](./02-service.md); reading — `serviceLog`).
- They go to clients over the `services.<id>.devices.<DeviceID>.<type>` channels; if nobody is subscribed — nobody gets them.
- Intercepting inside a service (subscribe in `onStart()`):

```js
onStart() {
  this.Container.on('device.alert', ({ device, data, trace }) => {
    // e.g. send to Telegram / save to a DB / notify another service
  });
}
```

`settings()` declares the channels a device uses — by default all of them: `terminal`, `notify`, `event`, `action`, `alert`, `error`, `render`, `status`.

The **`status`** channel is automatic — the device never calls or handles it in code. The container maintains a systematized status per device and emits a full snapshot on `device.status` at every change (fields and triggers — the "Container" section below).

## Database (`getDB()`)

A service-wide database — a boot-class declared in the `bootstrap` section (see [04-platform](./04-platform.md) for the platform's own use). A device reaches it via:

```js
getDB(id = 'DB')   // → BootDatabase
```

- `id` — the boot-class id from the bootstrap list; default `'DB'`. Not declared → `BTSP_CLASS_ID_NOT_FOUND`.
- Returns the **interface** `BootDatabase`, not a concrete adapter; if you need adapter methods, get its class via `Container.Bootstrap.getBootClass()`.
- The DB is guaranteed started **before** the device's `onStartAsync()` (boot-classes finish starting before devices).
- A device cannot close/stop the DB — it's a process-level resource, stopped only by `Bootstrap.destroyAll()`. Liveness check — `ping()` (throws if not alive).

Public API: `query(sql, params?)` → rows · `get(sql, params?)` → first row or `undefined` · `execute(sql, params?)` → `{ affectedRows, insertId? }` · `transaction(fn)` — auto `COMMIT`, on error in `fn` → `ROLLBACK` + `BDB_TRANSACTION_FAILED` · `ping()`. Params are positional (`?`) only. Errors are coded (`BDB_*`).

```js
class Track extends Device {
  async onStartAsync() {
    const db = this.getDB();
    const row = await db.get('SELECT * FROM tracks WHERE id = ?', [this.options.id]);
    this.shares.title = row && row.title;
  }

  actionPlay() {
    return this.getDB().transaction(async (tx) => {
      await tx.execute('INSERT INTO listens (track_id, ts) VALUES (?, ?)', [this.id, Date.now()]);
      await tx.execute('UPDATE tracks SET plays = plays + 1 WHERE id = ?', [this.id]);
    });   // atomic: either both, or neither
  }
}
```

## Container (this.Container)

`this.Container` — access to the service's container (EventEmitter) from any device.

Startup events (in the order they are generated):

1. `service.start.begin` → 2. `device.start` (per device) → 3. `service.start.end` →
4. `service.startAsync.begin` → 5. `device.startAsync` (per device) → 6. `service.startAsync.end` →
7. `service.ready.begin` → 8. `service.ready`

Stop / hot events:

- `service.stop.begin` → `device.stop` (per device, reverse order) → `service.stop.end`
- `service.connection` (on `addConnection`) · `device.remove` (on `removeDevice`)
- `device.metric.register` (on `registerDevice`)
- `device.action.before` (before an action handler)
- `device.status` (automatic, on every status change)

Device messages: `device.terminal`, `device.notify`, `device.event`, `device.alert`, `device.error`, `device.render`, `device.save`, `device.metric`, `device.terminate`.

Subscribe in `onRegister()`/`onStart()`/`onStartAsync()` — a subscription made after the service is already running may miss events that fired before it.

### Device status (container-maintained)

The container keeps one `IDeviceStatus` record per registered device:

| Field | Meaning |
|---|---|
| `id`, `type` | device id / `vendor.Class` |
| `state` | `registered` / `started` / `stopped` (the single source of lifecycle info; `Device.running` and the started-set are derived from it) |
| `since` | `Date.now()` (ms) of the last status change |
| `lastAlert`, `lastError` | last alert/error message — `{ data, trace, at }`, or `null` |
| `alertCount`, `errorCount` | counts since registration (terminate counts as an error) |

On every change a **full snapshot** is emitted on `device.status` (envelope `{ device, data: 'status', trace: <IDeviceStatus> }`): on registration, on successful start, on successful stop, and on `device.alert` / `device.error` / `device.terminate`.

Container accessors:

```js
this.Container.getDevice(id)          // the device instance or undefined
this.Container.hasDevice(id)          // registered?
this.Container.deviceList()           // array of all device ids
this.Container.getDeviceStatus(id)    // a copy of the status, or undefined
this.Container.deviceStatusList()     // copies of all statuses
this.Container.isRunning(id)          // true unless stopped/removed
this.Container.isStarted(id)          // passed onStart()+onStartAsync()?
this.Container.getStructure()         // the live structure (devices, actions, ports, metrics)
```

Access to other devices (rarely needed; usually ports are better):

```js
for (const deviceId in this.Container.devices) {
  const dev = this.Container.devices[deviceId];
  if (dev.type === 'my-vendor.MyDevice') dev.someMethod();
}
```

## Errors and service termination

Registration of typed errors (at the top of the device file):

```js
const { ErrorManager, Rule } = require('vrack2-core');

ErrorManager.register(
  'MyVendor',          // group (component/domain) — common for the errors of this module
  'MY_SHORT_CODE',     // the short unique identifier (this is what make()/isCode() use)
  'A human-readable description',
  { param: Rule.string().description('…') }   // rules documenting the additional data (NOT validated)
);

// Usage:
throw ErrorManager.make('MY_SHORT_CODE', { param: 'x' }).setTrace(new Error());
```

### ErrorManager / CoreError API

Full reference: `vrack2-core/docs/08-Errors.md`, which also owns the namespaced code lists (`EM_*`, `VR_*`, `CONT_*`, `SLDR_*`, `BTSP_*`, `BDB_*`, …).

Service termination:

```js
this.terminate(new Error('I cannot go on like this'));
```

> **Note:** `Device.terminate(error, action)` emits the `device.terminate` message — it does **not** stop the device by itself. Stopping a device is `Container.stopDevice()` / `stopAll()`; graceful shutdown of the whole service is `MainProcess.stop()`.

- Auto-reload kicks in only if **both** `meta.autoReload` **and** the global `autoReload` option of `ServiceManager` are on (the full condition, the exceptions, and the timer — [04-platform](./04-platform.md) § ServiceManager).
- To **forbid auto-reload** (a human needs to step in):

```js
const nError = ErrorManager.make('CONT_IGNORE_SERVICE_AUTORELOAD').add(err);
this.terminate(nError);
```

- Auto-reload **does not kick in anyway** for errors before the container is fully loaded:
  `SLDR_CONF_EXTENDS_PROBLEM`, `SLDR_ERROR_INIT_DEVICE`, `CONT_DEVICE_PROCESS_EXCEPTION`, `CONT_DEVICE_PROCESS_PROMISE_EXCEPTION`, `SLDR_ERROR_INIT_CONNECTION`.
- Unhandled exceptions kill the service (`uncaughtTerminate: true` by default — a service-level option, [04-platform](./04-platform.md)).

## Self-documentation

- The device's `description()` — markdown, visible in Manager.
- Fill in `.description()` for every port/option/metric/action.
- `default(v)` — the default value (applied); `example(v)` — an example for documentation (does not become a default). If you don't fill in `default` — fill in `example`.
- The service schema and the API are generated from the running code — the documentation is always up to date, nothing needs to be "documented by hand".

## TypeScript

Sources — `src/*.ts`, result — `devices/*.js` + `*.d.ts`, mapping — `list.json` with paths. Real implementation to copy: the platform itself, `devices/vrack2`.
