## [1.1.1] - 2026-12-15

### Added
- N/A

### Changed
- N/A

### Fixed
- Assembly definitions and other package assets now have their own GUIDs. In 1.1.0 they reused the GUIDs of another package (Utilities, AbilitySystem and SkillSystem), so installing them in the same project made Unity resolve the GUID references to the wrong assembly (e.g. `error CS0234: The type or namespace name 'Runtime' does not exist in the namespace ...` in the Editor assembly) and log GUID conflicts

### Removed
- N/A

## [1.1.0] - 2026-12-14

### Added
- **Claude Agent Skill** (`Skills~/unity-design-patterns`): teaches AI assistants how to choose a pattern (or advise against one), implement it on top of the package's base types, respect each type's semantics and Unity pitfalls, and test it
  - `SKILL.md`: rules, workflow, pattern decision table and common mistakes
  - `references/api.md`: all namespaces, types, members and edge cases
  - `references/examples.md`: complete, game-oriented examples for every pattern
  - `references/selection.md`: when to use / avoid each pattern, confusable pairs, anti-patterns and DI notes
  - `templates/`: starting points for concrete classes
- README section on using the package with AI assistants (the skill is not part of the `.unitypackage`; copy it from the repository)
- README: install instructions for a specific version tag and for the `.unitypackage`
- `ROADMAP.md` with planned features

### Changed
- N/A

### Fixed
- README: Iterator example now defines the `ListIterator<T>` it uses (not shipped in the runtime)
- README: Memento example now reflects that `Undo()` returns the most recently saved snapshot
- README: Strategy example no longer uses `void` as a generic argument (invalid C#)
- README: Builder example resets after `Build()`; Singleton usage goes through `Instance`
- README: Decorator example now decorates behaviour; Proxy example returns the loaded texture
- `.unitypackage`: test assembly definitions now reference the Runtime assembly shipped in the package (in 1.0.0 they pointed to a missing GUID, so the tests did not compile)

### Removed
- N/A

## [1.0.0] - 2026-02-08

### Added
- Architectural Patterns: Service Locator pattern added.
- Behavioral Patterns: Chain of Responsibility, Command, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method and Visitor patterns added.
- Creational Patterns: Builder, Factory Method, Prototype and Singleton patterns added.
- Structural Patterns: Adapter, Bridge, Composite, Decorator, Flyweight, Facade and Proxy patterns added.
- Documentation: Comprehensive documentation covering intent, structure and usage considerations for all included patterns added.

### Changed
- N/A

### Fixed
- N/A

### Removed
- N/A