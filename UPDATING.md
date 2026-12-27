# Adding events

Everything goes through `event/CorruptionEvents`.

## A random event

Write a method in `event/BuiltinEvents.java` (or a new class) and register it:

```java
// name, earliest stage, weight (how common), method
CorruptionEvents.register(new CorruptionEvent("lava_geyser", 2, 5, BuiltinEvents::geyser));
```

The method gets an `EventContext` (server, level, egg position, stage, random) and returns
true if it did something. Place blocks with `Corruption.build(...)`, so purification and
restore can remove them.

## The egg cracking (scripted)

```java
CorruptionEvents.register(new CorruptionEvent("egg_crack", 0, 0, EggCrack::run)); // 0 = never random
CorruptionEvents.onStage(3, EggCrack::run);                                      // runs once at stage 3
```

Test it with `/netheregg event egg_crack`. `context.egg()` is where to crack.
Cracking the egg needs to change the egg's own blocks, which `build` refuses to do for
blocks it does not own, so that event will need its own block-changing code.
Screenshots of the egg are what is needed to design it.

## Rules that keep old worlds working

- Don't rename item ids.
- If the save layout in `Corruption.save()` changes, raise `DATA_VERSION` and read the old one.
- New blocks to convert go in the tag files under `data/netheregg/tags/block/`.
