---
title: Imbued items, scrolls, and spellbooks
order: 7
---

# Imbued items, scrolls, and spellbooks

`initializeSpellContainer` used to fill in an item's preset spells. In 4.0 they are a component in the item's `Properties`, set when you register it. `IPresetSpellContainer`, `MagicSwordItem`, `UniqueSpellBook`, and `ImbuableChestplateArmorItem` are gone.

When you register an item, pass the spell's holder, like `SpellRegistry.COUNTERSPELL_SPELL`. Calling `.get()` on it crashes the game at startup, because items register before spells.

Items that players already have keep their spells. You don't need to convert anything.

## Weapons with a spell

This is Spellbreaker in both versions:

```java
// 3.x
new MagicSwordItem(ExtendedWeaponTier.SPELLBREAKER,
        properties.attributes(ExtendedSwordItem.createAttributes(ExtendedWeaponTier.SPELLBREAKER)),
        SpellDataRegistryHolder.of(new SpellDataRegistryHolder(SpellRegistry.COUNTERSPELL_SPELL, 1)))
```

```java
// 4.0
new ExtendedSwordItem(ExtendedWeaponTier.SPELLBREAKER, ExtendedSwordItem.imbued(
        properties.attributes(ExtendedSwordItem.createAttributes(ExtendedWeaponTier.SPELLBREAKER)),
        new SkillData(SpellRegistry.COUNTERSPELL_SPELL, 1)))
```

`ExtendedSwordItem.imbued` works on the properties of any item you cast from your hand. To create a locked `SkillData`, which players can't replace, use `new SkillData(spell, level, true)`.

## Armor and curios

An imbuable chestplate wraps its properties:

```java
new PyromancerArmorItem(ArmorItem.Type.CHESTPLATE, ExtendedArmorItem.imbuable(
        properties.stacksTo(1).durability(ArmorItem.Type.CHESTPLATE.getDurability(37))))
```

For anything else that's worn, set the component yourself. `true` means it has to be equipped to give its spells:

```java
properties.component(ComponentRegistry.IMBUED_SPELL_CONTAINER, ImbuedContainer.create(true, new SkillData(SpellRegistry.EVASION_SPELL, 1)))
```

## Spellbooks

A plain `SpellBook` stays the same. A `UniqueSpellBook` is a `SpellBook` with a component. This is the Evoker Spell Book, with three spells and 7 more slots:

```java
public class EvokerSpellBook extends SpellBook {
    public EvokerSpellBook(Properties properties) {
        super(properties.component(ComponentRegistry.SPELLBOOK_CONTAINER, SpellbookSkillContainer.create(
                7,
                new SkillData(SpellRegistry.FANG_STRIKE_SPELL, 6, true),
                new SkillData(SpellRegistry.FANG_WARD_SPELL, 4, true),
                new SkillData(SpellRegistry.SUMMON_VEX_SPELL, 4, true)
        )));
    }

    @Override
    public boolean isUnique() {
        return true;
    }
}
```

## Reading and changing the spells on a stack

`ISpellContainer` is now `ISkillContainer`, and its subclasses are typed. Each kind of item has its own component, and its own class with static helpers to read and change it:

| Item | Static helpers | What `get` returns |
| --- | --- | --- |
| Imbued item | `ImbuedContainer` | `ImbuedContainer` |
| Spellbook | `SpellbookContainer` | `SpellbookSkillContainer` |
| Scroll | `ScrollContainer` | `SkillContainer` |

All three have `has(stack)`, `get(stack)`, and `set(stack, container)`. For a scroll, `ScrollContainer.getScrollData(stack)` goes straight to its spell and level.

This adds a spell to an imbued item:

```java
if (ImbuedContainer.has(stack)) {
    var container = ImbuedContainer.get(stack).mutableCopy();
    container.addSkill(new SkillData(SpellRegistry.FIREBOLT_SPELL, 3));
    ImbuedContainer.set(stack, container.toImmutable());
}
```

| 3.x | 4.0 |
| --- | --- |
| `ISpellContainer.createScrollContainer(spell, level, stack)` | `ScrollContainer.set(stack, SpellRegistry.FIREBOLT_SPELL.get(), level)` |
| `ISpellContainer.createImbuedContainer(spell, level, stack)` | `ImbuedContainer.applyImbue(stack, SpellRegistry.FIREBOLT_SPELL.get(), level)` |
| `getActiveSpells()` | `getActiveSkills()` |
| `getSpellAtIndex(i)` | `getSkillAtIndex(i)`, null if the slot is empty |
| `getMaxSpellCount()` | `getMaxSkillCount()` |
| `SpellData`, `SpellSlot` | `SkillData`, `SkillSlot` |
| `SpellData.EMPTY` | `null` |
| `spellSlot.spellData()` | `skillSlot.skillData()` |
| `spellData.getSpell()` | `skillData.getSkill()`. It returns an `AbstractSkill`, so check `instanceof AbstractSpell` before asking for a school or rarity |
| `spellData.getDisplayName()` | `skillData.getSkill().getDisplayName(player)` |

`has` and `get` also convert items from a 3.x world. `stack.get(ComponentRegistry.IMBUED_SPELL_CONTAINER)` doesn't, so it can return null for an item that has a spell.

Next: [Casting mobs](/porting-4.0/8-casting-mobs/)
