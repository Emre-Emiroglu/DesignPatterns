# DesignPatterns Roadmap

Planned work after **1.1.0**. Minor versions (1.x) stay backward compatible; breaking changes wait for 2.0.
Order inside a group is the suggested priority.

## 1.2.0 — Fill the gaps in the runtime API
- Ship a concrete `ListIterator<T>` (today it only exists in the tests and the skill).
- `ServiceLocator.TryResolve<T>(out T)`, `IsRegistered<T>()` and `Unregister<T>()`.
- `ServiceLocator` and other static state reset on entering Play Mode (safe with domain reload disabled).
- `Subject<T>.Notify` iterating a snapshot so observers can (un)subscribe while being notified.
- `CommandInvoker`: `Redo`, `CanUndo` / `CanRedo`, optional history limit and `Clear`.
- `MementoHistory<T>`: `Count`, `TryUndo(out T)`, optional capacity and `Clear`.
- `StateMachine<T>`: guard against `null` states; optional `StateChanged` event.
- `FlyweightFactory`: `Clear` / `Remove(key)`.

## 1.3.0 — Unity integration
- Optional `MonoSingleton` auto-creation and an `OnApplicationQuit` guard for `Instance`.
- ScriptableObject-based Strategy / State variants selectable in the Inspector.
- Abstract Factory and Facade base types (currently documentation only).

## Ongoing
- Keep the AI agent skill (`Skills~/unity-design-patterns`) in sync with every API change.
- Add evaluation prompts for the skill (choose a pattern, add undo/redo, refactor a switch into a state machine,
  argue against an unnecessary singleton) and check them on each release.
- Continuous integration running Edit/Play Mode tests (e.g. GameCI).
