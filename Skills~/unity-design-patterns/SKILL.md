---
name: unity-design-patterns
description: Choose, implement and review design patterns in a Unity / C# project that uses the DesignPatterns package (com.emreemiroglu.designpatterns). Use whenever the user wants to add or refactor code with a pattern (e.g. "add undo", "make a state machine for the enemy", "use a factory for bullets", "chain these checks", "decouple the UI from health", "share tile data", "lazy-load this texture"), asks which pattern fits or whether one is overkill, names any GoF pattern, singleton or service locator, or needs tests for pattern-based code. Also use when code references Handler<T>, CommandInvoker, IUndoableCommand, StateMachine<T>, IState<T>, IStrategy<,>, Subject<T>, MementoHistory<T>, Mediated, Template<T>, Builder<T>, Factory<T>, Prototype<T>, Singleton<T>, MonoSingleton<T>, ServiceLocator, Composite<T>, Decorator<T>, FlyweightFactory<,>, Proxy<T>, Bridge<T> or a DesignPatterns.Runtime namespace.
---

# Unity DesignPatterns

DesignPatterns is a small library of **minimal, generic base types** for classic design
patterns in Unity (6000.2+) / C#. It gives the *skeleton* of each pattern; the user's game
code supplies the concrete classes. Your job with this skill is to:

1. decide **whether** a pattern is warranted and **which one** fits,
2. implement it **on top of the package's base types** (not by re-inventing them),
3. respect each base type's exact semantics and Unity pitfalls,
4. keep the result DI-friendly, testable and simple.

## Hard rules

1. **Problem first.** Only introduce a pattern for a concrete problem the user has
   (duplication, rigid branching, coupling, undo, varying creation…). If the code is simple
   and unlikely to change, say so and keep it plain. Rule of thumb: *if removing the pattern
   makes the code clearer, it was unnecessary.* See `references/selection.md`.
2. **Use the package, don't copy it.** If the package is installed, derive from / implement its
   types (`using DesignPatterns.Runtime.…`). Never paste the package's base classes into the
   user's project, and never edit files under `Packages/` or `Library/PackageCache/` — the
   package is installed via UPM git URL and is read-only. Missing feature → write a thin
   extension/subclass in the user's code (see `references/api.md` for ready-made ones).
3. **Check installation and assembly references first.**
   - Installed? Look for `com.emreemiroglu.designpatterns` in `Packages/manifest.json`
     (or `Packages/packages-lock.json`). If missing, tell the user to add it via
     *Package Manager → Add package from git URL* →
     `https://github.com/Emre-Emiroglu/DesignPatterns.git`.
   - The runtime assembly `DesignPatterns.Runtime` is auto-referenced, so code in
     `Assembly-CSharp` sees it. If the user's code lives in its **own asmdef**, add
     `"DesignPatterns.Runtime"` to that asmdef's `references` — otherwise you get
     `CS0246: The type or namespace name 'DesignPatterns' could not be found`.
4. **Exact namespaces.** Each pattern has its own namespace:
   `DesignPatterns.Runtime.{Architectural | Behavioral.<Pattern> | Creational.<Pattern> | Structural.<Pattern>}`
   (e.g. `DesignPatterns.Runtime.Behavioral.State`). Full list in `references/api.md`.
5. **Name clash: `IObserver<T>`.** `DesignPatterns.Runtime.Behavioral.Observer.IObserver<T>`
   clashes with `System.IObserver<T>` when a file also has `using System;`. Use an alias
   (`using IObserver = …Observer.IObserver<int>;`) or the fully-qualified name.
6. **Follow the package's code style** in code you write next to it: `sealed` concrete
   classes, `_camelCase` private fields, PascalCase protected fields, expression-bodied
   members for one-liners, `#region` blocks (`Fields`, `ReadonlyFields`, `Properties`,
   `Constructor`, `Core`, `Executes`), XML `<summary>` docs on public API — unless the user's
   project clearly uses another style; then match theirs.
7. **Prefer explicit dependencies.** Pass collaborators through constructors / `Init` methods.
   Reach for `Singleton`/`MonoSingleton`/`ServiceLocator` only for truly global services, and
   mention the trade-off when you do. With a DI container (Zenject, VContainer), let the
   container own lifetimes and use the patterns for structure only.

## Workflow

1. **Understand the problem.** Read the relevant code. Identify what varies, what is coupled,
   and what must be reversible / shared / deferred.
2. **Pick the pattern** with the decision table below (details and anti-patterns in
   `references/selection.md`). If two fit, prefer the simpler one; don't stack patterns for one
   responsibility (e.g. Singleton + Factory + Service Locator).
3. **Check the base type's semantics** in `references/api.md` — several have sharp edges
   (e.g. `Builder.Build()` does not reset, `MementoHistory.Undo()` returns the *last saved*
   snapshot, `Subject.Notify` breaks if an observer unsubscribes during notification,
   `MonoSingleton.Instance` never creates an object).
4. **Write the concrete classes.** Start from `templates/` (replace `__NAME__`, `__TYPE__` etc.)
   or adapt a complete example from `references/examples.md`. Put files in the user's existing
   folder structure / namespace; don't invent a new architecture.
5. **Wire it up** at the composition root (bootstrap `MonoBehaviour`, installer, or the owning
   class). MonoBehaviours own Unity callbacks and forward them (e.g. `Update` →
   `stateMachine.Update(this)`).
6. **Test** pure-C# patterns with EditMode NUnit tests; MonoBehaviour-based ones
   (`MonoSingleton`, `PersistentMonoSingleton`) need PlayMode tests. See `references/api.md#testing`.
7. **Report** what you added, which pattern and *why*, and any manual Unity step
   (asmdef reference, adding a component to a scene, creating a ScriptableObject asset).

## Decision table

| Problem in the user's code | Pattern | Package type(s) |
|---|---|---|
| Ordered checks / pipeline where the first matching handler wins (input, damage modifiers, validation) | Chain of Responsibility | `Handler<T>`, `IHandler<T>` |
| Actions that must be queued, replayed or **undone** (moves, editor tools, input rebinding) | Command | `ICommand`, `IUndoableCommand`, `CommandInvoker` |
| Traverse a custom structure without exposing it | Iterator | `IIterator<T>`, `IIterable<T>` (no concrete iterator shipped; plain `IEnumerable<T>`/`foreach` is often enough) |
| Many UI widgets / systems talking to each other directly | Mediator | `IMediator`, `IMediated`, `Mediated` |
| Snapshot + restore state (undo, checkpoints) | Memento | `IMemento`, `IOriginator<T>`, `MementoHistory<T>` |
| Others must react when a value changes (health → UI, score → achievements) | Observer | `ISubject<T>`, `Subject<T>`, `IObserver<T>` (for project-wide events: the SignalBus package) |
| Big `switch`/`if` on a mode/state with enter/exit logic (AI, player, game flow) | State | `IState<TContext>`, `StateMachine<TContext>` |
| Swap an algorithm at runtime (AI behaviour, damage formula, sorting) | Strategy | `IStrategy<TInput, TResult>` |
| Same algorithm skeleton, different steps (level loading, turn processing) | Template Method | `Template<TContext>` |
| Add operations over a fixed object structure without changing it | Visitor | `IVisitor<T>`, `IVisitable<T>` |
| Families of related objects per platform/theme | Abstract Factory | *(no base type — plain interfaces)* |
| Complex object with many optional parts | Builder | `IBuilder<T>`, `Builder<T>`, `Director<T>` |
| Centralise / vary object creation | Factory Method | `IFactory<T>`, `Factory<T>` |
| Create objects by cloning a configured instance / ScriptableObject | Prototype | `IPrototype<T>`, `Prototype<T>`, `ScriptablePrototype<T>` |
| Exactly one instance, global access | Singleton | `Singleton<T>`, `MonoSingleton<T>`, `PersistentMonoSingleton<T>` |
| Resolve services by type without DI | Service Locator | `ServiceLocator` |
| Use a legacy / third-party API through your own type | Adapter | `IAdapter<T>` |
| Abstraction and implementation vary independently (controller × input backend) | Bridge | `Bridge<T>`, `IBridgeImplementation` |
| Tree of parts treated uniformly (UI hierarchy, skill tree, inventory bags) | Composite | `IComposite<T>`, `Composite<T>` |
| Add behaviour/data to an object by wrapping it (weapon mods, stat buffs) | Decorator | `IDecorator<T>`, `Decorator<T>` |
| One simple entry point over several subsystems | Facade | *(no base type — plain class)* |
| Many objects share the same heavy data (tiles, bullet configs) | Flyweight | `IFlyweight<TKey>`, `FlyweightFactory<TKey, TFlyweight>` |
| Lazy-load, cache or guard access to an expensive object | Proxy | `IProxy<T>`, `Proxy<T>` |
| MVC / MVCS structure | — | the ModelViewMediatorController package |

## Quick reference (most used)

```csharp
using DesignPatterns.Runtime.Behavioral.State;

public sealed class EnemyBrain : MonoBehaviour
{
    private readonly StateMachine<EnemyBrain> _stateMachine = new();
    private readonly IState<EnemyBrain> _idle = new IdleState();
    private readonly IState<EnemyBrain> _chase = new ChaseState();

    private void Start() => _stateMachine.ChangeState(_idle, this);
    private void Update() => _stateMachine.Update(this);   // the machine never ticks itself
    public void OnPlayerSeen() => _stateMachine.ChangeState(_chase, this);
}
```

```csharp
using DesignPatterns.Runtime.Behavioral.Command;

var invoker = new CommandInvoker();
invoker.Execute(new MoveCommand(player, Vector3.forward)); // undoable → pushed to history
invoker.Undo();                                            // no-op when history is empty
```

```csharp
using DesignPatterns.Runtime.Architectural;

ServiceLocator.Register<IAudioService>(new AudioService()); // key = the generic type argument!
var audio = ServiceLocator.Resolve<IAudioService>();        // throws InvalidOperationException if missing
```

All types, members and edge cases: `references/api.md`. Complete game-ready examples for
every pattern: `references/examples.md`. When to (not) use each pattern and anti-patterns:
`references/selection.md`.

## Common mistakes

| Symptom | Cause → fix |
|---|---|
| `CS0246 … 'DesignPatterns' could not be found` | Package not installed, or user asmdef lacks a `DesignPatterns.Runtime` reference. |
| `CS0104 'IObserver<>' is an ambiguous reference` | `using System;` + Observer namespace → alias or fully-qualify (rule 5). |
| `CS1547 Keyword 'void' cannot be used in this context` | `IStrategy<TIn, void>` is invalid C#; return a value (`bool`, a result struct) or use `Action<T>`. |
| `Service of type X is not registered` | Registered under the concrete type: `Register(new AudioService())` infers `AudioService`; use `Register<IAudioService>(…)`. Or registration ran later than resolution. |
| Services/singletons keep stale state between Play sessions | Domain reload disabled → static state survives. Call `ServiceLocator.Clear()` in bootstrap; avoid stateful `Singleton<T>` or reset it via `[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]`. |
| `MonoSingleton.Instance` is `null` + error log | It only *finds* an object in the scene, never creates one. Put the component in the scene (or a bootstrap prefab). |
| Singleton overriding `Awake` breaks / duplicates survive | Override must call `base.Awake()` first, and return early if the object is being destroyed. |
| `InvalidOperationException: Collection was modified` in `Subject.Notify` | Observer subscribed/unsubscribed inside `OnNotified`. Defer it, or override with a snapshot (see api.md). |
| Two builds return the same object / later build mutates the first | `Builder.Build()` does not reset; call `Reset()` (or reset inside `Build`). |
| Undo restores the wrong snapshot | `MementoHistory.Undo()` pops the most recently *saved* memento; save the state *before* changing it. |
| Clone shares lists/arrays with the original | `Prototype<T>.Clone()` is a shallow `MemberwiseClone`; override `Clone` to deep-copy reference fields. |
| `NullReferenceException` in `StateMachine.ChangeState` | `newState` was null. Pass a state object (use a "None"/idle state instead of null). |
| State never updates | Nothing calls `stateMachine.Update(context)`; forward it from a MonoBehaviour `Update`. |
| Leaked observers / callbacks on destroyed objects | Subjects hold strong references; unsubscribe in `OnDisable`/`OnDestroy`. |

## Tests

The package's own tests are EditMode NUnit tests for every pure-C# pattern and PlayMode tests
for `MonoSingleton` / `PersistentMonoSingleton`. For the user's code, write EditMode tests
(asmdef referencing `DesignPatterns.Runtime`, `UnityEngine.TestRunner`, `UnityEditor.TestRunner`,
with `nunit.framework.dll`) that assert the pattern's *intent* (e.g. "undo restores the previous
position", "the second handler handles what the first rejects"). See `references/api.md#testing`.
