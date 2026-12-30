---
title: Project setup
order: 1
---

# Project setup

## Run the port script

1. Commit your code, so you can review what the script changes.
2. Copy [port-to-4.gradle](/porting-4.0/port-to-4.gradle) into your project folder, next to `gradlew`.
3. Run it:

   ```
   ./gradlew --init-script port-to-4.gradle portToSkillcasting
   ```

4. Look over the results, then delete `port-to-4.gradle`.

The script adds a Gradle task, `portToSkillcasting`, that finds and replaces text in the `.java`, `.json`, `.toml`, and `.mcfunction` files under `src`. It doesn't touch your Gradle files or download anything, and it prints the name of every file it edits or moves. These are all the changes it makes:

- In Java, the full name of each class that moved becomes its 4.0 name, from the list at the top of the script. If the class was renamed too, like `SpellData` to `SkillData`, so are its uses in that file. Wildcard imports of the 3.x packages become imports of the 4.0 packages.
- In Java, `MagicData.getPlayerMagicData(` becomes `MagicData.get(`, and `AnimationHolder.none()` becomes `AnimationHolder.stop()`.
- The [four attributes that moved](/porting-4.0/2-attributes-and-schools/#attributes) get their new constants in Java, and their new ids in all four file types.
- Spell tags move from `tags/irons_spellbooks/spells/` to `tags/skillcasting/skills/`, and the `cant_ricochet` entity tag moves to the `skillcasting` namespace.

Any `io.redspace.ironsspellbooks.api` import that's left is a class that was replaced by something different. Look it up in [Renames](/porting-4.0/renames/).

## Gradle

Replace your Spells 'n Spellbooks dependency with these. There is no `:api` jar in 4.0.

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

Other addons built for the 3.0 API crash next to 4.0. If you have one as a runtime dependency, make it `compileOnly` until it is ported.

## neoforge.mods.toml

```toml
[[dependencies.yourmodid]]
    modId = "irons_spellbooks"
    type = "required"
    versionRange = "[1.21.1-4.0.0,1.21.1-5)"
    ordering = "AFTER"
    side = "BOTH"

[[dependencies.yourmodid]]
    modId = "skillcasting"
    type = "required"
    versionRange = "[1.21.1-1.0.0,1.21.1-2)"
    ordering = "AFTER"
    side = "BOTH"
```

Check the version you have published too. If it has no upper limit on `irons_spellbooks`, players can install it with 4.0 and crash. A last 3.x release with the range `[1.21.1-3.16.0,1.21.1-4.0.0-SNAPSHOT)` prevents that.

## Porting a large addon in pieces

The game won't start until everything compiles. To test your first spell early, exclude the rest and comment out where they are registered:

```groovy
sourceSets.main.java {
    exclude '**/spells/ice/**'
}
```

Next: [Attributes and schools](/porting-4.0/2-attributes-and-schools/)
