# BetterEnemyAI

Enemies stop running circles around you after every attack, and give up a long chase sooner. They stay dangerous; they just stop being tiresome.

[![Join us on Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/DmzA5TBFzJ)

## At a glance

- **Requires:** BepInEx. When playing together, install it on the server and on every player's game.
- **Existing worlds:** yes. The mod adds nothing to your world, so you can install or remove it at any time.
- **Settings:** everything can be changed, most of it also for a single kind of creature.
- **Works with:** mods that add creatures or change how they fight. See Compatibility below.
- **Bugs and help:** on [our Discord](https://discord.gg/DmzA5TBFzJ), or in [GitHub issues](https://github.com/aetuss/BetterEnemyAI/issues).

## What it changes

- **No circling after an attack.** While their next attack recharges, ground enemies stand and face you. One that ends up behind you walks back to your front first.
- **Chargers charge.** Boars and others that need a run-up back off, turn to you and charge again.
- **Calmer flyers.** Deathsquitos, bats and drakes back off a little and drift in front of you or at your sides until they dive again.
- **Shorter chases.** An enemy that can't find you, can't reach you or has run too far gives up and walks back to where the chase began.
- **Sleep while taming.** An animal you're taming no longer keeps you from sleeping. Wild creatures still do.

| An enemy gives up when | With this mod | Vanilla |
|---|---|---|
| it can't see or hear you | after 10 seconds | after 30 seconds |
| neither of you lands a hit | after 20 seconds | after 60 seconds |
| it's far from where the chase began | at 60 m | most never do |
| it finds no way to you | after 6 seconds | no such rule |

In the middle of a fight, distance and a missing path don't count. An enemy that gave up leaves you alone for 8 seconds, but hit it and it fights back at once.

**What stays as it was:** bosses, tamed and friendly creatures, the chases of raid creatures, and the circling of serpents. Near your buildings, enemies that attack buildings still do, so your base can still be raided.

## Multiplayer

An area's creatures are run by one of the players in it, so everyone should have the mod, and a dedicated server too. The server's settings are used for everyone, and your own come back when you leave. If someone joins without the mod or with another version, the log says so.

It's made for multiplayer and dedicated servers too, but so far it has only been tested in single player. If something seems off, please report it.

## Configuration

Change settings in the config file or in game with Configuration Manager (F1). The server's or the host's values count for everyone; only `DebugLog` is each player's own.

<details>
<summary>All settings</summary>

| Setting | Default | What it does |
|---|---|---|
| `Enabled` | on | turns the mod on or off |
| `ExcludedCreatures` | empty | creatures the mod leaves alone, for example `Wolf,Deathsquito` |
| `AffectBosses` | off | bosses are affected too |
| `AffectRaidMonsters` | off | the chase rules also count for creatures hunting you, as in a raid; they go on hunting instead of walking home |
| `TamingDoesntBlockSleep` | on | an animal you're taming doesn't keep you from sleeping |
| `NoCircleAfterAttack` | on | ground enemies don't circle after an attack |
| `GroundFrontArc` | 90 | how far to your side, in degrees, a ground enemy may wait; 180: wherever it is |
| `GroundWaitDistance` | 1.5 | how much room, in metres, a ground enemy leaves you while it waits for its next attack, 0.5 to 3 |
| `FlyingAfterAttack` | `HitAndRetreat` | what flyers do between attacks: `HitAndRetreat`, `Hover` or `Vanilla` |
| `RetreatDistance` | 6 | how far flyers back off, in metres |
| `FlyingWander` | 1 | how much flyers move while they wait, 0 to 2 |
| `FlyingFrontArc` | 90 | how far to your side flyers may go, in degrees; 180: also behind you |
| `NoPeriodicCircling` | on | enemies don't break off a fight to circle you now and then |
| `GiveUpWhenNotSensedSeconds` | 10 | gives up after this long without seeing or hearing you; 0: as in vanilla |
| `GiveUpWhenNoCombatSeconds` | 20 | gives up after this long without a hit; 0: as in vanilla |
| `MaxChaseDistance` | 60 | gives up this far from where the chase began, in metres; 0: off |
| `GiveUpWhenUnreachableSeconds` | 6 | gives up after this long without a way to you; 0: off |
| `IgnoreAfterGiveUpSeconds` | 8 | how long it looks for no one after giving up |
| `ReturnAfterGiveUp` | on | walks back to where the chase began |
| `CreatureOverrides` | empty | settings for single kinds of creatures, see below |
| `DebugLog` | off | writes what enemies decide to the BepInEx log; each player's own |

</details>

<details>
<summary>Settings for one kind of creature</summary>

In `CreatureOverrides`, write the creature's name, a colon, and `Setting=Value` pairs separated by commas. Separate creatures with semicolons, and use a dot for decimals:

```
Troll: GiveUpWhenNoCombatSeconds=30, MaxChaseDistance=80; Greydwarf: GiveUpWhenNoCombatSeconds=15
```

The settings from `NoCircleAfterAttack` to `ReturnAfterGiveUp` work here, and three shortcuts: `Chase=Vanilla`, `Circling=Vanilla` and `Enabled=false`. Mistakes are skipped and named in the log.

To find a creature's name, stand near it, open the console (F5) and type `bea_creatures`. It lists the creatures within 40 m and whether the mod affects them; `bea_creatures 100` looks 100 m around.

</details>

## FAQ

**One creature got too easy.** Give it its own values, or leave it as in vanilla: `Deathsquito: Enabled=false` in `CreatureOverrides`.

**An enemy still circles me.** Serpents and swimming creatures keep doing so, and so do bosses. `bea_creatures` tells you whether the mod affects the one in front of you.

**Can I use only half of it?** Yes. `Chase=Vanilla` or `Circling=Vanilla` does it for one creature. For all of them, set the four give-up settings to 0, or turn the circling settings off.

## Compatibility

- **Creatures from other mods** are affected like the game's own.
- **Mods that steer creatures themselves,** like [Monstrum](https://thunderstore.io/c/valheim/p/Therzie/Monstrum/) and [Path of Valheiman](https://thunderstore.io/c/valheim/p/treextr/PathOfValheiman/): when one takes over a creature, this mod steps back.
- **Creatures another mod makes hunt you or keeps alerted,** as [Spawn That](https://thunderstore.io/c/valheim/p/ASharpPen/Spawn_That/) can: this mod doesn't cut their chases short.

If a mod doesn't get along with this one, please report it.

## Feedback and bug reports

Found a bug or have an idea? Post it on [our Discord](https://discord.gg/DmzA5TBFzJ), or open an issue on [GitHub](https://github.com/aetuss/BetterEnemyAI/issues). For a bug, turn on `DebugLog`, play until it happens, and attach `BepInEx/LogOutput.log` before you start the game again.

## Made with AI

This mod was made with the help of AI: Claude, an AI model by Anthropic, was used to write its code and texts and to make its icon.

## License

MIT. See [LICENSE](https://github.com/aetuss/BetterEnemyAI/blob/main/LICENSE) on GitHub.
