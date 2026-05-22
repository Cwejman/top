# Engine

This spec defines the foundation of the engine: an Entity Component System and a server-authoritative networking layer. Rendering (PixiJS integration), input handling, and gameplay-specific components and systems are out of scope and belong to their own specs.

## Definitions

- **Entity** — a non-zero unsigned integer ID. Unique within a World for its lifetime. Never reused.
- **Component** — a JSON-serializable plain object attached to an entity, identified by a unique string name. An entity has at most one component of any given name.
- **System** — a function `(world, dt) => void` invoked once per tick in registration order. Systems hold no state.
- **World** — owns entities, components, systems, and a tick counter.
- **Tick** — one invocation of `World.tick(dt)`. `dt` is elapsed seconds. The server pins `dt = 1/30`.
- **Replicated component** — a component whose name is in the World's `replicated` set, declared at construction.
- **NetworkId** — a component `{ id: number }` present on every replicated entity. Identifies the entity across server and clients.
- **Snapshot** — a server-produced message describing the state of every replicated entity at a given tick.
- **Transport** — a bidirectional message channel. In production a WebSocket; in tests an in-memory pair.

## TypeScript surface

```ts
export type EntityId = number;
export type System = (world: World, dt: number) => void;

export interface WorldOptions {
  replicated: string[];
}

export interface World {
  createEntity(): EntityId;
  destroyEntity(id: EntityId): void;
  addComponent<T>(id: EntityId, name: string, data: T): void;
  removeComponent(id: EntityId, name: string): void;
  getComponent<T>(id: EntityId, name: string): T | undefined;
  query(names: string[], opts?: { without?: string[] }): Iterable<EntityId>;
  addSystem(name: string, fn: System): void;
  tick(dt: number): void;
  currentTick(): number;
}

export function createWorld(opts: WorldOptions): World;

export interface Transport {
  send(frame: string): void;
  onMessage(handler: (frame: string) => void): void;
  onOpen(handler: () => void): void;
  onClose(handler: () => void): void;
  close(): void;
}

export interface ServerOptions { world: World; }
export interface Server {
  addClient(transport: Transport): void;
  removeClient(transport: Transport): void;
  createReplicatedEntity(): EntityId;
  tick(): void;
}
export function createServer(opts: ServerOptions): Server;

export interface ClientOptions { world: World; transport: Transport; }
export interface Client {
  applyPending(): void;
}
export function createClient(opts: ClientOptions): Client;
```

Components are JSON-serializable plain objects: no methods, no class instances, no `Map`/`Set`. Component name and shape are bound by convention, not by the type system.

Components live in the World, indexed by `(entityId, name)`. No subsystem caches component data across ticks.

## ECS Rules

### Components

| Name        | Shape                              | Replicated |
|-------------|------------------------------------|------------|
| `Position`  | `{ x: number; y: number }`         | yes        |
| `Velocity`  | `{ dx: number; dy: number }`       | no         |
| `Sprite`    | `{ textureId: string }`            | yes        |
| `NetworkId` | `{ id: number }`                   | yes        |

`Position` is in world-space pixels. `Velocity` is in pixels per second. `textureId` is an opaque string the renderer resolves.

### World behavior

- `createEntity()` returns a fresh non-zero ID, never previously returned by this World. The World's Entity allocator is independent of the server's `NetworkId` allocator.
- `destroyEntity` removes every component attached to the entity. Calling on a destroyed or never-existent ID is a no-op.
- `addComponent` on an entity that already has the component overwrites it. Calling on a destroyed or never-existent ID is a no-op.
- `removeComponent` is a no-op if the component or entity is absent.
- `getComponent` returns `undefined` if the component or entity is absent.
- `query(names, opts?)` yields live entities that have every component in `names` and no component in `opts.without`, in ascending entity-ID order. `query([])` yields every live entity in ascending entity-ID order. The result is a stable snapshot of matching IDs at the moment iteration begins: subsequent mutations (`createEntity`, `destroyEntity`, `addComponent`, `removeComponent`) do not affect the in-progress iteration's ID list, but `getComponent` calls within the iteration see current state.
- `addSystem` registers a system under a unique name. Re-registering the same name replaces the system but preserves its registration position.
- `tick(dt)` invokes every registered system in registration order with the same `dt`, then increments the internal tick counter by 1.
- `currentTick()` returns the number of completed ticks. A freshly-constructed World returns 0.

Systems mutate components in place. This is a deliberate exception to declarative style, justified by per-tick allocation cost on the game-loop hot path.

### Foundation system

- **MovementSystem** — for every entity with both `Position` and `Velocity`, update `position.x += velocity.dx * dt` and `position.y += velocity.dy * dt`.

### Verifiable properties

- **E1.** `createEntity()` returns a non-zero ID. `getComponent(id, "Position")` immediately after returns `undefined`.
- **E2.** After `addComponent(id, "Position", {x:1,y:2})`, `getComponent(id, "Position")` deep-equals `{x:1,y:2}`.
- **E3.** After `addComponent(id, "Position", a)` then `addComponent(id, "Position", b)`, `getComponent(id, "Position")` deep-equals `b`.
- **E4.** After `destroyEntity(id)`, `query(any)` does not yield `id` and `getComponent(id, any)` returns `undefined`.
- **E5.** `query(["A","B"])` yields exactly the live entities that have both `A` and `B`, in ascending ID order.
- **E6.** `query(["A"], { without: ["B"] })` yields exactly the live entities that have `A` and do not have `B`, in ascending ID order.
- **E7.** `createEntity` never returns the same ID twice within a World's lifetime.
- **E8.** Given an entity with `Position {0,0}` and `Velocity {10,0}`, with only `MovementSystem` registered, after `world.tick(0.5)` its `Position` deep-equals `{x:5,y:0}`.
- **E9.** Systems run in registration order. Replacing a system by name preserves its position.
- **E10.** `addComponent`, `removeComponent`, `getComponent`, and `destroyEntity` called on a destroyed or never-existent ID do not throw.
- **E11.** Calling `destroyEntity(id)` mid-iteration on an entity yielded earlier in the same `query` does not affect the iteration's ID list; `getComponent(id, _)` within the iteration after the destroy returns `undefined`.
- **E12.** After `world.tick(_)`, `world.currentTick()` equals its prior value plus 1.

## Networking Rules

The server owns the authoritative World. Clients own a replica World built from snapshots. Clients do not simulate; they apply server state and render it.

### Transport

In production: WebSocket, JSON text frames, exactly one JSON message per frame. In tests: any object satisfying the `Transport` interface (typically a pair of in-memory channels). Binary frames are rejected. On malformed JSON: the client logs and drops the frame; the server logs and closes the offending connection.

### Tick rate and timing

Server tick rate is nominally 30 Hz. `Server.tick()` advances the World by `dt = 1/30` (constant) and emits exactly one snapshot. The server never skips ticks: under load the wall-clock cadence relaxes but the tick counter remains contiguous.

The snapshot for tick N is emitted *after* all systems have run for tick N. Snapshot `tick` equals `world.currentTick()` immediately after the World's tick increment.

### Messages

**Server → Client**

```ts
{
  type: "snapshot",
  tick: number,
  entities: Array<{
    nid: number,
    components: Record<string, unknown>
  }>
}
```

A snapshot lists every replicated entity at tick `tick`. `entities` is ordered ascending by `nid`. For each entity, `components` contains every replicated component the entity currently has, keyed by component name — except `NetworkId`, which is carried solely by `nid` and never appears inside `components`. Snapshots are full; delta encoding is out of scope.

**Client → Server**

```ts
{
  type: "input",
  seq: number,
  clientTick: number,
  action: string,
  payload: unknown
}
```

`seq` is a per-client monotonic counter starting at 0. `clientTick` is the client's `lastAppliedTick` at the moment the input was issued, or `-1` if no snapshot has yet been applied. The set of valid `action` strings and `payload` shapes is defined by gameplay specs, not this one.

### Replication

- The set of replicated component names is fixed at World construction via `createWorld({ replicated })`. Server and clients must construct their Worlds with identical sets.
- The server allocates `NetworkId.id` from a monotonic counter starting at 1, separate from any World's Entity allocator. IDs are never reused for the lifetime of the server process. Clients never allocate `NetworkId.id`.
- `Server.createReplicatedEntity()` creates a new entity in the server's World, attaches `NetworkId { id }` with the next allocated `id`, and returns the entity ID. This is the only sanctioned path to create a replicated entity.
- A snapshot includes a component for an entity iff that component is replicated and the entity has it. `Velocity` and other local components never appear.

### Snapshot application (client)

**Post-condition.** After application of snapshot S, every replicated component of every entity in the client's World matches S exactly, and no entity with a `NetworkId` exists locally whose `id` is absent from S. Local entities without `NetworkId` are untouched.

One valid realization, performed atomically with respect to the next render frame:

1. For each entity in the snapshot, find the local entity whose `NetworkId.id` matches `nid`. If none, create one and add `NetworkId { id: nid }`.
2. For each component in the entry's `components`, set that component on the local entity (overwriting any prior value). Names not in the client's `replicated` set are logged and skipped.
3. For each replicated component (other than `NetworkId`) on the local entity that is not listed in the entry's `components`, remove it.
4. Destroy any local entity that has a `NetworkId` whose `id` does not appear in the snapshot.

**Stale and coalesced snapshots.** The client tracks `lastAppliedTick`, initialized to `-1`. On `Client.applyPending()`:
- Discard every queued snapshot with `tick <= lastAppliedTick`.
- If multiple queued snapshots remain, keep only the highest-`tick` one and discard the rest.
- Apply that snapshot and set `lastAppliedTick` to its `tick`.

### Connection lifecycle

The server sends its next scheduled snapshot to a newly-connected client on the first `Server.tick()` after the transport's `open` event. No "join" handshake message is required. A client that closes and reopens its transport is treated as a fresh client; the server retains no state across reconnects.

### Verifiable properties

- **N1.** Given a server with one replicated entity `{ nid 7, Position {3,4}, Sprite "rock" }` and an empty client World, after one `Server.tick()` and one `Client.applyPending()`, the client has exactly one entity with `NetworkId.id === 7`, `Position` deep-equal to `{3,4}`, and `Sprite` deep-equal to `{textureId:"rock"}`.
- **N2.** Given N1's outcome, after the server changes the entity's `Position` to `{5,5}` and another tick + apply, the client's entity has `Position` deep-equal to `{5,5}`.
- **N3.** Given N1's outcome, after the server destroys the entity and another tick + apply, the client has no entity with `NetworkId.id === 7`.
- **N4.** No snapshot ever contains a `Velocity` component, nor a `NetworkId` component inside the `components` field.
- **N5.** If the server removes a replicated component from an entity (without destroying it) and a snapshot is applied, the client's entity no longer has that component.
- **N6a.** Consecutive snapshots emitted by the server have `tick` values differing by exactly 1. The first snapshot the server ever emits has `tick: 0`.
- **N6b.** After `Client.applyPending()` applies a snapshot with `tick T`, the client's `lastAppliedTick` equals `T` and any subsequently delivered snapshot with `tick <= T` is discarded.
- **N7.** A client joining mid-game receives its first snapshot on the next `Server.tick()` after its transport's `open` event. After applying it, the client's replicated state matches the server's at that tick.
- **N8.** Local-only client entities (without `NetworkId`) are not destroyed by snapshot application.
- **N9.** If two snapshots arrive between calls to `Client.applyPending()`, only the higher-tick snapshot's state is reflected in the World after the call.
- **N10.** Given an entity with `Position {0,0}` and `Velocity {30,0}` on the server and `MovementSystem` registered, after one `Server.tick()` the emitted snapshot's `Position` is `{x:1,y:0}` (state after systems ran; `dt = 1/30`).
- **N11.** A server and a client built from independent compatible implementations of this spec interoperate: every property above still holds.

## Choices

Where the spec made a call and the opposing option also has merit, the call and its tradeoff:

- **Mid-tick mutation: stable iteration over command buffer.** `query` results are a stable snapshot of IDs, so a system may freely call `destroyEntity` or `createEntity` mid-tick (E11). A command-buffer alternative — queue all mutations, apply between systems — has real merit: it makes cross-system ordering explicit and easier to reason about, and avoids the surprise of mid-iteration entities being "alive but componentless". The stable-iteration call wins on smaller API surface and the directness CORE prefers.
- **String component names over typed tokens.** `addComponent<T>(id, name, data)` leaves `T` unbound to `name`; typos fail silently. A `defineComponent<T>(name)` token returning a branded handle would close the typing gap at zero runtime cost. The string-name call wins on simplicity ("dumb is smart"); the token pattern earns its place if typo-driven bugs accumulate.
- **`World` blob over split read/write interfaces.** All ten methods on one interface; pure queries and mutators co-mingled. Splitting into `WorldQuery` and `WorldCommands`, with systems receiving `(query, commands, dt)`, would make purity boundaries explicit and align tighter with "favour pure functions / decouple side effects". The blob wins on simplicity and matches the vanilla-TS stance; the split is the right move when systems grow numerous enough that the boundary becomes load-bearing.
- **In-place system mutation over per-tick allocation.** Systems mutate component data directly. A return-new-state alternative is more declarative but allocates per entity per tick. In-place wins on the game-loop hot path.
- **Input wire shape carries `seq` and `clientTick`.** Adding these fields costs almost nothing now and preserves the option to add client-side prediction without a wire bump. Staying minimal (`action` + `payload` only) has merit on YAGNI grounds; the spec accepts the marginal cost to keep the door open.
- **Snapshot apply as post-condition plus a realization.** The contract is the post-condition; the 4-step list is documentation, not law. An imperative-only specification would be tighter and easier to verify line-by-line, but anchoring on the post-condition keeps two independent implementations interoperable even when they realize the steps differently — which directly serves convergence (CORE grading axis 3).
