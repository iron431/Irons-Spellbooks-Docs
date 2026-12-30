---
title: Spells
order: 1
---

# Spells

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
    // Default settings. Server owners can change them in the config
    private final DefaultConfig defaultConfig = new DefaultConfig()
            // The rarity at level 1. Higher levels are rarer
            .setMinRarity(SpellRarity.COMMON)
            .setSchoolResource(SchoolRegistry.LIGHTNING_RESOURCE)
            .setMaxLevel(5)
            .setCooldownSeconds(5)
            .build();

    public ZapSpell() {
        // Costs 20 mana at level 1, plus 5 for each level after that
        this.baseManaCost = 20;
        this.manaCostPerLevel = 5;
        // Has 6 spell power at level 1, plus 1 for each level after that
        this.baseSpellPower = 6;
        this.spellPowerPerLevel = 1;
    }

    // INSTANT has no cast time
    @Override
    public CastType getCastType() {
        return CastType.INSTANT;
    }

    @Override
    public DefaultConfig getDefaultConfig() {
        return defaultConfig;
    }

    // Sets the spell's values and stores them on the CastContext. This runs
    // before each cast, and whenever a tooltip shows the spell
    @Override
    public void buildContextComponents(CastContext castContext) {
        // Adds the mana cost, spell power, sounds, and animations
        super.buildContextComponents(castContext);
        // getSpellPower is the spell power from the constructor, multiplied
        // by the caster's spell power attributes and the server config
        castContext.set(SkillcastingComponentTypes.DAMAGE, getSpellPower(castContext));
        // In blocks
        castContext.set(SkillcastingComponentTypes.CAST_RANGE, 20f);
    }

    // Adds lines to the tooltip
    @Override
    public List<MutableComponent> getUniqueInfo(CastContext castContext) {
        // Read the values back from the context, because other mods and items
        // may have changed them. 0f is the fallback if one isn't set
        float damage = castContext.getOrDefault(SkillcastingComponentTypes.DAMAGE, 0f);
        float range = castContext.getOrDefault(SkillcastingComponentTypes.CAST_RANGE, 0f);
        return List.of(
                Component.translatable("ui.irons_spellbooks.damage", Utils.stringTruncation(damage, 1)),
                Component.translatable("ui.irons_spellbooks.distance", Utils.stringTruncation(range, 1)));
    }

    // Does the actual work. This only runs on the server
    @Override
    public void onCast(ServerLevel level, CastContext castContext) {
        // Finds the first thing in a straight line from where the spell is
        // cast, in the direction it's aimed. The line is CAST_RANGE long
        HitResult hitResult = RaycastBuilder.fromCast(castContext, PositionAnchor.CASTING_POSITION)
                // Without this, the spell goes through walls
                .checkForBlocks(true)
                .build();

        // The result can also be a block, or nothing at all
        if (hitResult instanceof EntityHitResult entityHit) {
            float damage = castContext.getOrDefault(SkillcastingComponentTypes.DAMAGE, 0f);
            // applyDamage uses the target's spell resistance, and doesn't
            // hurt the caster's allies. The false means the caster didn't
            // hit the target with their own body
            DamageSources.applyDamage(entityHit.getEntity(), damage, getDamageSource(castContext, false));
        }

        // Shows sparks where the line ended, to every nearby player
        Vec3 hit = hitResult.getLocation();
        level.sendParticles(ParticleTypes.ELECTRIC_SPARK, hit.x, hit.y, hit.z, 25, 0.1, 0.1, 0.1, 0.3);
    }
}
```

Nearly every method here gets a `CastContext`. It knows who is casting, from where, in what direction, and at what level. It also holds components, which are the spell's values for that cast, like the damage and range above.

Don't forget the `super` call in `buildContextComponents`. [Without it](/porting-4.0/3-spells/#always-call-super) your spell still compiles, but it costs no mana and has no sound or animation.

Aim from the `CastContext`, never from the player. `RaycastBuilder.fromCast` does that for you, and for anything else there is `castContext.position()` and `castContext.direction()`. [Spells can be cast without a player](/porting-4.0/3-spells/#leave-entityowner-alone), from a dispenser for example.

`CastType.LONG` gives the spell a cast time. Set `castTime` in the constructor, in ticks, and `onCast` runs when the cast finishes. `CastType.CONTINUOUS` runs it over and over during the cast, every 10 ticks by default.

## Registration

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

## Name and Icon

The name and description go in `assets/examplemod/lang/en_us.json`:

```json
{
  "spell.examplemod.zap": "Zap",
  "spell.examplemod.zap.guide": "Zaps whatever you are looking at."
}
```

The icon is a 16x16 texture at `assets/examplemod/textures/gui/spell_icons/zap.png`.

## Trying It Out

Give yourself a scroll of the spell:

```text
/irons_spellbooks create scroll examplemod:zap 1
```

Scrolls cost no mana, and you lose the scroll when you cast it. To test mana and cooldown, put the spell in a spellbook at an Inscription Table. If you only want to see the spell go off, use `/cast entity @s examplemod:zap 1`.

Next: [Schools](/developers/schools/)
