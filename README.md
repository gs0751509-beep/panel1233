<p align="center">
  <img src="https://img.shields.io/badge/SHULFUR%20SMP-Hidden%20Treasures-FFD700?style=for-the-badge&labelColor=1a1a1a" alt="SHULFUR SMP Hidden Treasures">
</p>

<h1 align="center">ShulfurHunt: The 12 Hidden Treasures</h1>

<p align="center">
  <a href="https://github.com/gs0751509-beep/panel1233/releases/latest/download/ShulfurHunt-1.0.0.jar">
    <img src="https://img.shields.io/badge/⬇%20Download-ShulfurHunt%201.0.0-FFD700?style=for-the-badge&labelColor=1a1a1a" alt="Download ShulfurHunt 1.0.0">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Minecraft-26.3-green" alt="Minecraft 26.3">
  <img src="https://img.shields.io/badge/Paper-26.3-blue" alt="Paper 26.3">
  <img src="https://img.shields.io/badge/Java-25-orange" alt="Java 25">
</p>

<p align="center">
  A Paper plugin for <b>SHULFUR SMP</b> that runs the <i>12 Hidden Treasures</i> event.<br>
  The Nether stays locked until players find all 12 hidden Obsidian Blocks across the world.
</p>

---

## Features

- **12 hidden treasures:** Each treasure is a single chest holding exactly one Obsidian Block.
- **Clue system:** Players see the next clue with `/huntclue`. Each claim broadcasts the next clue to all online players.
- **One-time claims:** A treasure can be claimed only once, and the claim is saved before the item is given.
- **Anti-exploit protection:** Unclaimed chests cannot be opened, broken, exploded, moved by pistons, or drained by hoppers.
- **Progress tracking:** Progress is shown as `x/12` and announced at milestones (3, 6, 9) and on completion.
- **Nether gate:** The Nether is blocked for players (portals, teleports, mob portals, and new portal creation) until an admin opens it.
- **Persistent state:** Progress, event state, and Nether state survive server restarts.

---

## Requirements

| Component | Version |
|-----------|---------|
| Server software | Paper 26.3 |
| Java | 25 |
| Build tool | Gradle 9.1.0 (included via wrapper) |

Set `allow-nether=true` in `server.properties`. The plugin controls Nether access itself, so the dimension must be loaded.

---

## Installation

### Option 1: Download the release (recommended)

1. Click the **Download** button at the top of this page.
2. Copy `ShulfurHunt-1.0.0.jar` to your server's `plugins/` folder.
3. Make sure `allow-nether=true` is set in `server.properties`.
4. Restart the server. The console should show `Hidden Treasures ready`.

### Option 2: Build from source

```bash
git clone https://github.com/gs0751509-beep/panel1233.git
cd panel1233
chmod +x gradlew
./gradlew build
```

The jar is created at `build/libs/ShulfurHunt-1.0.0.jar`.

---

## Admin Setup

1. **Place 12 chests.** Use single chests (not double chests) in caves, ravines, and underground areas. Cover them, but keep them reachable.
2. **Set each treasure.** Stand near a chest, look directly at it (within 5 blocks), and run:
   ```
   /huntset <number> <clue>
   ```
   Example: `/huntset 1 Where the bats sleep beneath the old well.`
   Each chest is filled with exactly one Obsidian Block.
3. **Verify.** Run `/huntstatus`. All 12 treasures should be set.
4. **Start the event.** Run `/huntstart`. This broadcasts the start and the first clue.

To change a treasure, stop the hunt with `/huntstop`, then run `/huntset <number> remove` and place it again.

---

## Commands

| Command | Permission | Description |
|---------|------------|-------------|
| `/huntset (1-12) (clue)` | `shulfur.hunt.admin` | Place a treasure on the chest you are looking at, with a clue |
| `/huntset (1-12) remove` | `shulfur.hunt.admin` | Remove a treasure and empty its chest (hunt must be stopped) |
| `/huntclue` | `shulfur.hunt.player` | Show the next clue |
| `/huntstart` | `shulfur.hunt.admin` | Start the event (all 12 treasures must be set) |
| `/huntstop` | `shulfur.hunt.admin` | Pause the event |
| `/huntstatus` | `shulfur.hunt.player` | Show progress and state (admins also see unset and uncollected treasures) |
| `/huntreset confirm` | `shulfur.hunt.admin` | Clear all progress, refill chests, stop the hunt, and lock the Nether |
| `/huntnether open` | `shulfur.hunt.admin` | Open the Nether |
| `/huntnether lock` | `shulfur.hunt.admin` | Lock the Nether and return players inside to the overworld |
| `/huntnether status` | `shulfur.hunt.admin` | Show the Nether state |

### Permissions

| Permission | Default | Description |
|------------|---------|-------------|
| `shulfur.hunt.admin` | Operators | Manage the event and the Nether gate. Admins can also enter a locked Nether. |
| `shulfur.hunt.player` | Everyone | Use `/huntclue` and `/huntstatus` |

---

## Opening the Nether

When all 12 Obsidian Blocks are claimed, the server announces that the Nether is ready. Then:

1. Run `/huntnether open`. The Nether opens immediately and portals work.
2. Or set `nether.auto-open-on-completion: true` in `config.yml` and restart the server. The Nether then opens automatically on completion.

The Nether state is saved, so it stays open after a restart. To lock it again, run `/huntnether lock`.

---

## Configuration

Settings are in `plugins/ShulfurHunt/config.yml`.

| Key | Default | Description |
|-----|---------|-------------|
| `nether.auto-open-on-completion` | `false` | Open the Nether automatically when all 12 treasures are claimed |
| `messages.*` | See file | All player-facing messages, using [MiniMessage](https://docs.advntr.dev/minimessage/) formatting |

Progress is stored in `plugins/ShulfurHunt/data.yml`. Do not edit this file while the server is running.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Plugin does not load | Confirm the server runs Paper 26.3 and Java 25. Check the console for `Could not load` or `Error occurred while enabling`. |
| Warning: no Nether world is loaded | Set `allow-nether=true` in `server.properties` and restart. |
| `/huntset` says "look directly at a chest" | Stand within 5 blocks and look at a single chest. |
| `/huntstart` says treasures are missing | Run `/huntstatus` to see which numbers are unset, then set them. |
| Download button gives a 404 | Create the release first (see below). |

---

## Releasing a New Version

1. Build the jar with `./gradlew build`.
2. On GitHub, open **Releases → Create a new release**.
3. Tag: `v1.0.0`. Title: `ShulfurHunt v1.0.0`.
4. Attach `build/libs/ShulfurHunt-1.0.0.jar` under **Attach binaries**.
5. Click **Publish release**.

For a new version, update the version in `build.gradle.kts`, `plugin.yml`, and the download link in this README.

---

## Project Structure

```
panel1233/
├── .github/workflows/build.yml      CI build (GitHub Actions)
├── gradle/wrapper/                  Gradle wrapper
├── src/main/java/com/shulfur/hunt/
│   ├── HiddenTreasuresPlugin.java   Commands, messaging, event flow
│   ├── TreasureManager.java         Treasure state and persistence
│   └── TreasureListener.java        Claiming, protection, Nether gate
├── src/main/resources/
│   ├── plugin.yml                   Plugin metadata, commands, permissions
│   └── config.yml                   Settings and messages
├── build.gradle.kts
└── settings.gradle.kts
```

---

## License

This project is intended for use by SHULFUR SMP. Add a license file if you plan to distribute it publicly.
