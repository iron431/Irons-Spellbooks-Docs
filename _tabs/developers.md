---
layout: post
icon: fas fa-code
order: 11
toc: true
---

## Introduction

You can build against Iron's Spells 'n Spellbooks to add your own spells, schools, summons, casting mobs, and items that hold spells. Below is the setup for the 4.0 API on NeoForge 1.21.1, then one complete spell.

Already have an addon on the 3.0 API? See [Porting to 4.0](/porting-4.0/), or [Developers Legacy](/developers-legacy/) if you're staying on 3.0.

If you have questions, feedback, or suggestions, join the Discord:

<a href="https://discord.gg/TRzEdrndM2"><img src="https://img.shields.io/discord/1104430139275743293.svg?label=&amp;logo=discord&amp;logoColor=ffffff&amp;color=7389D8&amp;labelColor=6A7EC2&amp;style=for-the-badge" alt="Discord" width="129" height="28" /></a>

You need two mods to build against. Skillcasting is the casting library. It starts and stops casts, and takes care of cooldowns, recasts, targeting, summons, the spell bar, and cast animations. Spells 'n Spellbooks builds on it with mana, spell power, schools, learning, scrolls, and spellbooks. Its `AbstractSpell` is the class you extend to make a spell.

## Dependency Setup

Add these to your `build.gradle`. The last four are libraries that Spells 'n Spellbooks needs to run.

```groovy
repositories {
    maven { url = 'https://code.redspace.io/releases' }
    maven { url = 'https://maven.theillusivec4.top' }
    maven { url = 'https://maven.kosmx.dev/' }
    maven { url = 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}

dependencies {
    implementation 'io.redspace:irons_spellbooks:1.21.1-4.0.0'
    implementation 'io.redspace:skillcasting:1.21.1-1.0.0'
    implementation 'io.redspace:irons_lib:1.21.1-2.5.0'
    implementation 'software.bernie.geckolib:geckolib-neoforge-1.21.1:4.7.5.1'
    implementation 'top.theillusivec4.curios:curios-neoforge:9.5.1+1.21.1'
    implementation 'dev.kosmx.player-anim:player-animation-lib-forge:2.0.4+1.21.1'
}
```

There is no API jar in 4.0. You get the whole mod and can use anything Spellbooks' own spells use. The exception is anything in Skillcasting marked `@ApiStatus.Internal`, which isn't meant for addons.

Then add both mods to your `neoforge.mods.toml`, with your own mod id in place of `examplemod`:

```toml
[[dependencies.examplemod]]
    modId = "irons_spellbooks"
    type = "required"
    versionRange = "[1.21.1-4.0.0,)"
    ordering = "AFTER"
    side = "BOTH"

[[dependencies.examplemod]]
    modId = "skillcasting"
    type = "required"
    versionRange = "[1.21.1-1.0.0,)"
    ordering = "AFTER"
    side = "BOTH"
```

## Your First Spell

Zap is an instant spell that damages whatever you're looking at, up to 20 blocks away.

```java
import io.redspace.ironsspellbooks.config.spell_config.DefaultConfig;
import io.redspace.ironsspellbooks.damage.DamageSources;
import io.redspace.ironsspellbooks.registries.SchoolRegistry;
import io.redspace.ironsspellbooks.spells.AbstractSpell;
import io.redspace.ironsspellbooks.spells.SpellRarity;
import io.redspace.ironsspellbooks.util.Utils;
import io.redspace.skillcasting.cast.CastContext;
import io.redspace.skillcasting.cast.CastType;
import io.redspace.skillcasting.cast.PositionAnchor;
import io.redspace.skillcasting.registry.SkillcastingComponentTypes;
import io.redspace.skillcasting.util.RaycastBuilder;
import net.minecraft.core.particles.ParticleTypes;
import net.minecraft.network.chat.Component;
import net.minecraft.network.chat.MutableComponent;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.phys.EntityHitResult;
import net.minecraft.world.phys.HitResult;
import net.minecraft.world.phys.Vec3;

import java.util.List;

public class ZapSpell extends AbstractSpell {
    private final DefaultConfig defaultConfig = new DefaultConfig()
            .setMinRarity(SpellRarity.COMMON)
            .setSchoolResource(SchoolRegistry.LIGHTNING_RESOURCE)
            .setMaxLevel(5)
            .setCooldownSeconds(5)
            .build();

    public ZapSpell() {
        this.baseManaCost = 20;
        this.manaCostPerLevel = 5;
        this.baseSpellPower = 6;
        this.spellPowerPerLevel = 1;
    }

    @Override
    public CastType getCastType() {
        return CastType.INSTANT;
    }

    @Override
    public DefaultConfig getDefaultConfig() {
        return defaultConfig;
    }

    @Override
    public void buildContextComponents(CastContext castContext) {
        super.buildContextComponents(castContext);
        castContext.set(SkillcastingComponentTypes.DAMAGE, getSpellPower(castContext));
        castContext.set(SkillcastingComponentTypes.CAST_RANGE, 20f);
    }

    @Override
    public List<MutableComponent> getUniqueInfo(CastContext castContext) {
        float damage = castContext.getOrDefault(SkillcastingComponentTypes.DAMAGE, 0f);
        float range = castContext.getOrDefault(SkillcastingComponentTypes.CAST_RANGE, 0f);
        return List.of(
                Component.translatable("ui.irons_spellbooks.damage", Utils.stringTruncation(damage, 1)),
                Component.translatable("ui.irons_spellbooks.distance", Utils.stringTruncation(range, 1)));
    }

    @Override
    public void onCast(ServerLevel level, CastContext castContext) {
        HitResult hitResult = RaycastBuilder.fromCast(castContext, PositionAnchor.CASTING_POSITION)
                .checkForBlocks(true)
                .build();

        if (hitResult instanceof EntityHitResult entityHit) {
            float damage = castContext.getOrDefault(SkillcastingComponentTypes.DAMAGE, 0f);
            DamageSources.applyDamage(entityHit.getEntity(), damage, getDamageSource(castContext, false));
        }

        Vec3 hit = hitResult.getLocation();
        level.sendParticles(ParticleTypes.ELECTRIC_SPARK, hit.x, hit.y, hit.z, 25, 0.1, 0.1, 0.1, 0.3);
    }
}
```

Nearly every method here gets a `CastContext`. It knows who is casting, from where, in what direction, and at what level. It also holds components, which are the spell's values for that cast, like the damage and range above.

The config and constructor at the top set the cooldown, mana cost, and spell power. `getSpellPower` starts from `baseSpellPower`, adds `spellPowerPerLevel` for each level after the first, then applies the caster's spell power attributes and the server config.

Set the spell's values in `buildContextComponents` and read them back everywhere else, including `getUniqueInfo`, which adds the damage and range lines to the tooltip. Other mods and items can change the values in between, and this way the tooltip shows the damage you really deal. Don't forget the `super` call. [Without it](/porting-4.0/3-spells/#always-call-super) your spell still compiles, but it costs no mana and has no sound or animation.

`onCast` only runs on the server. Aim from the `CastContext`, never from the player. `RaycastBuilder.fromCast` does that for you, and for anything else there is `castContext.position()` and `castContext.direction()`. [Spells can be cast without a player](/porting-4.0/3-spells/#leave-entityowner-alone), from a dispenser for example.

`CastType.LONG` gives the spell a cast time. Set `castTime` in the constructor, in ticks, and `onCast` runs when the cast finishes. `CastType.CONTINUOUS` runs it over and over during the cast, every 10 ticks by default.

### Registration

Register spells with a `DeferredRegister`, the same as blocks or items (see the [NeoForge docs](https://docs.neoforged.net/docs/1.21.1/concepts/registries/#deferredregister)). They go in Skillcasting's skill registry.

```java
import io.redspace.skillcasting.registry.SkillcastingRegistries;
import io.redspace.skillcasting.skill.AbstractSkill;
import net.neoforged.neoforge.registries.DeferredHolder;
import net.neoforged.neoforge.registries.DeferredRegister;

public class ExampleSpellRegistry {
    public static final DeferredRegister<AbstractSkill> SPELLS =
            DeferredRegister.create(SkillcastingRegistries.SKILL_REGISTRY_KEY, ExampleMod.MODID);

    public static final DeferredHolder<AbstractSkill, ZapSpell> ZAP_SPELL =
            SPELLS.register("zap", ZapSpell::new);
}
```

Keep the field a `DeferredHolder`. Most methods want the holder, not the spell. Then register `SPELLS` on the mod event bus:

```java
import net.neoforged.bus.api.IEventBus;
import net.neoforged.fml.common.Mod;

@Mod(ExampleMod.MODID)
public class ExampleMod {
    public static final String MODID = "examplemod";

    public ExampleMod(IEventBus modEventBus) {
        ExampleSpellRegistry.SPELLS.register(modEventBus);
    }
}
```

### Name and Icon

The name and description go in `assets/examplemod/lang/en_us.json`:

```json
{
  "spell.examplemod.zap": "Zap",
  "spell.examplemod.zap.guide": "Zaps whatever you are looking at."
}
```

The icon is a 16x16 texture at `assets/examplemod/textures/gui/spell_icons/zap.png`.

### Trying It Out

Give yourself a scroll of the spell:

```text
/irons_spellbooks create scroll examplemod:zap 1
```

Scrolls cost no mana, and you lose the scroll when you cast it. To test mana and cooldown, put the spell in a spellbook at an Inscription Table. If you only want to see the spell go off, use `/cast entity @s examplemod:zap 1`.

## Schools

Zap uses `SchoolRegistry.LIGHTNING_RESOURCE`, and the other built-in schools are in `SchoolRegistry` too. The school decides which attributes strengthen and resist the spell, its default cast sound, and its color.

You can also add your own school. Make a `DeferredRegister` with `SchoolRegistry.SCHOOL_REGISTRY_KEY` and register a `SchoolType` built with `SchoolType.builder()`. You will need:

- an item tag for the school's focus
- a display name, with a color
- a spell power attribute and a magic resistance attribute. Add both to entities in `EntityAttributeModificationEvent`, or they do nothing
- a component type that stores the caster's school power on the `CastContext`
- a cast sound
- a damage type

[Attributes and schools](/porting-4.0/2-attributes-and-schools/#schools) has the code for the builder and the component type. To put a spell in your school, pass the school's id to `setSchoolResource`.

## Configuration

`getDefaultConfig()` sets your spell's defaults. Server owners can change its school, minimum rarity, max level, and cooldown, and whether it is enabled or can be crafted. In your own code, use the getters, like `getMaxLevel()` and `getSchoolType()`, to get what the server is really using.

`ModifyDefaultConfigValuesEvent` changes the defaults of a spell that isn't yours. Server owners can still override what you set. This one raises Firebolt's max level to 12:

```java
import io.redspace.ironsspellbooks.config.spell_config.SpellConfigParameter;
import io.redspace.ironsspellbooks.events.config.ModifyDefaultConfigValuesEvent;
import io.redspace.ironsspellbooks.registries.SpellRegistry;
import net.neoforged.bus.api.SubscribeEvent;
import net.neoforged.fml.common.EventBusSubscriber;

@EventBusSubscriber(modid = ExampleMod.MODID)
public class SpellConfigEvents {
    @SubscribeEvent
    public static void modifyDefaults(ModifyDefaultConfigValuesEvent event) {
        if (event.getSpell() == SpellRegistry.FIREBOLT_SPELL.get()) {
            event.setDefaultValue(SpellConfigParameter.MAX_LEVEL, 12);
        }
    }
}
```

`SpellConfigParameter<T>` adds a setting of your own to every spell. Create one, register it in `RegisterConfigParametersEvent`, and read it with `SpellConfigManager.getSpellConfigValue(spell, parameter)`.

## Where to Go Next

The porting guide has 4.0 samples for all of these. If you never used the 3.0 API, ignore the parts marked 3.x.

- [Spells](/porting-4.0/3-spells/#common-components): the components to use for damage, range, duration, and the like
- [Spell archetypes](/porting-4.0/5-spell-archetypes/): samples for [projectile](/porting-4.0/5-spell-archetypes/#projectile-spells), [target](/porting-4.0/5-spell-archetypes/#targeted-spells), [cone](/porting-4.0/5-spell-archetypes/#cone-spells), [area](/porting-4.0/5-spell-archetypes/#area-spells), [recast](/porting-4.0/5-spell-archetypes/#recast-spells), and [teleport](/porting-4.0/5-spell-archetypes/#teleport-spells) spells
- [Cast data](/porting-4.0/4-cast-data/): storing your own data on a cast
- [Summons](/porting-4.0/6-summons/)
- [Imbued items, scrolls, and spellbooks](/porting-4.0/7-items/)
- [Casting mobs](/porting-4.0/8-casting-mobs/)
- [Events](/porting-4.0/9-events/): reacting to casts, and changing a spell's level, damage, or mana cost
- [Mana, cooldowns, and client data](/porting-4.0/10-magic-data/)
- [Casting spells from code](/porting-4.0/11-casting-from-code/)

The best examples are [Spellbooks' own spells](https://github.com/iron431/Irons-Spells-n-Spellbooks/tree/1.21/src/main/java/io/redspace/ironsspellbooks/spells). If you want a projectile, start with `FireboltSpell`.
