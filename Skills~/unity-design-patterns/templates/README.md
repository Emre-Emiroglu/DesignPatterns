# Templates

Starting points for the concrete classes users write on top of the package. Replace the
placeholders, rename the file to `{Name}.cs`, and move it to the user's scripts folder and namespace.

| Placeholder | Meaning |
|---|---|
| `__NAMESPACE__` | The user's namespace (match neighbouring files) |
| `__NAME__` | The new class name (PascalCase) |
| `__TYPE__` | The generic type argument (request, context, product, key…) |
| `__RESULT__` | Strategy result type (never `void`) |

| File | Pattern | Base type |
|---|---|---|
| `Handler.cs.txt` | Chain of Responsibility | `Handler<T>` |
| `UndoableCommand.cs.txt` | Command | `IUndoableCommand` |
| `Iterator.cs.txt` | Iterator | `IIterator<T>` |
| `Mediator.cs.txt` | Mediator | `IMediator` + `IMediated` |
| `Originator.cs.txt` | Memento | `IMemento` + `IOriginator<T>` |
| `Observer.cs.txt` | Observer | `Subject<T>` + `IObserver<T>` |
| `State.cs.txt` | State | `IState<T>` + `StateMachine<T>` owner |
| `Strategy.cs.txt` | Strategy | `IStrategy<TIn, TOut>` |
| `Template.cs.txt` | Template Method | `Template<T>` |
| `Visitor.cs.txt` | Visitor | `IVisitor<T>` + `IVisitable<T>` |
| `Builder.cs.txt` | Builder | `Builder<T>` |
| `Factory.cs.txt` | Factory Method | `Factory<T>` |
| `Prototype.cs.txt` | Prototype | `Prototype<T>` / `ScriptablePrototype<T>` |
| `MonoSingleton.cs.txt` | Singleton | `MonoSingleton<T>` / `PersistentMonoSingleton<T>` |
| `Composite.cs.txt` | Composite | `Composite<T>` |
| `Decorator.cs.txt` | Decorator | `Decorator<T>` |
| `Flyweight.cs.txt` | Flyweight | `IFlyweight<TKey>` + `FlyweightFactory<,>` |
| `Proxy.cs.txt` | Proxy | `Proxy<T>` |
