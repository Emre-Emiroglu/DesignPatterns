# DesignPatterns API reference

Package: `com.emreemiroglu.designpatterns` · Assembly: `DesignPatterns.Runtime` (auto-referenced,
no editor assembly). Unity 6000.2+. Everything except `MonoSingleton`, `PersistentMonoSingleton`
and `ScriptablePrototype` is plain C# with no `UnityEngine` dependency. Nothing is thread-safe
except `Singleton<T>.Instance`.

## Contents
- [Namespaces](#namespaces)
- [Architectural](#architectural) — ServiceLocator
- [Behavioral](#behavioral) — Chain of Responsibility, Command, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor
- [Creational](#creational) — Builder, Factory Method, Prototype, Singleton
- [Structural](#structural) — Adapter, Bridge, Composite, Decorator, Flyweight, Proxy
- [Patterns without a base type](#patterns-without-a-base-type)
- [Extending without editing the package](#extending-without-editing-the-package)
- [Testing](#testing)

## Namespaces

| Namespace | Types |
|---|---|
| `DesignPatterns.Runtime.Architectural` | `ServiceLocator` |
| `DesignPatterns.Runtime.Behavioral.ChainOfResponsibility` | `IHandler<T>`, `Handler<T>` |
| `DesignPatterns.Runtime.Behavioral.Command` | `ICommand`, `IUndoableCommand`, `CommandInvoker` |
| `DesignPatterns.Runtime.Behavioral.Iterator` | `IIterator<T>`, `IIterable<T>` |
| `DesignPatterns.Runtime.Behavioral.Mediator` | `IMediator`, `IMediated`, `Mediated` |
| `DesignPatterns.Runtime.Behavioral.Memento` | `IMemento`, `IOriginator<TMemento>`, `MementoHistory<TMemento>` |
| `DesignPatterns.Runtime.Behavioral.Observer` | `ISubject<T>`, `Subject<T>`, `IObserver<T>` |
| `DesignPatterns.Runtime.Behavioral.State` | `IState<TContext>`, `StateMachine<TContext>` |
| `DesignPatterns.Runtime.Behavioral.Strategy` | `IStrategy<TInput, TResult>` |
| `DesignPatterns.Runtime.Behavioral.TemplateMethod` | `Template<TContext>` |
| `DesignPatterns.Runtime.Behavioral.Visitor` | `IVisitor<T>`, `IVisitable<T>` |
| `DesignPatterns.Runtime.Creational.Builder` | `IBuilder<T>`, `Builder<T>`, `Director<T>` |
| `DesignPatterns.Runtime.Creational.FactoryMethod` | `IFactory<T>`, `Factory<T>` |
| `DesignPatterns.Runtime.Creational.Prototype` | `IPrototype<T>`, `Prototype<T>`, `ScriptablePrototype<T>` |
| `DesignPatterns.Runtime.Creational.Singleton` | `Singleton<T>`, `MonoSingleton<T>`, `PersistentMonoSingleton<T>` |
| `DesignPatterns.Runtime.Structural.Adapter` | `IAdapter<T>` |
| `DesignPatterns.Runtime.Structural.Bridge` | `IBridgeImplementation`, `Bridge<T>` |
| `DesignPatterns.Runtime.Structural.Composite` | `IComposite<T>`, `Composite<T>` |
| `DesignPatterns.Runtime.Structural.Decorator` | `IDecorator<T>`, `Decorator<T>` |
| `DesignPatterns.Runtime.Structural.Flyweight` | `IFlyweight<TKey>`, `FlyweightFactory<TKey, TFlyweight>` |
| `DesignPatterns.Runtime.Structural.Proxy` | `IProxy<T>`, `Proxy<T>` |

## Architectural

### `ServiceLocator` (static class)
| Member | Behaviour / edge cases |
|---|---|
| `static void Register<T>(T service)` | Stores `service` under `typeof(T)`; overwrites an existing registration silently. **Key is the generic argument**: `Register(new AudioService())` infers `T = AudioService`, so `Resolve<IAudioService>()` fails. Write `Register<IAudioService>(…)`. |
| `static T Resolve<T>()` | Returns the registration for exactly `typeof(T)` (no base-type/interface lookup). Throws `InvalidOperationException("Service of type X is not registered.")` if missing. No `TryResolve` (see [extensions](#extending-without-editing-the-package)). |
| `static void Clear()` | Removes everything. Call at the start of a bootstrap and in test `[SetUp]`. |

Static dictionary → survives scene loads and, with *Enter Play Mode Options → domain reload
disabled*, survives Play sessions. No unregister of a single service; no lifetime management.

## Behavioral

### Chain of Responsibility — `IHandler<T>`, `Handler<T>` (abstract)
```csharp
bool Handle(T request);            // IHandler / Handler (virtual)
void SetNext(IHandler<T> next);    // returns void → no fluent chaining
protected abstract bool CanHandle(T request);
protected abstract bool Process(T request);
```
`Handle`: if `CanHandle` → returns `Process(request)` and **stops** (even if `Process` returns
false, the next handler is not called). Otherwise forwards to the next handler, or returns
`false` at the end of the chain. `_next` is private and `SetNext` is not virtual, so for
"every handler runs" (pipeline/middleware) semantics implement `IHandler<T>` directly with your
own `_next` field instead of deriving from `Handler<T>`. Build the chain once (at setup), not per
request; a cycle (`a.SetNext(b); b.SetNext(a);`) recurses forever when nobody handles the request.

### Command — `ICommand`, `IUndoableCommand : ICommand`, `CommandInvoker` (sealed)
| Member | Behaviour |
|---|---|
| `ICommand.Execute()` | |
| `IUndoableCommand.Undo()` | |
| `CommandInvoker.Execute(ICommand)` | Calls `Execute()`; if the command is `IUndoableCommand`, pushes it onto an internal stack. |
| `CommandInvoker.Undo()` | Pops and `Undo()`s the last undoable command; no-op if empty. |

No redo, no history limit, no clear, no count. Need them → write your own invoker implementing
the same idea (see examples.md "Undo/redo invoker"). Commands should capture everything they
need to undo (e.g. previous value) at `Execute` time, not at construction.

### Iterator — `IIterator<T>`, `IIterable<T>`
```csharp
bool HasNext(); T Next(); void Reset();   // IIterator<out T>
IIterator<T> CreateIterator();            // IIterable<out T>
```
**No concrete iterator is shipped** (older README snippets use a `ListIterator<T>` that only exists
in the package's tests) — write one (template `templates/Iterator.cs.txt`). In idiomatic C#,
exposing `IEnumerable<T>`/`IReadOnlyList<T>` and `foreach` usually beats this pattern; use it
only when the user explicitly wants a pull-style cursor (e.g. turn order that persists between
frames, `Reset()` support).

### Mediator — `IMediator`, `IMediated`, `Mediated` (abstract)
```csharp
void Notify(object sender, string eventId);   // IMediator
void SetMediator(IMediator mediator);         // IMediated / Mediated
protected IMediator Mediator;                 // Mediated: null until SetMediator is called
```
Components call `Mediator.Notify(this, "Id")`. Use `const string` ids (or `nameof`) rather
than literals. `Mediated` is a plain class — a `MonoBehaviour` can't derive from it; implement
`IMediated` on the MonoBehaviour instead (store the mediator in a field).

### Memento — `IMemento`, `IOriginator<TMemento>`, `MementoHistory<TMemento>` (sealed)
| Member | Behaviour |
|---|---|
| `IMemento` | Marker interface (not required by `MementoHistory`, no constraint). |
| `IOriginator<TMemento>.CreateMemento()` / `Restore(TMemento)` | Implement on the object whose state is saved. |
| `MementoHistory.Save(TMemento)` | Push. |
| `MementoHistory.Undo()` | Pops and returns the **most recently saved** memento, or `default` (null) if empty. |

Correct flow: `history.Save(originator.CreateMemento())` **before** mutating; on undo
`var m = history.Undo(); if (m != null) originator.Restore(m);`. Mementos must be immutable
copies (copy lists/arrays), otherwise later changes leak into saved snapshots. Unbounded stack.

### Observer — `ISubject<T>`, `Subject<T>` (abstract), `IObserver<in T>`
| Member | Behaviour |
|---|---|
| `Subscribe(IObserver<T>)` | Ignores duplicates. |
| `Unsubscribe(IObserver<T>)` | No-op if not subscribed. |
| `Notify(T data)` | **public**; `foreach` over the live list → subscribing/unsubscribing from inside `OnNotified` throws `InvalidOperationException`. |
| `IObserver<T>.OnNotified(T data)` | |

`Subject<T>` has no abstract members; derive and call `Notify` when state changes. Strong
references: a destroyed MonoBehaviour observer keeps receiving calls (→ `MissingReferenceException`)
unless it unsubscribes in `OnDisable`/`OnDestroy`. Name clash with `System.IObserver<T>`: alias it.
A subject can't also be a `MonoBehaviour` (single inheritance) — compose: hold a `Subject` field
or implement `ISubject<T>` yourself.

### State — `IState<in TContext>`, `StateMachine<TContext>` (sealed)
| Member | Behaviour |
|---|---|
| `IState.Enter(ctx)` / `Exit(ctx)` / `Update(ctx)` | |
| `StateMachine.CurrentState` | `null` until the first `ChangeState`. |
| `StateMachine.ChangeState(IState<T> newState, T context)` | No-op if `newState` is the same reference as `CurrentState`; else `Exit` old (if any) → set → `Enter` new. `null` → `NullReferenceException`. |
| `StateMachine.Update(T context)` | Calls `CurrentState?.Update(context)`. Must be driven by the owner (e.g. MonoBehaviour `Update`). |

Calling `ChangeState` from inside `Enter`/`Update` works (no queue), but a call inside `Exit`
re-enters before `CurrentState` is replaced — avoid it. Reuse state instances (fields) instead of
`new`-ing every transition when states are stateless; then the same-reference check prevents
re-entering. Don't implement `IState<T>` on a MonoBehaviour: its `Update(T)` overload confuses
readers next to Unity's `Update()`.

### Strategy — `IStrategy<in TInput, out TResult>`
`TResult Execute(TInput input);` — `TResult` **cannot be `void`**. For side-effect strategies
return `bool` (success) or define a tiny own interface `IAction<T> { void Execute(T input); }`.
Select strategies via a field/`[SerializeReference]` or a dictionary, not a `switch` at call site.

### Template Method — `Template<TContext>` (abstract)
`public void Execute(TContext ctx)` (non-virtual) → `OnStart(ctx)` → `Process(ctx)` → `OnFinish(ctx)`;
all three are `protected virtual` with empty bodies. Override only the steps you need. For
more steps, make `Process` call your own `protected abstract` hooks.

### Visitor — `IVisitor<in T>`, `IVisitable<out T>`
`void Visit(T element);` / `void Accept(IVisitor<T> visitor);`. This is a single-method,
**single-dispatch** visitor: `Visit` receives the element as `T`. For per-concrete-type
behaviour either pattern-match inside `Visit` (`switch (element) { case Goblin g: … }`) or
define a classic double-dispatch interface in user code (`VisitGoblin`, `VisitOrc`).

## Creational

### Builder — `IBuilder<out T>`, `Builder<T>` (abstract), `Director<T>` (sealed)
| Member | Behaviour |
|---|---|
| `T Build()` / `void Reset()` | Abstract in `Builder<T>`. |
| `Director(IBuilder<T> builder)` | |
| `Director.Construct()` | Just returns `builder.Build()` — it does **not** call any building steps. |
| `Director.Reset()` | `builder.Reset()`. |

`Build()` does **not** reset automatically: building twice returns the same instance unless
`Build` or the caller calls `Reset()`. Common choice: `public override Character Build() { var r = _product; Reset(); return r; }`.
Fluent `WithX()` methods return the concrete builder type. If the user wants a director with
recipes, write a small class with methods like `BuildWarrior(WarriorBuilder b)` (the shipped
`Director<T>` is sealed and step-less).

### Factory Method — `IFactory<out T>`, `Factory<T>` (abstract)
`public T Create()` → `protected abstract T CreateInternal()`. No parameters: pass configuration
(prefab, parent, pool) through the factory's constructor or `[SerializeField]`s of the owner. For
Unity objects use `Object.Instantiate` inside `CreateInternal`. Parameterised creation → define
`IFactory<TArg, T>` in user code.

### Prototype — `IPrototype<out T>`, `Prototype<T>` (abstract, `where T : class`), `ScriptablePrototype<T>` (abstract, `ScriptableObject`)
| Type | `Clone()` |
|---|---|
| `Prototype<T>` | `virtual`; `MemberwiseClone() as T` → **shallow** copy (lists/arrays/references shared). `T` must be the deriving class (`class Bullet : Prototype<Bullet>`). |
| `ScriptablePrototype<T>` | `virtual`; `Object.Instantiate(this) as T` → runtime copy of a ScriptableObject asset (name gets "(Clone)"). Destroy clones you no longer need (`Object.Destroy`). Never `AssetDatabase.CreateAsset` them at runtime. |

Override `Clone` for deep copies: `var c = base.Clone(); c.Tags = new List<string>(Tags); return c;`.

### Singleton — `Singleton<T>`, `MonoSingleton<T>`, `PersistentMonoSingleton<T>`
| Type | Constraint | Behaviour |
|---|---|---|
| `Singleton<T>` | `where T : class, new()` | Lazy, lock-protected `static T Instance`. Needs a public parameterless constructor → others *can* still `new` it. Never reset; static. |
| `MonoSingleton<T>` | `where T : MonoSingleton<T>` (CRTP: `class GameManager : MonoSingleton<GameManager>`) | `Instance`: cached, else `FindFirstObjectByType<T>()`; if none → `Debug.LogError` and returns `null`. **Never creates** a GameObject. `protected virtual void Awake()`: destroys the whole **GameObject** of a duplicate, else registers itself. |
| `PersistentMonoSingleton<T>` | `where T : MonoSingleton<T>` | `Awake` → `base.Awake()` then `DontDestroyOnLoad(gameObject)`. Must be on a **root** GameObject. |

Overrides of `Awake` must call `base.Awake()` first. Access members through `Instance`
(`GameManager.Instance.StartGame()`, never `GameManager.StartGame()`). Accessing `Instance` in
`OnDestroy`/`OnApplicationQuit` can log the not-found error during shutdown — guard with a check.

## Structural

### Adapter — `IAdapter<out T>`
`T Adapt();` — produces a value in the target representation from an adaptee held by the
adapter. To adapt one **interface** to another (the classic form), just implement the target
interface on a wrapper class; `IAdapter<T>` is for "convert to T" cases (legacy score → `int`,
third-party DTO → domain model).

### Bridge — `IBridgeImplementation` (marker), `Bridge<T>` (abstract, `where T : IBridgeImplementation`)
`protected Bridge(T implementation)`; `protected readonly T Implementation`. Derive the
abstraction, receive the implementation via constructor, delegate to `Implementation`.
The implementor interface must extend `IBridgeImplementation`.

### Composite — `IComposite<T>`, `Composite<T>` (abstract)
`IEnumerable<T> Children`, `virtual Add(T)`, `virtual Remove(T)`. No parent pointer, no cycle
or duplicate checks, children exposed as the live list typed `IEnumerable<T>` (don't modify the
tree while iterating it). Usually `T` is the shared component interface (`IUIElement`) so leaves
and composites mix; override `Add` to set a parent or reject duplicates.

### Decorator — `IDecorator<out T>`, `Decorator<T>` (abstract)
`protected Decorator(T inner)`; `protected readonly T Inner`; `public T Value => Inner`.
It only *holds* the wrapped object. Behavioural decoration = derive from `Decorator<IWeapon>`
**and** implement `IWeapon`, forwarding to `Inner` and adding behaviour (see examples.md).
Stack decorators by wrapping decorators.

### Flyweight — `IFlyweight<out TKey>`, `FlyweightFactory<TKey, TFlyweight>` (abstract, `where TFlyweight : IFlyweight<TKey>`)
`TFlyweight Get(TKey key)`: returns the cached instance or calls `protected abstract Create(key)`
once and caches it. Cache never evicts and has no `Clear`; not thread-safe. Flyweights must
hold only **intrinsic, immutable** shared data; per-instance (extrinsic) data stays in the
user object (position, current HP).

### Proxy — `IProxy<out T>`, `Proxy<T>` (abstract)
`public T Value { get { EnsureSubject(); return Subject; } }`, `protected T Subject`,
`protected abstract void EnsureSubject()` — called on **every** access, so make it cheap after the
first load (`if (Subject != null) return;`). Use for lazy loading (Resources/Addressables sync
load), access control or caching. Async loading doesn't fit `Value` → expose a separate `LoadAsync`.

## Patterns without a base type

Abstract Factory, Facade, MVC/MVP/MVVM/MVCS, Clean/Onion/Hexagonal, ECS, Component-based:
the package documents them but ships no runtime type. Write plain interfaces/classes in user
code (examples.md has Abstract Factory and Facade). For MVC/MVCS point to the
**ModelViewMediatorController** package; for decoupled events to the **SignalBus** package.

## Extending without editing the package

Put these in the user's code (e.g. `Assets/Scripts/Patterns/`), never in `Packages/`.

```csharp
using System;
using DesignPatterns.Runtime.Architectural;

public static class ServiceLocatorExtensions
{
    // ServiceLocator has no TryResolve/IsRegistered.
    public static bool TryResolve<T>(out T service)
    {
        try { service = ServiceLocator.Resolve<T>(); return true; }
        catch (InvalidOperationException) { service = default; return false; }
    }
}
```

```csharp
using System.Collections.Generic;
using DesignPatterns.Runtime.Behavioral.Observer;

// Subject variant that tolerates (un)subscribe during Notify.
public abstract class SafeSubject<T> : ISubject<T>
{
    private readonly List<IObserver<T>> _observers = new();
    private readonly List<IObserver<T>> _snapshot = new();

    public void Subscribe(IObserver<T> observer) { if (!_observers.Contains(observer)) _observers.Add(observer); }
    public void Unsubscribe(IObserver<T> observer) => _observers.Remove(observer);
    public void Notify(T data)
    {
        _snapshot.Clear();
        _snapshot.AddRange(_observers);
        foreach (IObserver<T> observer in _snapshot)
            observer.OnNotified(data);
    }
}
```

```csharp
using DesignPatterns.Runtime.Architectural;
using UnityEngine;

// Reset static registries when domain reload is disabled.
internal static class PatternStaticReset
{
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
    private static void Reset() => ServiceLocator.Clear();
}
```

## Testing

EditMode test asmdef (`Assets/Tests/EditMode/…asmdef`):
```json
{
  "name": "Game.Tests.EditMode",
  "references": ["DesignPatterns.Runtime", "UnityEngine.TestRunner", "UnityEditor.TestRunner", "Game.Runtime"],
  "includePlatforms": ["Editor"],
  "overrideReferences": true,
  "precompiledReferences": ["nunit.framework.dll"],
  "autoReferenced": false,
  "defineConstraints": ["UNITY_INCLUDE_TESTS"]
}
```
(`Game.Runtime` = the user's gameplay asmdef; if their code is in `Assembly-CSharp`, tests
can't reference it — suggest adding a gameplay asmdef.)

Test the pattern's **intent**, one behaviour per test, Arrange/Act/Assert:
```csharp
[Test]
public void MoveCommand_Undo_RestoresPreviousPosition()
{
    var player = new PlayerModel { Position = Vector3.zero };
    var invoker = new CommandInvoker();

    invoker.Execute(new MoveCommand(player, Vector3.forward));
    invoker.Undo();

    Assert.AreEqual(Vector3.zero, player.Position);
}

[SetUp] public void SetUp() => ServiceLocator.Clear();   // whenever ServiceLocator is involved
```
MonoBehaviour singletons need PlayMode tests (`[UnityTest]` + `yield return null` after
`AddComponent` so `Awake` runs; destroy created GameObjects in `[TearDown]`).
