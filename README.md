# Village Life

> A Minecraft mod where you **build your village yourself** – and residents **live** in it.

**Version:** 1.9.2 · **Minecraft Java Edition 26.3** with **NeoForge** · **License:** All Rights Reserved

---

## The idea

Build houses, workshops, farms and storehouses exactly the way you like – with normal Minecraft blocks, no
blueprints. Hang a **building marker** on the wall like a sign and tell the game what the building is for. Residents move in,
find work, follow a daily routine, make friends, start families – and turn your buildings into a living village.

## Features

**Free building**
- Village center block founds a village; building markers register houses, storehouses, workplaces, fenced
  fields, pastures and quarries, and tunnels on a rock face. A pasture can be set to one kind of animal. Rooms, doors, beds, chests and workstations are detected automatically, rebuilds are
  noticed, multi-storey buildings work.
- Clear feedback when a building is not valid, and a marker that glows purple when it is.

**Residents**
- Women and men with their own looks and work clothes per profession, names, needs (food, sleep, mood) and a
  daily routine: work, lunch, free time, sleep.
- They walk, open doors and gates, climb ladders, eat from storage and sleep in their own beds. Newcomers
  arrive when there is room and bring provisions.

**23 professions** – each with a vanilla workstation
- Lumberjack, farmer, fisherman, shepherd, breeder, miner, cook, smith, baker, carpenter, storekeeper,
  merchant, innkeeper, teacher, guard, archer, captain, bard, healer, druid, enchanter, butcher, travel master.
- Production chains: craftsmen work until a stock level is reached, the storekeeper moves materials and
  products, the smith smelts, forges and repairs tools – and forges swords and armor for your guards.
- The breeder keeps every animal in its own pasture, the shepherd shears, the butcher keeps the herds at
  their limit. The miner digs a quarry or a tunnel with stairs, corridors and torches.
- The enchanter enchants the village's tools (faster workers) – and yours, for emeralds.
- Five job levels from apprentice to grandmaster: experienced residents work faster, and craftsmen learn new recipes.
- The storekeeper sorts the storage by kinds of goods; an item frame on a chest reserves it for that item.
- **Storage overview:** the owner and managers see all storage chests of the village in one window – search, categories
  and filters, see which chest holds what, take and store items without walking to the chest.
- The carpenter makes stairs, doors, fences, signs, boats and more in every kind of wood in the storage.

**Economy and trade**
- Market with emeralds and supply-and-demand prices, visiting trade caravans, a village treasury.
- A market trader at the village center every day with rare goods for players.
- **Trade contracts between villages** – also between different players – with deliveries on the road,
  escorts and bandit ambushes.

**Fast travel between villages**
- A travel master at a lodestone turns it into a travel station: right-click it, pick a village on the travel map
  and go. Travelling is free; the farther the village, the longer the journey.

**Community**
- Friendships and quarrels, couples, children who grow up and go to school.
- A tavern that turns into a bar in the evening: guests sit on chairs and benches around tables.
- A bard plays music discs on the village square by day and in the tavern in the evening – everyone who
  listens is in a better mood.
- A healer looks after the injured and blesses the village every morning (everyone works a bit faster);
  a druid helps crops and saplings grow.

**Growth, laws and defence**
- Settlement → village → town with more residents, a larger border and a supply parcel.
- Village laws (rest day, curfew, long evenings), job priorities, co-managers and plots for friends.
- Guards, archers and a captain, an alarm bell, bandit raids that really plunder.

**Seasons and Christmas**
- A calendar follows the real date of the server; admins can also switch winter and Christmas on or off by hand.
- In winter, snow settles in the villages and thaws again afterwards, residents wear hats and scarves, children have
  snowball fights, and a Christmas trader brings festive goods.
- At Christmas time: decorated houses, a band at the village center, an advent calendar, presents, a gathering
  on Christmas Eve and New Year's fireworks. All of it can be turned off in the settings.
- 13 winter decorations of its own, craftable all year: a Christmas tree with light patterns, snowman, candle arch,
  advent wreath, turning pyramid and star, mulled wine stand, sled and more. The advent calendar gives them away.

**Village window** (key **B**)
- Overview with problems and events, residents, jobs, buildings, economy, a parchment-style map that remembers
  explored areas, defence, administration, calendar, patch news and your character – everything in one place.
- Right-click a resident or a building sign and the window jumps right to it. You can keep walking while it is open.
- Minimap (key **N**) in the same parchment style: press **U** to move, resize, zoom it or let it turn with you;
  you are an arrow pointing where you look.
- `/playtime` and `/playtime top` show how long you (and the others online) have played.

**Multiplayer** and dedicated servers are supported from the start. 100+ residents per village run without
noticeable lag.

## Installation

1. Install Minecraft Java Edition **26.3** with **NeoForge 26.3.0.100** or newer (26.3.x).
2. Put `villagelife-26.3-1.9.2.jar` into the `mods` folder – on the server **and** on every player's game.
3. Start the game. The village center and building markers are in the creative tab "Village Life" and can be
   crafted in survival:
   - **Village center:** planks in the corners, cobblestone (or other stone) on the sides, paper in the middle.
   - **Building marker (2):** planks + stick + paper (shapeless).
   - **Bell** (for the alarm and the captain): a stick on top, five gold ingots in the shape of a bell.

   Every player also gets a village center and 5 building markers the first time they join a world (can be
   turned off in the settings). A normal bell does **not** found a village – only the village center does.

## Quick start

1. Place the **village center** on open ground – your village is founded.
2. Build a house with a door, a roof and beds. Hang a **building marker** on its wall – outside next to or
   above the door works fine – and right-click it until it shows "House".
3. Build a storehouse with a chest, put some food (e.g. bread) inside, give it a marker set to "Storage".
4. The first resident soon moves in. For work: a room with a workstation, e.g. a composter for a farmer, with
   a marker set to "Workplace", and a fenced field with a marker on its fence set to "Field" (herders need a
   fenced "Pasture", the miner a fenced "Quarry" or a "Tunnel" marker on a rock face).
5. Press **B** to open the village window – you see and control everything there.

For a quick look in a flat creative world with cheats: `/villagelife debug testvillage` builds a complete
village, `/villagelife debug spawnresident 20` fills it.

## Customizing

Professions (with crafting recipes), market goods, daily schedules, building requirements and stage rewards
come from data packs – see [`docs/DATAPACKS.md`](docs/DATAPACKS.md). Balance values (village radius, hunger,
raids, …) are in the mod settings (`config/villagelife-*.toml`, also in the in-game mod list).

**For mod developers:** a small, stable API with events and read-only lookups – also described in
[`docs/DATAPACKS.md`](docs/DATAPACKS.md#for-mod-developers).

## Bugs and ideas

Please report them on the [issue tracker](https://github.com/ConfidesConch/village-life-issues/issues). Tell us the
Minecraft, NeoForge and Village Life versions and attach `logs/latest.log` if possible.

## Inspiration

Village Life takes **ideas** – not code or graphics – from MineColonies and TekTopia. Everything is developed
independently.

## License

All rights reserved, see [LICENSE](LICENSE). You are welcome to use the mod on servers and in free modpacks, to make
videos about it (also monetized), and to publish your own addons, data packs and translations. Please do not upload
the mod elsewhere or reuse its code and graphics. Copies published earlier under LGPL-3.0 keep that license.
