---
layout: post
title: Porting an addon from the 3.0 API to 4.0
icon: fas fa-right-left
order: 12
toc: true
---

## Read this first

Skillcasting is the casting library that used to be part of Spells 'n Spellbooks. In 4.0 it is its own mod, and you build against both.

Skillcasting starts and stops casts, and takes care of cooldowns, recasts, targeting, summons, the spell bar, and cast animations. Most of its names start with `Skill` or `Cast`. Spells 'n Spellbooks has mana, spell power, schools, learning, scrolls, and spellbooks, plus the data of its own spells, like portals, fire walls, and dig depth. Most of its names start with `Spell` or `Magic`.

`CastContext` is the biggest change. Every cast gets its own, and it holds everything about that cast: the spell and its level, who or what is casting it, where it comes from and which way it points, and values like damage, range, and duration. The 3.0 API passed a spell level, an entity, and a `MagicData` to every method, and 4.0 passes the `CastContext`. Most of what a spell does carries over.

Many classes and methods were also moved or renamed, and four attributes have new ids. Recasts, summons, casting mobs, and items that hold spells each work differently too.

## Start with the port script

Commit your code, copy [port-to-4.gradle](/porting-4.0/port-to-4.gradle) next to your `gradlew`, and run:

```
./gradlew --init-script port-to-4.gradle portToSkillcasting
```

The script fixes every `io.redspace.ironsspellbooks.api` import that has a new home. It also fixes attribute ids in JSON and Java strings, which the compiler can't catch. In spell addons it clears about half of the compile errors.

## Then port in this order

Skip the pages you don't need.

1. [Project setup](/porting-4.0/1-project-setup/): Gradle and `neoforge.mods.toml`
2. [Attributes and schools](/porting-4.0/2-attributes-and-schools/)
3. [Spells](/porting-4.0/3-spells/): `CastContext`, with Firebolt before and after
4. [Cast data](/porting-4.0/4-cast-data/): what replaces `ICastData`
5. [Spell archetypes](/porting-4.0/5-spell-archetypes/): projectile, targeted, cone, area, recast, self buff, healing, and teleport spells
6. [Summons](/porting-4.0/6-summons/)
7. [Imbued items, scrolls, and spellbooks](/porting-4.0/7-items/)
8. [Casting mobs](/porting-4.0/8-casting-mobs/)
9. [Events](/porting-4.0/9-events/)
10. [Mana, cooldowns, and client data](/porting-4.0/10-magic-data/)
11. [Casting spells from code](/porting-4.0/11-casting-from-code/)

Keep these two open while you work:

- [Renames](/porting-4.0/renames/): search it for the name in your compile error
- [Behavior changes](/porting-4.0/behavior-changes/): code that still compiles but acts differently. Check it before you release.
