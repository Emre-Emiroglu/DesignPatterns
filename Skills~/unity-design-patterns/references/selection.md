# Choosing (and not choosing) a pattern

## Contents
- [Decision process](#decision-process)
- [Pattern by pattern: use / avoid / Unity notes](#pattern-by-pattern)
- [Confusable pairs](#confusable-pairs)
- [Anti-patterns](#anti-patterns)
- [Patterns and Dependency Injection](#patterns-and-dependency-injection)

## Decision process

1. **Name the pain.** What exactly hurts today? (duplicated `switch`, a class that knows ten
   others, no undo, slow loading, GC spikes from many identical objects…). No pain → no pattern.
2. **Name what varies.** Behaviour → Strategy/State/Template Method. Creation → Factory/Builder/
   Prototype. Structure → Composite/Decorator. Communication → Observer/Mediator/Command.
3. **Pick the lightest option.** A C# `event`/`Action`, a `Dictionary<Key, Func<…>>`, a
   `[SerializeField]` reference or a plain method is often enough. Prefer them when they solve it.
4. **One pattern per responsibility.** If you need three patterns to create one object, the
   ownership is unclear — stop and ask the user.
5. **Explain the choice** to the user in one or two sentences (problem → pattern → benefit).

Use a pattern when you observe duplication or rigid code, when behaviour/creation changes
often, when systems must be decoupled, or to make design intent explicit. Avoid it when the
problem is simple and stable, when it adds more abstraction than value, when readability
suffers, or when you would be guessing future requirements.

## Pattern by pattern

| Pattern | Use when | Avoid when | Unity notes |
|---|---|---|---|
| Service Locator | Small projects, prototypes, tooling, transitional code towards DI | Large codebases; anything that needs explicit, testable dependencies | Static state survives domain-reload-off Play sessions → `Clear()` in bootstrap. Register in one bootstrap, early (`[DefaultExecutionOrder(-1000)]` or before scene load). |
| Chain of Responsibility | Several candidates may handle a request, order matters, set changes (input contexts, damage absorption: shield → armor → health) | Exactly one handler always; a simple `if/else` of 2–3 cases | Build the chain in `Awake`/constructor, not per frame. |
| Command | Undo/redo, replays, input rebinding, queued/AI-issued actions, networking intents | Fire-and-forget calls with no queue/undo need | Commands should be small plain objects; avoid capturing destroyed `GameObject`s in long histories. |
| Iterator | Custom traversal order or cursor that persists (turn order, playlist) | Plain collections — use `foreach`/`IEnumerable<T>` | Avoid LINQ/iterators allocating in hot `Update` loops. |
| Mediator | Many-to-many interactions (UI screens, a room's puzzle pieces) | Two objects talking; project-wide events (use SignalBus/events) | MonoBehaviours implement `IMediated`; the mediator is often the screen/controller. |
| Memento | Snapshot/restore (undo in editors, checkpoints, rewind) | State is huge and changes every frame (store deltas/commands instead) | Snapshots must deep-copy; for save files serialise to JSON instead. |
| Observer | One source, many listeners reacting to changes (HP → bar, audio, achievements) | A single listener (call it directly); global event bus needs (SignalBus) | Always unsubscribe in `OnDisable`; C# `event Action<T>` is an equally valid lighter choice. |
| State | Object behaves differently per mode with enter/exit logic (AI, player controller, game flow) | Two states toggled by a bool; animation-only states (use Animator) | Forward `Update` from a MonoBehaviour; keep state instances as fields. |
| Strategy | Interchangeable algorithms chosen at runtime/config (AI personality, pathfinding, scoring) | Only one algorithm exists | Expose via `[SerializeReference]` or ScriptableObject strategies for designer choice. |
| Template Method | Fixed sequence with varying steps (level loading, turn resolution, tutorial step) | Steps vary independently in combination (use Strategy) | Keep `Execute` the only public entry. |
| Visitor | Many operations over a stable type hierarchy (save, export, damage calc across enemy types) | Hierarchy changes often (every new type touches all visitors) | Mostly for tooling/serialisation code. |
| Abstract Factory | Families must match (mobile vs desktop UI, theme packs) | Single product | Often a ScriptableObject per family. |
| Builder | Many optional parameters, validation before creation, readable test data | 2–3 required fields (use a constructor) | Great for test fixtures; reset between builds. |
| Factory Method | Creation logic varies or needs setup (prefab + inject + pool) | `new Foo()` is all that happens | Combine with pooling inside `CreateInternal`. |
| Prototype | Many configured variants cloned at runtime; ScriptableObject runtime copies | Construction is cheap and simple | `ScriptablePrototype` to avoid mutating the asset at runtime. |
| Singleton | Truly global, single-instance infrastructure (audio, scene loader) | Anything gameplay-specific, anything you want to unit test, "for convenience" | Prefer one bootstrap object; `Persistent…` for cross-scene managers only. |
| Adapter | Integrating legacy/third-party APIs/SDKs behind your own interface | You own both sides (just change the API) | Wrap platform SDKs (ads, analytics) so tests can fake them. |
| Bridge | Two independent dimensions of variation (controller × input device, renderer × platform) | Only one dimension varies (use Strategy) | |
| Composite | Part–whole trees treated uniformly (UI tree, skill tree, nested inventories) | Flat lists | Transform hierarchy already is a composite — don't duplicate it without reason. |
| Decorator | Stackable add-ons at runtime (weapon mods, stat buffs, logging wrappers) | A fixed set of combinations (use data/flags) | Keep the decorated interface small. |
| Facade | Simplify a cluster of subsystems for callers (GameFacade.StartGame) | It turns into a god object | Keep it thin: orchestrates, doesn't implement. |
| Flyweight | Thousands of objects share identical heavy data (tiles, bullets, trees) | Few objects; data differs per instance | ScriptableObjects are natural flyweights; GPU instancing for rendering. |
| Proxy | Lazy loading, access control, caching, remote stand-in | Object is cheap and always needed | Synchronous loading only; async needs its own API. |

## Confusable pairs

- **State vs Strategy:** state objects decide/trigger transitions and have enter/exit; strategies
  are chosen from outside and are stateless algorithms.
- **Decorator vs Proxy:** decorator *adds* behaviour and stacks; proxy *controls access* to the
  same behaviour (lazy, guard, cache).
- **Adapter vs Facade:** adapter makes one interface fit another; facade simplifies many.
- **Mediator vs Observer:** mediator knows the participants and coordinates them; observer
  broadcasts to anonymous listeners.
- **Factory Method vs Abstract Factory vs Builder:** one product / family of products /
  one complex product step by step.
- **Command vs Memento for undo:** commands store *how to reverse*; mementos store *what it
  was*. Use commands for discrete actions, mementos when reversal logic is hard.
- **Composite vs Decorator:** both wrap; composite has many children (tree), decorator exactly one.

## Anti-patterns

- **Singleton overuse.** Hidden dependencies, hard tests, tight coupling. Prefer explicit
  passing or DI; keep singletons for stateless/global infrastructure.
- **Service Locator abuse.** Hidden dependencies, unclear lifetimes, harder tests. Acceptable for
  small projects, transitional architectures and tooling. Resolve once (in `Awake`/constructor)
  and cache, never in `Update`.
- **Pattern stacking.** e.g. Singleton + Factory + Service Locator for the same responsibility →
  unclear ownership and missing architecture decisions.
- **Speculative generality.** Interfaces with one implementation "for later", strategies with one
  strategy. Wait for the second case.
- **God mediator/facade.** If it contains game logic instead of delegating, split it.
- **String-typed everything.** Mediator event ids and service keys as scattered literals → use
  constants or types.

## Patterns and Dependency Injection

Complementary: patterns describe structure/behaviour, DI wires lifetimes. The package is
DI-friendly (explicit constructors, interfaces first, little static usage). With Zenject /
VContainer: bind factories (`IFactory<T>`), strategies and states through the container; replace
`Singleton`/`ServiceLocator` with container singletons; keep MonoSingleton only where the
container isn't available.
