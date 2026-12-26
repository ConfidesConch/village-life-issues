<p align="center"><img src="docs/logo.png" alt="Village Life" width="180"></p>

# Village Life

**Version:** 2.1.4.1 · **Minecraft Java Edition 26.3** with **NeoForge** · **License:** All Rights Reserved

Build your village **exactly the way you like it**, with normal Minecraft blocks and no blueprints. Hang a building marker on the wall, choose what the building is for, and residents move in. They find work, follow a daily routine, make friends, start families and turn your houses into a living village.

## 🏡 Build freely
- A house, a workshop, a storehouse: any closed room with a door works. Beds, chests and workstations are found automatically, also over several floors.
- Fields, pastures, quarries and mine tunnels get a marker too.
- The marker glows purple when everything fits. If something is missing, it tells you what.

## 👩‍🌾 Residents with a life of their own
- Every resident has a name, a look, needs and moods. They work, eat, meet friends in the evening and sleep in their own bed.
- Friendships, quarrels, couples, and children who go to school and grow up.
- Five job levels from apprentice to grandmaster: experienced residents work faster and craftsmen learn new recipes.

## ⚒️ 23 professions
- **Food and nature:** farmer, fisherman, shepherd, breeder, butcher, cook, baker, druid
- **Material and crafts:** lumberjack, miner, smith, carpenter, storekeeper, enchanter
- **Village life:** merchant, innkeeper, teacher, healer, bard, travel master
- **Defence:** guard, archer, captain

They work together: the miner brings ore, the smith forges tools and armor from it, and the storekeeper keeps the chests sorted and supplies the workshops.

**A village that thinks along:** it does the most urgent work first, residents with nothing to do help carrying, and the village window warns you before food or materials run out.

## 📦 Everything in one window
Press **B** for the village window: residents, jobs, buildings, economy, defence and a parchment-style map.
- **Storage overview:** see all storage chests of the village together, search, filter, and take or store items without walking from chest to chest.
- Problems are shown with a tip on how to solve them.
- A matching minimap you can move, resize and zoom (keys **N** and **U**).

## 💰 Trade and travel
- A market with prices by supply and demand, visiting caravans and a daily trader with rare goods.
- Trade contracts between villages, also between different players, with real deliveries, escorts and ambushes.
- Free fast travel between villages with the travel master.

## 🛡️ Growth and defence
- Your settlement grows into a village and then a town, with more residents and more trade.
- Village laws, co-managers, and plots for your friends.
- Guards, archers and an alarm bell protect you from bandits who really plunder. Attacks can be turned off.

## ❄️ Winter and Christmas
- **Living weather:** light snow, fog and blizzards over the whole Overworld except deserts and jungles, with a forecast in the calendar. In a blizzard residents with free time go indoors.
- **Deep snow** with footprints everyone sees, drifts, and snow that slides off roofs.
- The seasons follow the real date: snowy villages, snowball fights, a Christmas band, an advent calendar and New Year's fireworks. You can turn all of it off.
- 13 winter decorations, craftable all year.

## 🌍 Multiplayer
Made for single player, LAN and dedicated servers. Tested with cities of up to 200 residents.

## 🚀 Quick start
1. Place the **village center** on open ground. You get one and five building markers when you first join a world.
2. Build a house with a door, a roof and beds. Hang a **building marker** on it and right-click it until it shows "House".
3. Build a storehouse with a chest, put some bread inside and set its marker to "Storage".
4. The first resident soon moves in. For work, build a room with a workstation, such as a composter for a farmer, and set the marker to "Workplace". A farmer also needs a fenced field with its own marker.
5. Press **B** and watch your village grow.

To look around first: in a flat creative world with cheats, `/villagelife debug testvillage` builds a complete village
and `/villagelife debug spawnresident 20` fills it. **These commands overwrite blocks.**

## 📥 Installation
1. Install Minecraft Java Edition **26.3** with **NeoForge 26.3.0.100** or newer (26.3.x).
2. Download the mod from Modrinth or CurseForge and put `villagelife-26.3-2.1.4.1.jar` into the `mods` folder, on the server **and** on every player's game.
3. Start the game. Everything is in the creative tab "Village Life" and can be crafted in survival:
   - **Village center:** planks in the corners, cobblestone (or other stone) on the sides, paper in the middle.
   - **Building marker (2):** planks + stick + paper (shapeless).
   - **Bell** (for the alarm and the captain): a stick on top, five gold ingots in the shape of a bell.

A normal bell does **not** found a village, only the village center does.

## 🔧 Customizing

Professions (with crafting recipes), market goods, daily schedules, building requirements and stage rewards
come from data packs – see [`docs/DATAPACKS.md`](docs/DATAPACKS.md). Balance values (village radius, hunger,
raids, …) are in the mod settings (`config/villagelife-*.toml`, also in the in-game mod list).

**For mod developers:** a small, stable API with events and read-only lookups – also described in
[`docs/DATAPACKS.md`](docs/DATAPACKS.md#for-mod-developers).

## 🐛 Bugs and ideas

Please report them on the [issue tracker](https://github.com/ConfidesConch/village-life-issues/issues). Tell us the
Minecraft, NeoForge and Village Life versions and attach `logs/latest.log` if possible.

## 💡 Inspiration

Village Life takes **ideas** – not code or graphics – from MineColonies and TekTopia. Everything is developed
independently.

## 📜 License

All rights reserved, see [LICENSE](LICENSE). You are welcome to use the mod on servers and in free modpacks, to make
videos about it (also monetized), and to publish your own addons, data packs and translations. Please do not upload
the mod elsewhere or reuse its code and graphics. Copies published earlier under LGPL-3.0 keep that license.
