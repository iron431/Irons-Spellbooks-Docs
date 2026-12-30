---
layout: post
title: Porting an addon from 3.x to 4.0
icon: fas fa-right-left
order: 12
toc: true
---

Casting has moved out of Spells 'n Spellbooks into its own library mod, Skillcasting. Your addon uses both:

- **Skillcasting owns the casting flow**: starting and stopping casts, cooldowns, recasts, targeting, summons, the spell bar, and cast animations. Most of its names start with `Skill` or `Cast`.
- **Spells 'n Spellbooks owns the magic**: mana, spell power, schools, learning, scrolls and spellbooks, and the data of its own spells, like portals, fire walls, and dig depth. Most of its names start with `Spell` or `Magic`.

What your spells do mostly carries over. What changes is how a spell gets its information: instead of a spell level, an entity, and a `MagicData`, every method gets one `CastContext`, and your damage, range, and duration are stored on it.

## Start with the port script

Commit your 3.x code, copy [port-to-4.gradle](/porting-4.0/port-to-4.gradle) next to your `gradlew`, and run:

```
./gradlew --init-script port-to-4.gradle portTo4
```

It fixes every `io.redspace.ironsspellbooks.api` import that has a new home, and attribute ids in your JSON and Java strings that the compiler can't catch. In spell addons it clears about half of the compile errors.

## Then port in this order

Skip what your addon doesn't have.

1. [Project setup](/porting-4.0/1-project-setup/): Gradle and `neoforge.mods.toml`
2. [Attributes and schools](/porting-4.0/2-attributes-and-schools/)
3. [Spells](/porting-4.0/3-spells/): `CastContext`, with Firebolt before and after
4. [Cast data](/porting-4.0/4-cast-data/): what replaces `ICastData`
5. [Spell archetypes](/porting-4.0/5-spell-archetypes/): projectile, target, cone, area, recast, buff, heal, teleport
6. [Summons](/porting-4.0/6-summons/)
7. [Imbued items, scrolls, and spellbooks](/porting-4.0/7-items/)
8. [Casting mobs](/porting-4.0/8-casting-mobs/)
9. [Events](/porting-4.0/9-events/)
10. [Mana, cooldowns, and client data](/porting-4.0/10-magic-data/)
11. [Casting spells from code](/porting-4.0/11-casting-from-code/)

Keep these two open while you work:

- [Renames](/porting-4.0/renames/): search it for the name in your compile error
- [Behavior changes](/porting-4.0/behavior-changes/): code that still compiles but acts differently. Check it before you release.
