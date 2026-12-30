---
title: Attributes and schools
order: 2
---

# Attributes and schools

## Attributes

Skillcasting has these four attributes now. Spells 'n Spellbooks' `AttributeRegistry` still has the ones for mana, spell power, and spell resistance.

| 3.x | 4.0 | Id |
| --- | --- | --- |
| `AttributeRegistry.COOLDOWN_REDUCTION` | `SkillcastingAttributes.COOLDOWN_REDUCTION` | `skillcasting:cooldown_reduction` |
| `AttributeRegistry.CAST_TIME_REDUCTION` | `SkillcastingAttributes.CAST_TIME_REDUCTION` | `skillcasting:cast_time_reduction` |
| `AttributeRegistry.CASTING_MOVESPEED` | `SkillcastingAttributes.CASTING_MOVESPEED` | `skillcasting:casting_movespeed` |
| `AttributeRegistry.SUMMON_DAMAGE` | `SkillcastingAttributes.SUMMON_DAMAGE` | `skillcasting:summon_damage` |

`SkillcastingAttributes.SUMMON_HEALTH` is new.

> Handwritten JSON breaks without a compile error.
{: .prompt-warning }

Any file that uses one of these ids by name has to change: Apotheosis gems, Iron's Gems 'n Jewelry materials, Tetra materials, upgrade orbs, recipes, loot tables. The port script fixes the ones in `src`. It can't reach datapacks you ship separately or config files your players already have.

`MagicPercentAttribute` and `MagicRangedAttribute` are deleted. Use NeoForge's `PercentageAttribute` and vanilla's `RangedAttribute` in their place. (The port script swaps them for you.)

## Schools

`SchoolType` has a builder now. This is the fire school in both versions:

```java
// 3.x
public static final Supplier<SchoolType> FIRE = registerSchool(new SchoolType(
        FIRE_RESOURCE,
        ModTags.FIRE_FOCUS,
        Component.translatable("school.irons_spellbooks.fire").withStyle(ChatFormatting.GOLD),
        AttributeRegistry.FIRE_SPELL_POWER,
        AttributeRegistry.FIRE_MAGIC_RESIST,
        SoundRegistry.FIRE_CAST,
        ISSDamageTypes.FIRE_MAGIC
));
```

```java
// 4.0
public static final DeferredHolder<SchoolType, SchoolType> FIRE = SCHOOLS.register("fire", () -> SchoolType.builder()
        .focus(ModTags.FIRE_FOCUS)
        .displayName(Component.translatable("school.irons_spellbooks.fire").withStyle(ChatFormatting.GOLD))
        .power(AttributeRegistry.FIRE_SPELL_POWER, SpellcastingComponentTypes.FIRE_POWER_MULTIPLIER)
        .resistanceAttribute(AttributeRegistry.FIRE_MAGIC_RESIST)
        .castSound(SoundRegistry.FIRE_CAST)
        .damageType(ISSDamageTypes.FIRE_MAGIC)
        .build());
```

The second argument of `power` is new. A cast stores the caster's school power on its `CastContext`, and each school needs its own component to store it in. Register one for your school:

```java
public static final DeferredRegister<ComponentType<?>> COMPONENT_TYPES =
        DeferredRegister.create(SkillcastingRegistries.COMPONENT_TYPE_REGISTRY_KEY, YourMod.MODID);

public static final DeferredHolder<ComponentType<?>, ComponentType<Float>> FIRE_POWER_MULTIPLIER =
        COMPONENT_TYPES.register("fire_power", () -> ComponentType.<Float>builder()
                .persisted(Codec.FLOAT)
                .synced(ByteBufCodecs.FLOAT)
                .build());
```

`ComponentType` here is `io.redspace.skillcasting.component.ComponentType`, not vanilla's `DataComponentType`. Register `COMPONENT_TYPES` on your mod event bus like any other deferred register.

`.requiresLearning()` and `.noLooting()` replace the two booleans at the end of the 3.x constructor.

`SchoolType` can't be extended anymore. If you overrode `getPowerFor`, override `getSpellPowerMultiplier(castContext)` in your spells instead.

Next: [Spells](/porting-4.0/3-spells/)
