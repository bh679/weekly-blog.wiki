[[Home]] · Dungeon Train: Death Gets a Story, and the Train Learns Some Manners

# Dungeon Train: Death Gets a Story, and the Train Learns Some Manners

[Modrinth](https://modrinth.com/mod/dungeon-train) · [CurseForge](https://www.curseforge.com/minecraft/mc-mods/dungeon-train) · [CurseForge Modpack](https://www.curseforge.com/minecraft/modpacks/dungeon-train) · [GitHub](https://github.com/bh679/dungeon-train-mc)

[![Watch the new Dungeon Train trailer](https://img.youtube.com/vi/_-YP7r6wNO8/maxresdefault.jpg)](https://www.youtube.com/watch?v=_-YP7r6wNO8)

A heavy week on the rails — **40 releases (v0.289 → v0.329)** and around 90 player-facing changes. The throughline: dying, earning, and arriving all became things worth watching.

## Death Is Now a Six-Page Retrospective
The death screen stopped being a wall and became a story. Each death now pages through your run — the fall that ended it, your deeds, your cargo, your lives, the ledger, and the platform ahead — with cinematic dip-to-black transitions between pages.

- The fall page tells you, in second person, exactly [what killed you](https://github.com/bh679/dungeon-train-mc/pull/444)
- An animated portrait of the PlayerMob you befriended — or killed — rides the Deeds page
- The cargo page shows your loot as inline icons **and the Dungeon Train advancements you earned this life** — each in its real vanilla frame, with a "see all" button into the advancements screen
- A **ride-photo gallery**: snapshots taken during your run become the backdrop, and you can save your favourites to disk

## Snapshots That Actually Look Good
Those death backgrounds are real photos of your run, and a lot of the week went into making them not look terrible — line-of-sight checks before the shutter clicks, per-category cooldowns, FPS/TPS gating so a laggy moment doesn't freeze you, de-duplication so the same shot never shows twice, and disk-offloading so the gallery doesn't eat memory.

![The narrative death screen with a ride snapshot as backdrop](TODO: drop screenshots/death-screen.png)

## Advancements, Everywhere
This was the week of achievements. New chains and badges landed across the board, the data now follows you onto the death screen, and there's a real progression UI to support them.

- Per-advancement hints replaced the generic `???` tooltip
- All advancements — including vanilla — now [persist across worlds](https://github.com/bh679/dungeon-train-mc/pull/413)
- Your earned-this-life advancements are tracked server-side and surfaced client-side on the death screen (no more guessing what the run achieved)
- New badges: biome-diversity *Far Afield → Terra Omnia*, time-on-train & distance milestones, own-Echo encounter/befriend/kill, "Everything Burrito", "Know The Rules", "The Great Beyond", "Over the Top", and "The Far Start"
- **Free Play**: creative and cheat runs now earn advancements live — but the run doesn't persist or touch your global stats

## A Cinematic Arrival
New runs open on a cinematic spawn-on-train intro, replayable any time with `/dungeontrain cinematic`. For filming, there's a new **TrainCinematographer** spectator mode that auto-opens doors as you glide through the carriages.

![The cinematic intro sweeping along the train](TODO: drop a cinematic screenshot)

## The Train Eases You In
First runs are gentler now: a three-stage onboarding ramps you from no-mobs → slimes → normal, and the first level delays difficulty with easier mobs and starter loot. Spawning got fixed too — players now land *on* the front deck instead of falling through it, and stay put through the spawn-storm.

## PlayerMobs Get Personal
The bundled **Interactive PlayerMobs** mod had its own big week (0.41 → 0.44):

- Reincarnated "Echo of <name>" mobs now wear the **real skin** of the player they came from — captured at the moment of death, friend-echoes included
- Those past lives are **cross-world and global**: your own echoes follow you between worlds, and you can run into echoes of **other real players** drawn from across the community
- A PlayerMob that comes to love you **abandons its route and travels to your carriage**, following you down the train — leaping carriage gaps and opening doors — and stays aboard if you step off
- **30 new real-player skins** (Dream SMP, MCC players, Minecraft YouTubers) bring the pool to 68, and recognizable skins now appear ~40% of the time

## More to Find: Carriages, Books & Loot
- New shop carriages — toolsmith and leatherworker — with rebalanced loot
- Features content: houses, trees, cherry blossoms, a broken-roof part, arch tapers between pillars
- **23 new lore-book entries** — a brand-new "All the Creator Asks", more "Quiet Rules of the Train", echo lore, and a new adventurer's field-notes passenger
- Lecterns stopped repeating the same story and now drop their book when broken
- Escalating loot: uncraftable arrows and effectless potions gain a growing effect deeper into the run

## Carries Between Worlds
Death isn't a hard reset anymore. With keepInventory on, your inventory and XP carry to the next world, and a per-game-mode **Ender Chest persists across runs** (now its own `enderchestpersistence` sibling mod, with Free Play locked to its own slot).

## Discord & The Modpack
The Discord integration grew a relay-backed central feed with two-way developer chat, in-game `@dev` pings, a death-screen feedback survey, and combat stats on death reports. The modpack got a default-on overhaul too.

- **Sable bumped to 2.0.2** (the moving-train physics dependency)
- On by default: AppleSkin, FerriteCore, ModernFix, Advancement Plaques, AmbientSounds + 5 client QoL mods
- Opt-in: Mouse Tweaks, Jade, Distant Horizons, Tectonic

---
**Try the latest:** [Modrinth](https://modrinth.com/mod/dungeon-train) · [CurseForge](https://www.curseforge.com/minecraft/mc-mods/dungeon-train) — or grab the all-in-one [CurseForge modpack](https://www.curseforge.com/minecraft/modpacks/dungeon-train).
Share this with **Minecraft modpack players and roguelike fans** who want a run worth remembering.
