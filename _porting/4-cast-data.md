---
title: Cast data
order: 4
---

# Cast data

Component types replace `ICastData` and `ICastDataSerializable`. If a spell has to remember something between casts, or between ticks of one cast, register a component type for it and keep it on the `CastContext`. The component has a codec for saving and a stream codec for syncing, so you can delete `getEmptyCastData`, `writeToBuffer`, and the NBT code.

## Check for an existing component first

| 3.x cast data | 4.0 |
| --- | --- |
| `TargetEntityCastData`, `MultiTargetEntityCastData` | `TARGETED_ENTITIES`, filled in by [`preCastTargetHelper`](/porting-4.0/5-spell-archetypes/#targeted-spells) |
| `TargetAreaCastData`, `TargetedTargetAreaCastData` | `TARGET_POSITION` |
| `TeleportSpell.TeleportData` | `TARGET_POSITION` |
| `SummonedEntitiesCastData` | Nothing. [`SummonManager.summon`](/porting-4.0/6-summons/) keeps track |
| `EntityCastData` on a cone | Nothing. [Cones](/porting-4.0/5-spell-archetypes/#cone-spells) have no entity anymore |
| `EntityCastData` on anything else | `ATTACHED_ENTITIES`, with the helper `SkillcastingUtils.attachToContext(entity, castContext)` |
| `CastingMobAimingData` | Nothing. `castContext.direction()` follows the mob's aim |
| `ImpulseCastData` | Nothing. Set the motion in `onCast`, then `entity.hurtMarked = true` |

## Your own data: Wall of Fire

Wall of Fire remembers the points you've placed until the last recast. In 3.x that was a `FireWallData implements ICastDataSerializable`, created by `getEmptyCastData` and passed around in a `RecastInstance`. Now the data simply lives in the `CastContext`.

First, make a plain class or record with a codec. The codec replaces `serializeNBT` and `deserializeNBT`.

```java
public final class FireWallCastComponent {
    public static final Codec<FireWallCastComponent> CODEC = RecordCodecBuilder.create(builder -> builder.group(
            Codec.list(VEC3_CODEC).fieldOf("anchors").forGetter(c -> c.anchorPoints),
            Codec.FLOAT.fieldOf("max_distance").forGetter(c -> c.maxTotalDistance),
            Codec.FLOAT.fieldOf("accumulated").forGetter(c -> c.accumulatedDistance)
    ).apply(builder, FireWallCastComponent::fromCodec));

    public final List<Vec3> anchorPoints = new ArrayList<>();
    public float maxTotalDistance;
    public float accumulatedDistance;
```

Next, register a component type for it. If you have your own school, use the same `COMPONENT_TYPES` register as [its power component](/porting-4.0/2-attributes-and-schools/#schools).

```java
public static final DeferredHolder<ComponentType<?>, ComponentType<FireWallCastComponent>> FIRE_WALL_DATA =
        COMPONENT_TYPES.register("fire_wall_data", () -> ComponentType.<FireWallCastComponent>builder()
                .persisted(FireWallCastComponent.CODEC)
                .synced(FireWallCastComponent.FIRE_WALL_CAST_DATA)
                .build());
```

- `.persisted(codec)` saves it with an unfinished recast. Without it, the data is gone if the player relogs before recasting.
- `.synced(streamCodec)` sends it to clients. Leave it out if only the server uses the data.

Then set it on the first cast, and read it on the later ones. Components carry over from one recast to the next.

```java
@Override
public void onCast(ServerLevel level, CastContext castContext) {
    FireWallCastComponent data = castContext.getOrNull(SpellcastingComponentTypes.FIRE_WALL_DATA);
    if (data == null) {
        data = new FireWallCastComponent(castContext.getOrDefault(SkillcastingComponentTypes.CAST_RANGE, 0f));
        castContext.set(SpellcastingComponentTypes.FIRE_WALL_DATA, data);
    }
    addAnchor(data, level, castContext);
}

@Override
public void onRecastFinished(CastContext castContext, RecastResult result) {
    if (!result.isInterruption()) {
        spawnWall(castContext.level(), castContext);
    }
}
```

`onRecastFinished` gets the same context, so the data is there too. See [Recast spells](/porting-4.0/5-spell-archetypes/#recast-spells) for the rest.

If clients read the data, `set` a new object when it changes. Changing a field on the object that's already there doesn't sync.

Next: [Spell archetypes](/porting-4.0/5-spell-archetypes/)
