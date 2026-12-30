---
title: Config
order: 3
---

# Config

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
