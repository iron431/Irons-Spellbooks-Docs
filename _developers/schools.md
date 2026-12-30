---
title: Schools
order: 2
---

# Schools

[Zap](/developers/spells/#your-first-spell) uses `SchoolRegistry.LIGHTNING_RESOURCE`, and the other built-in schools are in `SchoolRegistry` too. The school decides which attributes strengthen and resist the spell, its default cast sound, and its color.

You can also add your own school. Make a `DeferredRegister` with `SchoolRegistry.SCHOOL_REGISTRY_KEY` and register a `SchoolType` built with `SchoolType.builder()`. You will need:

- an item tag for the school's focus
- a display name, with a color
- a spell power attribute and a magic resistance attribute. Add both to entities in `EntityAttributeModificationEvent`, or they do nothing
- a component type that stores the caster's school power on the `CastContext`
- a cast sound
- a damage type

[Attributes and schools](/porting-4.0/2-attributes-and-schools/#schools) has the code for the builder and the component type. To put a spell in your school, pass the school's id to `setSchoolResource`.

Next: [Config](/developers/config/)
