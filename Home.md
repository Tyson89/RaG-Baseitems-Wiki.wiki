# RaG Baseitems

RaG Baseitems adds placeable furniture, storage, workstations, decorations, powered devices, and seasonal systems to DayZ. The current source declares **355 public item classes across 23 content modules**; this wiki focuses on the items that need setup or have gameplay behavior.

## Start here

- [Server setup and troubleshooting](Server-Setup-and-Troubleshooting)
- [Server configuration](JSON-File-explanation)
- [Key classnames](Key-Classnames)
- [Codelock integration](Codelock-Integration)
- [Workbench recipes](Workbench)

## Workstations and utilities

| System | What it does |
| --- | --- |
| [Car lift](Carlift) | Raises, scans, and repairs supported vehicles. |
| [Repair Station](Repair-Station) | Repairs one whetstone-compatible item using a Grindstone. |
| [Weapon Cleaner](Weapon-Cleaner) | Repairs one weapon-cleaning-kit-compatible item. |
| [Ammo Cleaner](Ammo-Cleaner) | Repairs one ammunition stack using disinfectant and power. |
| [Sewing Machine](Sewing-Machine) | Repairs one compatible clothing item using thread and a needle. |
| [Table Saw](Table-Saw) | Converts wooden logs into planks. |
| [Workbench](Workbench) | Crafts crates, utilities, decorations, and electrical items. |
| [Coffee system](Coffee-Machine) | Grinds beans and brews coffee or espresso. |
| [Smoker](Smoker) | Dries meat and fish with wooden-stick fuel. |
| [Solar Panel](Solar-Panel) | Powers devices by day and uses an attached truck battery at night. |

## More interactive systems

- [Sleeping Bags](Sleeping-Bags)
- [Christmas Event](Christmas-Event)
- [Other Interactive Items](Other-Interactive-Items): Magazine Pump, Beer Barrel, Trash Can, TV, gramophone, lights, doorbell, paintable wall art, carpets, and more.

## Content categories

The source also includes cabinets, drawers, chests, lockers, safes, fridges, wooden shelves, gun walls, medical storage, shelters, greenhouses, garden objects, plants, wall pictures, summer items, Christmas items, and static building props.

Most large objects are deployed from a `_kit` classname. Workbench outputs and small placeable objects may use their final classname directly. See [Key classnames](Key-Classnames) before editing `types.xml` or trader files.

## Required dependency

**RaG Core is required.** It provides the shared configuration, logging, RPC, and liquid systems used by RaG Baseitems. A separate RaG Liquid Framework installation is obsolete and must not be added.

- [RaG Core wiki](https://github.com/Tyson89/RaG_Core_Wiki/wiki)
- [Discord](https://discord.gg/MRfe4c9h3x)
- [Ko-fi](https://ko-fi.com/rag_tyson)
- [Patreon](https://patreon.com/RaGTyson)
