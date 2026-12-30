---
layout: post
icon: fas fa-code
order: 11
toc: true
---

## Introduction

You can build against Iron's Spells 'n Spellbooks to add your own spells, schools, summons, casting mobs, and items that hold spells. This page has the setup for the 4.0 API on NeoForge 1.21.1. The pages under it cover making a spell, adding a school, and changing spell config.

Already have an addon on the 3.0 API? See [Porting to 4.0](/porting-4.0/). For addons on Minecraft 1.20.1, see the [1.20.1 developers page](/1_20/developers/).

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
    versionRange = "[1.21.1-4.0.0,1.21.1-5)"
    ordering = "AFTER"
    side = "BOTH"

[[dependencies.examplemod]]
    modId = "skillcasting"
    type = "required"
    versionRange = "[1.21.1-1.0.0,1.21.1-2)"
    ordering = "AFTER"
    side = "BOTH"
```

## Where to Go Next

Start here:

- [Spells](/developers/spells/): one complete spell, from its class to casting it in game
- [Schools](/developers/schools/): adding your own school
- [Config](/developers/config/): spell defaults, changing another spell's defaults, and adding settings

The porting guide has 4.0 samples for the rest. If you never used the 3.0 API, ignore the parts marked 3.x.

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
