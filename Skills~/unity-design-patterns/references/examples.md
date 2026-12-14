# DesignPatterns examples

Complete, compile-ready examples on top of the package (1.0.0+). `using` lines show the exact
namespaces. Game types such as `IDamageable` are the user's own; adapt names to their project.

## Contents
- Architectural: [Service Locator](#service-locator)
- Behavioral: [Chain of Responsibility](#chain-of-responsibility) · [Command (+ undo/redo)](#command) · [Iterator](#iterator) · [Mediator](#mediator) · [Memento](#memento) · [Observer](#observer) · [State](#state) · [Strategy](#strategy) · [Template Method](#template-method) · [Visitor](#visitor)
- Creational: [Abstract Factory](#abstract-factory) · [Builder](#builder) · [Factory Method](#factory-method) · [Prototype](#prototype) · [Singleton](#singleton)
- Structural: [Adapter](#adapter) · [Bridge](#bridge) · [Composite](#composite) · [Decorator](#decorator) · [Facade](#facade) · [Flyweight](#flyweight) · [Proxy](#proxy)

---

## Service Locator

```csharp
using DesignPatterns.Runtime.Architectural;
using UnityEngine;

public interface IAudioService { void PlaySound(string id); }

public sealed class AudioService : IAudioService
{
    public void PlaySound(string id) => Debug.Log($"Play {id}");
}

[DefaultExecutionOrder(-1000)]
public sealed class Bootstrap : MonoBehaviour
{
    private void Awake()
    {
        ServiceLocator.Clear();                                    // fresh state each Play session
        ServiceLocator.Register<IAudioService>(new AudioService()); // explicit interface key
    }
}

public sealed class ClickSound : MonoBehaviour
{
    private IAudioService _audio;

    private void Start() => _audio = ServiceLocator.Resolve<IAudioService>(); // resolve once, cache
    public void OnClick() => _audio.PlaySound("click");
}
```

## Chain of Responsibility

Damage absorption: shield first, then armor, then health.

```csharp
using DesignPatterns.Runtime.Behavioral.ChainOfResponsibility;

public sealed class DamageRequest
{
    public int Amount;
    public DamageRequest(int amount) => Amount = amount;
}

public sealed class ShieldHandler : Handler<DamageRequest>
{
    private int _shield;
    public ShieldHandler(int shield) => _shield = shield;

    protected override bool CanHandle(DamageRequest request) => _shield > 0;

    protected override bool Process(DamageRequest request)
    {
        int absorbed = System.Math.Min(_shield, request.Amount);
        _shield -= absorbed;
        request.Amount -= absorbed;
        return request.Amount == 0;          // true = fully handled
    }
}
```

`Handle` stops at the first handler whose `CanHandle` is true — **even if `Process` returns
false**. If leftover damage must continue down the chain, implement `IHandler<T>` yourself:

```csharp
public sealed class ArmorHandler : IHandler<DamageRequest>
{
    private readonly int _armor;
    private IHandler<DamageRequest> _next;

    public ArmorHandler(int armor) => _armor = armor;
    public void SetNext(IHandler<DamageRequest> next) => _next = next;

    public bool Handle(DamageRequest request)
    {
        request.Amount = System.Math.Max(0, request.Amount - _armor);
        return request.Amount == 0 || (_next?.Handle(request) ?? false);
    }
}

// Setup once:
// shield.SetNext(armor); armor.SetNext(health);
// shield.Handle(new DamageRequest(30));
```

## Command

```csharp
using DesignPatterns.Runtime.Behavioral.Command;
using UnityEngine;

public sealed class MoveCommand : IUndoableCommand
{
    private readonly Transform _target;
    private readonly Vector3 _offset;

    public MoveCommand(Transform target, Vector3 offset)
    {
        _target = target;
        _offset = offset;
    }

    public void Execute() => _target.position += _offset;
    public void Undo() => _target.position -= _offset;
}

public sealed class GridMover : MonoBehaviour
{
    private readonly CommandInvoker _invoker = new();

    private void Update()
    {
        if (Input.GetKeyDown(KeyCode.W)) _invoker.Execute(new MoveCommand(transform, Vector3.forward));
        if (Input.GetKeyDown(KeyCode.Z)) _invoker.Undo();
    }
}
```

Commands that set absolute values must capture the previous value in `Execute`:
```csharp
public sealed class SetColorCommand : IUndoableCommand
{
    private readonly Renderer _renderer;
    private readonly Color _color;
    private Color _previous;

    public SetColorCommand(Renderer renderer, Color color) { _renderer = renderer; _color = color; }
    public void Execute() { _previous = _renderer.material.color; _renderer.material.color = _color; }
    public void Undo() => _renderer.material.color = _previous;
}
```

**Undo/redo invoker** (the shipped `CommandInvoker` has no redo; write this in user code):
```csharp
using System.Collections.Generic;
using DesignPatterns.Runtime.Behavioral.Command;

public sealed class UndoRedoInvoker
{
    private readonly Stack<IUndoableCommand> _undo = new();
    private readonly Stack<IUndoableCommand> _redo = new();

    public bool CanUndo => _undo.Count > 0;
    public bool CanRedo => _redo.Count > 0;

    public void Execute(IUndoableCommand command)
    {
        command.Execute();
        _undo.Push(command);
        _redo.Clear();
    }

    public void Undo()
    {
        if (!CanUndo) return;
        IUndoableCommand command = _undo.Pop();
        command.Undo();
        _redo.Push(command);
    }

    public void Redo()
    {
        if (!CanRedo) return;
        IUndoableCommand command = _redo.Pop();
        command.Execute();
        _undo.Push(command);
    }
}
```

## Iterator

No concrete iterator ships with the package; this one is the usual starting point.

```csharp
using System.Collections.Generic;
using DesignPatterns.Runtime.Behavioral.Iterator;

public sealed class ListIterator<T> : IIterator<T>
{
    private readonly IReadOnlyList<T> _items;
    private int _index;

    public ListIterator(IReadOnlyList<T> items) => _items = items;

    public bool HasNext() => _index < _items.Count;
    public T Next() => _items[_index++];
    public void Reset() => _index = 0;
}

public sealed class TurnOrder : IIterable<Unit>
{
    private readonly List<Unit> _units = new();

    public void Add(Unit unit) => _units.Add(unit);
    public IIterator<Unit> CreateIterator() => new ListIterator<Unit>(_units);
}

// Usage
IIterator<Unit> turns = turnOrder.CreateIterator();
while (turns.HasNext())
    turns.Next().TakeTurn();
```

## Mediator

```csharp
using DesignPatterns.Runtime.Behavioral.Mediator;
using UnityEngine;

public static class MenuEvents
{
    public const string PlayClicked = nameof(PlayClicked);
    public const string SettingsClicked = nameof(SettingsClicked);
}

public sealed class MainMenuMediator : MonoBehaviour, IMediator
{
    [SerializeField] private MenuButton playButton;
    [SerializeField] private MenuButton settingsButton;
    [SerializeField] private GameObject settingsPanel;

    private void Awake()
    {
        playButton.SetMediator(this);
        settingsButton.SetMediator(this);
    }

    public void Notify(object sender, string eventId)
    {
        switch (eventId)
        {
            case MenuEvents.PlayClicked: UnityEngine.SceneManagement.SceneManager.LoadScene("Game"); break;
            case MenuEvents.SettingsClicked: settingsPanel.SetActive(true); break;
        }
    }
}

// MonoBehaviours can't derive from Mediated → implement IMediated.
public sealed class MenuButton : MonoBehaviour, IMediated
{
    [SerializeField] private string eventId;
    private IMediator _mediator;

    public void SetMediator(IMediator mediator) => _mediator = mediator;
    public void OnClick() => _mediator?.Notify(this, eventId);   // hook to UI Button.onClick
}
```

Plain C# participants can derive from `Mediated` and use the protected `Mediator` field.

## Memento

```csharp
using System.Collections.Generic;
using DesignPatterns.Runtime.Behavioral.Memento;
using UnityEngine;

public sealed class PlayerSnapshot : IMemento
{
    public readonly int Health;
    public readonly Vector3 Position;
    public readonly IReadOnlyList<string> Items;

    public PlayerSnapshot(int health, Vector3 position, List<string> items)
    {
        Health = health;
        Position = position;
        Items = new List<string>(items);           // copy! never keep the live list
    }
}

public sealed class Player : MonoBehaviour, IOriginator<PlayerSnapshot>
{
    public int Health = 100;
    public List<string> Items = new();

    public PlayerSnapshot CreateMemento() => new(Health, transform.position, Items);

    public void Restore(PlayerSnapshot memento)
    {
        Health = memento.Health;
        transform.position = memento.Position;
        Items = new List<string>(memento.Items);
    }
}

public sealed class Checkpoints : MonoBehaviour
{
    [SerializeField] private Player player;
    private readonly MementoHistory<PlayerSnapshot> _history = new();

    public void Save() => _history.Save(player.CreateMemento());   // save BEFORE risky changes

    public void Rewind()
    {
        PlayerSnapshot snapshot = _history.Undo();                  // most recently saved one
        if (snapshot != null)
            player.Restore(snapshot);
    }
}
```

## Observer

```csharp
using DesignPatterns.Runtime.Behavioral.Observer;
using UnityEngine;
using UnityEngine.UI;

public sealed class Health : Subject<int>
{
    public int Value { get; private set; }

    public Health(int value) => Value = value;

    public void Damage(int amount)
    {
        Value = Mathf.Max(0, Value - amount);
        Notify(Value);
    }
}

public sealed class HealthBar : MonoBehaviour, IObserver<int>
{
    [SerializeField] private Slider slider;
    private Health _health;

    public void Bind(Health health)
    {
        _health = health;
        if (isActiveAndEnabled) _health.Subscribe(this);
        OnNotified(health.Value);
    }

    private void OnEnable() => _health?.Subscribe(this);
    private void OnDisable() => _health?.Unsubscribe(this);   // avoid calls on destroyed UI

    public void OnNotified(int data) => slider.value = data;
}
```
If the file also has `using System;`, write `using IIntObserver = DesignPatterns.Runtime.Behavioral.Observer.IObserver<int>;`
and implement `IIntObserver`. For project-wide events prefer the SignalBus package.

## State

```csharp
using DesignPatterns.Runtime.Behavioral.State;
using UnityEngine;

public sealed class EnemyIdleState : IState<Enemy>
{
    public void Enter(Enemy enemy) => enemy.Animator.Play("Idle");
    public void Update(Enemy enemy) { if (enemy.CanSeePlayer()) enemy.Chase(); }
    public void Exit(Enemy enemy) { }
}

public sealed class EnemyChaseState : IState<Enemy>
{
    public void Enter(Enemy enemy) => enemy.Animator.Play("Run");
    public void Update(Enemy enemy)
    {
        enemy.MoveTowardsPlayer(Time.deltaTime);
        if (!enemy.CanSeePlayer()) enemy.Idle();
    }
    public void Exit(Enemy enemy) { }
}

public sealed class Enemy : MonoBehaviour
{
    public Animator Animator;

    private readonly StateMachine<Enemy> _machine = new();
    private readonly EnemyIdleState _idle = new();     // reuse instances
    private readonly EnemyChaseState _chase = new();

    private void Start() => _machine.ChangeState(_idle, this);
    private void Update() => _machine.Update(this);

    public void Idle() => _machine.ChangeState(_idle, this);
    public void Chase() => _machine.ChangeState(_chase, this);

    public bool CanSeePlayer() => false;               // game logic
    public void MoveTowardsPlayer(float dt) { }
}
```

## Strategy

```csharp
using DesignPatterns.Runtime.Behavioral.Strategy;

public readonly struct DamageInput
{
    public readonly int BaseDamage;
    public readonly int Armor;
    public DamageInput(int baseDamage, int armor) { BaseDamage = baseDamage; Armor = armor; }
}

public sealed class FlatArmorStrategy : IStrategy<DamageInput, int>
{
    public int Execute(DamageInput input) => System.Math.Max(1, input.BaseDamage - input.Armor);
}

public sealed class PercentArmorStrategy : IStrategy<DamageInput, int>
{
    public int Execute(DamageInput input) => (int)(input.BaseDamage * (100f / (100f + input.Armor)));
}

public sealed class DamageCalculator
{
    private IStrategy<DamageInput, int> _strategy;

    public DamageCalculator(IStrategy<DamageInput, int> strategy) => _strategy = strategy;
    public void SetStrategy(IStrategy<DamageInput, int> strategy) => _strategy = strategy;
    public int Calculate(int damage, int armor) => _strategy.Execute(new DamageInput(damage, armor));
}
```
Side-effect strategies (`void`) are not expressible with `IStrategy<,>` — return `bool` ("did act"):
```csharp
public sealed class AggressiveStrategy : IStrategy<EnemyAI, bool>
{
    public bool Execute(EnemyAI ai) { ai.Attack(); return true; }
}
```
Designer-selectable: `[SerializeReference] private IStrategy<DamageInput, int> strategy;` needs a
custom inspector/drop-down (or use ScriptableObject strategies implementing the interface).

## Template Method

```csharp
using DesignPatterns.Runtime.Behavioral.TemplateMethod;
using UnityEngine;

public sealed class LevelContext
{
    public string LevelId;
    public float StartTime;
}

public abstract class LevelLoader : Template<LevelContext>
{
    protected override void OnStart(LevelContext ctx) => ctx.StartTime = Time.realtimeSinceStartup;

    protected override void Process(LevelContext ctx)
    {
        LoadEnvironment(ctx);
        SpawnActors(ctx);
    }

    protected override void OnFinish(LevelContext ctx) =>
        Debug.Log($"{ctx.LevelId} loaded in {Time.realtimeSinceStartup - ctx.StartTime:0.00}s");

    protected abstract void LoadEnvironment(LevelContext ctx);
    protected abstract void SpawnActors(LevelContext ctx);
}

public sealed class ArenaLoader : LevelLoader
{
    protected override void LoadEnvironment(LevelContext ctx) { /* load arena */ }
    protected override void SpawnActors(LevelContext ctx) { /* spawn waves */ }
}

// Usage
new ArenaLoader().Execute(new LevelContext { LevelId = "Arena01" });
```

## Visitor

Single-dispatch visitor with pattern matching:
```csharp
using DesignPatterns.Runtime.Behavioral.Visitor;

public interface IEnemy : IVisitable<IEnemy> { int Health { get; set; } }

public sealed class Goblin : IEnemy
{
    public int Health { get; set; } = 30;
    public void Accept(IVisitor<IEnemy> visitor) => visitor.Visit(this);
}

public sealed class Golem : IEnemy
{
    public int Health { get; set; } = 200;
    public bool IsStone = true;
    public void Accept(IVisitor<IEnemy> visitor) => visitor.Visit(this);
}

public sealed class FireDamageVisitor : IVisitor<IEnemy>
{
    private readonly int _damage;
    public FireDamageVisitor(int damage) => _damage = damage;

    public void Visit(IEnemy enemy)
    {
        switch (enemy)
        {
            case Golem { IsStone: true } golem: golem.Health -= _damage / 4; break;
            default: enemy.Health -= _damage; break;
        }
    }
}

// Usage
var fire = new FireDamageVisitor(40);
foreach (IEnemy enemy in enemies) enemy.Accept(fire);
```

## Abstract Factory

No base type in the package — plain interfaces:
```csharp
using UnityEngine;

public interface IButton { void Render(); }
public interface IPanel { void Render(); }

public interface IUIFactory
{
    IButton CreateButton();
    IPanel CreatePanel();
}

public sealed class MobileUIFactory : IUIFactory
{
    public IButton CreateButton() => new MobileButton();
    public IPanel CreatePanel() => new MobilePanel();
}

public sealed class DesktopUIFactory : IUIFactory
{
    public IButton CreateButton() => new DesktopButton();
    public IPanel CreatePanel() => new DesktopPanel();
}

// Composition root
IUIFactory factory = Application.isMobilePlatform ? new MobileUIFactory() : new DesktopUIFactory();
```

## Builder

```csharp
using DesignPatterns.Runtime.Creational.Builder;

public sealed class Character
{
    public string Name;
    public int Health;
    public int Damage;
    public float Speed;
}

public sealed class CharacterBuilder : Builder<Character>
{
    private Character _character = new();

    public CharacterBuilder Named(string name) { _character.Name = name; return this; }
    public CharacterBuilder WithHealth(int value) { _character.Health = value; return this; }
    public CharacterBuilder WithDamage(int value) { _character.Damage = value; return this; }
    public CharacterBuilder WithSpeed(float value) { _character.Speed = value; return this; }

    public override Character Build()
    {
        Character result = _character;
        Reset();                         // next Build starts fresh — Build() doesn't reset by itself
        return result;
    }

    public override void Reset() => _character = new Character();
}

// Usage
Character warrior = new CharacterBuilder().Named("Warrior").WithHealth(150).WithDamage(12).Build();

// Recipes ("director") — the shipped Director<T>.Construct() only calls Build(),
// so write recipes as plain methods:
public static class CharacterRecipes
{
    public static Character Rogue(CharacterBuilder b) => b.Named("Rogue").WithHealth(80).WithSpeed(7f).Build();
}
```

## Factory Method

```csharp
using DesignPatterns.Runtime.Creational.FactoryMethod;
using UnityEngine;

public sealed class EnemyFactory : Factory<Enemy>
{
    private readonly Enemy _prefab;
    private readonly Transform _parent;

    public EnemyFactory(Enemy prefab, Transform parent)
    {
        _prefab = prefab;
        _parent = parent;
    }

    protected override Enemy CreateInternal() => Object.Instantiate(_prefab, _parent);
}

public sealed class Spawner : MonoBehaviour
{
    [SerializeField] private Enemy enemyPrefab;
    private IFactory<Enemy> _factory;

    private void Awake() => _factory = new EnemyFactory(enemyPrefab, transform);
    public Enemy Spawn() => _factory.Create();
}
```

## Prototype

```csharp
using System.Collections.Generic;
using DesignPatterns.Runtime.Creational.Prototype;
using UnityEngine;

public sealed class BulletConfig : Prototype<BulletConfig>
{
    public int Damage;
    public float Speed;
    public List<string> Effects = new();

    public override BulletConfig Clone()
    {
        BulletConfig copy = base.Clone();              // shallow
        copy.Effects = new List<string>(Effects);      // deep-copy reference fields
        return copy;
    }
}

[CreateAssetMenu(menuName = "Game/Weapon Stats")]
public sealed class WeaponStats : ScriptablePrototype<WeaponStats>
{
    public int Damage = 10;
}

public sealed class Weapon : MonoBehaviour
{
    [SerializeField] private WeaponStats statsAsset;
    private WeaponStats _runtimeStats;

    private void Awake() => _runtimeStats = statsAsset.Clone();      // never mutate the asset
    public void Upgrade() => _runtimeStats.Damage += 5;
    private void OnDestroy() => Destroy(_runtimeStats);
}
```

## Singleton

```csharp
using DesignPatterns.Runtime.Creational.Singleton;
using UnityEngine;

public sealed class GameSettings : Singleton<GameSettings>
{
    public int Volume = 10;                    // plain C#: lazily created on first access
}

public sealed class GameManager : MonoSingleton<GameManager>
{
    protected override void Awake()
    {
        base.Awake();                          // always first
        if (Instance != this) return;          // duplicate being destroyed
        // init…
    }

    public void StartGame() { }
}

public sealed class AudioManager : PersistentMonoSingleton<AudioManager>   // must be a root GameObject
{
    public void PlayMusic() { }
}

// Usage — always through Instance
GameSettings.Instance.Volume = 5;
GameManager.Instance.StartGame();
AudioManager.Instance.PlayMusic();
```
`MonoSingleton` components must already exist in the scene (or be instantiated by a bootstrap);
`Instance` logs an error and returns `null` otherwise.

## Adapter

```csharp
using DesignPatterns.Runtime.Structural.Adapter;

public sealed class LegacyScoreSystem
{
    public string GetScoreText() => "00100";
}

public sealed class ScoreAdapter : IAdapter<int>
{
    private readonly LegacyScoreSystem _legacy;
    public ScoreAdapter(LegacyScoreSystem legacy) => _legacy = legacy;
    public int Adapt() => int.Parse(_legacy.GetScoreText());
}
```
Interface-to-interface adaptation (third-party SDK behind your interface):
```csharp
public interface IAnalytics { void Track(string eventName); }

public sealed class VendorAnalyticsAdapter : IAnalytics
{
    private readonly VendorSdk _sdk;
    public VendorAnalyticsAdapter(VendorSdk sdk) => _sdk = sdk;
    public void Track(string eventName) => _sdk.LogEvent(eventName, null);
}
```

## Bridge

```csharp
using DesignPatterns.Runtime.Structural.Bridge;
using UnityEngine;

public interface IInputSource : IBridgeImplementation
{
    Vector2 ReadMove();
}

public sealed class KeyboardInput : IInputSource
{
    public Vector2 ReadMove() => new(Input.GetAxisRaw("Horizontal"), Input.GetAxisRaw("Vertical"));
}

public sealed class TouchJoystickInput : IInputSource
{
    private readonly Joystick _joystick;                  // user's UI component
    public TouchJoystickInput(Joystick joystick) => _joystick = joystick;
    public Vector2 ReadMove() => _joystick.Direction;
}

public abstract class MovementController : Bridge<IInputSource>
{
    protected MovementController(IInputSource input) : base(input) { }
    public abstract void Tick(Transform body, float dt);
}

public sealed class TopDownMovement : MovementController
{
    private readonly float _speed;
    public TopDownMovement(IInputSource input, float speed) : base(input) => _speed = speed;

    public override void Tick(Transform body, float dt)
    {
        Vector2 move = Implementation.ReadMove();
        body.position += new Vector3(move.x, 0f, move.y) * (_speed * dt);
    }
}
```

## Composite

```csharp
using DesignPatterns.Runtime.Structural.Composite;

public interface IInventoryItem
{
    string Name { get; }
    float Weight { get; }
}

public sealed class Item : IInventoryItem
{
    public string Name { get; }
    public float Weight { get; }
    public Item(string name, float weight) { Name = name; Weight = weight; }
}

public sealed class Bag : Composite<IInventoryItem>, IInventoryItem
{
    private readonly float _ownWeight;
    public string Name { get; }

    public Bag(string name, float ownWeight) { Name = name; _ownWeight = ownWeight; }

    public float Weight
    {
        get
        {
            float total = _ownWeight;
            foreach (IInventoryItem child in Children) total += child.Weight;
            return total;
        }
    }

    public override void Add(IInventoryItem child)
    {
        if (ReferenceEquals(child, this)) return;      // no self-nesting
        base.Add(child);
    }
}

// Usage
var backpack = new Bag("Backpack", 1f);
var pouch = new Bag("Pouch", 0.2f);
pouch.Add(new Item("Coin", 0.01f));
backpack.Add(pouch);
backpack.Add(new Item("Sword", 3f));
float weight = backpack.Weight;                        // 4.21
```

## Decorator

```csharp
using DesignPatterns.Runtime.Structural.Decorator;

public interface IWeapon
{
    int Damage { get; }
    string Describe();
}

public sealed class Sword : IWeapon
{
    public int Damage => 10;
    public string Describe() => "Sword";
}

public sealed class FireEnchantment : Decorator<IWeapon>, IWeapon
{
    public FireEnchantment(IWeapon inner) : base(inner) { }
    public int Damage => Inner.Damage + 5;
    public string Describe() => $"{Inner.Describe()} +Fire";
}

public sealed class SharpenedEdge : Decorator<IWeapon>, IWeapon
{
    public SharpenedEdge(IWeapon inner) : base(inner) { }
    public int Damage => (int)(Inner.Damage * 1.2f);
    public string Describe() => $"{Inner.Describe()} (Sharpened)";
}

// Usage — decorators stack
IWeapon weapon = new SharpenedEdge(new FireEnchantment(new Sword()));
int damage = weapon.Damage;            // (10 + 5) * 1.2 = 18
```

## Facade

```csharp
public sealed class GameFacade
{
    private readonly SaveSystem _save;
    private readonly AudioSystem _audio;
    private readonly InputSystem _input;

    public GameFacade(SaveSystem save, AudioSystem audio, InputSystem input)
    {
        _save = save;
        _audio = audio;
        _input = input;
    }

    public void StartGame()                 // orchestrates only — no game logic here
    {
        _save.LoadSave();
        _audio.Load();
        _audio.Play();
        _input.Enable();
    }
}
```

## Flyweight

```csharp
using DesignPatterns.Runtime.Structural.Flyweight;
using UnityEngine;

public enum TileType { Grass, Water, Stone }

public sealed class TileData : IFlyweight<TileType>      // intrinsic, shared, immutable
{
    public TileType Key { get; }
    public Sprite Sprite { get; }
    public float MoveCost { get; }

    public TileData(TileType key, Sprite sprite, float moveCost)
    {
        Key = key;
        Sprite = sprite;
        MoveCost = moveCost;
    }
}

public sealed class TileDataFactory : FlyweightFactory<TileType, TileData>
{
    private readonly TileSprites _sprites;                // user's ScriptableObject
    public TileDataFactory(TileSprites sprites) => _sprites = sprites;

    protected override TileData Create(TileType key) => key switch
    {
        TileType.Water => new TileData(key, _sprites.Water, 3f),
        TileType.Stone => new TileData(key, _sprites.Stone, 2f),
        _ => new TileData(key, _sprites.Grass, 1f),
    };
}

public struct Tile                                         // extrinsic, per tile
{
    public Vector2Int Position;
    public TileData Data;                                  // shared reference
}

// factory.Get(TileType.Grass) returns the same TileData instance every time.
```

## Proxy

```csharp
using DesignPatterns.Runtime.Structural.Proxy;
using UnityEngine;

public sealed class LazyTexture : Proxy<Texture2D>
{
    private readonly string _resourcePath;

    public LazyTexture(string resourcePath) => _resourcePath = resourcePath;

    protected override void EnsureSubject()
    {
        if (Subject != null) return;                       // called on every Value access
        Subject = Resources.Load<Texture2D>(_resourcePath);
        if (Subject == null)
            Debug.LogError($"Texture not found at Resources/{_resourcePath}");
    }
}

// Usage — loads on first access only
var portrait = new LazyTexture("Portraits/Hero");
rawImage.texture = portrait.Value;
```
