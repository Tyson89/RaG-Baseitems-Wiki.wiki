# Server Configuration

The RaG Baseitems JSON file controls repair results, workstation behavior, craftable objects, and Christmas events. Boolean settings use `0` for disabled and `1` for enabled.

> [!IMPORTANT]
> Back up your working file before editing it. Validate the JSON after every change and restart the server to load the new configuration.

## Complete example

```json
{
    "RepairStationRepairedHealth": 1,
    "WeaponCleanerRepairedHealth": 0,
    "SewingMachineRepairedHealth": 1,
    "AmmoCleanerRepairedHealth": 0,
    "TableSawMaxGainedWoodenPlanks": 10,
    "AlwaysShowProxies": 0,
    "EnableWeaponCleanerSound": 1,
    "EnableTrashcanSound": 1,
    "EnableCarliftNotifications": 1,
    "EnableCraftDecoPumpkin": 1,
    "EnableDamageCarliftNotebook": 1,
    "CarliftNotebookDamageAmount": 10.0,
    "WorkbenchCrafting": {
        "EnableCraftFlamingo": 1,
        "EnableCraftFishingBox": 1,
        "EnableCraftBeachBall": 1,
        "EnableCraftVolleyBall": 1,
        "EnableCraftAmmoCleaner": 1,
        "EnableCraftMetalAmmoBox": 1,
        "EnableCraftMetalAmmoBoxBlack": 1,
        "EnableCraftMetalAmmoBoxGreen": 1,
        "EnableCraftFirewoodHolder": 1,
        "EnableCraftBarrelFurnace": 1,
        "EnableCraftWateringCan": 1,
        "EnableCraftTrashCan": 1,
        "EnableCraftWallPicture": 1,
        "EnableCraftGrenadeCrate": 1,
        "EnableCraftPistolAmmoCrate": 1,
        "EnableCraftSmallGunCrate": 1,
        "EnableCraftSmokeGrenadeCrate": 1,
        "EnableCraftLargeRifleCrate": 1,
        "EnableCraftLargeShotgunCrate": 1,
        "EnableCraftRifleAmmoCrate": 1,
        "EnableCraftShotgunAmmoCrate": 1,
        "EnableCraftWellsFargoCrate": 1,
        "EnableCraftLargeSlideCrate": 1,
        "EnableCraftMilitaryCrate": 1,
        "EnableCraftWaterBarrel": 1,
        "EnableCraftPlants": 1,
        "EnableCraftGrindStone": 1,
        "EnableCraftCarpet": 1,
        "EnableCraftDoorBell": 1
    },
    "Christmas": {
        "EnableMineChristmasTree": 1,
        "EnableXmasTreeGifts": 0,
        "XmasTreeMinGiftsAmount": 4,
        "XmasTreeMaxGiftsAmount": 7,
        "XmasStockingsMinGiftsAmount": 4,
        "XmasStockingsMaxGiftsAmount": 8,
        "ChristmasDay": 26,
        "ChristmasMonth": 2,
        "XmasTreeGifts": [
            "Honey",
            "BakedBeansCan",
            "ZagorkyChocolate",
            "ZagorkyPeanuts",
            "TacticalBaconCan",
            "Marmalade"
        ],
        "XmasStockingsGifts": [
            "Honey",
            "BakedBeansCan",
            "ZagorkyChocolate",
            "ZagorkyPeanuts",
            "TacticalBaconCan",
            "Marmalade"
        ],
        "XmasCalendarsGifts": [
            "Honey",
            "BakedBeansCan",
            "ZagorkyChocolate",
            "ZagorkyPeanuts",
            "TacticalBaconCan",
            "Marmalade"
        ]
    }
}
```

## General settings

Health-level settings use this scale: `0` pristine, `1` worn, `2` damaged, `3` badly damaged, and `4` ruined.

| Setting | Type | Valid values | Description |
| --- | --- | --- | --- |
| `RepairStationRepairedHealth` | Integer | `0`–`4` | Resulting condition of an item repaired at the Repair Station. |
| `WeaponCleanerRepairedHealth` | Integer | `0`–`4` | Resulting condition of an item repaired in the Weapon Cleaner. |
| `SewingMachineRepairedHealth` | Integer | `0`–`4` | Resulting condition of an item repaired with the Sewing Machine. |
| `AmmoCleanerRepairedHealth` | Integer | `0`–`4` | Resulting condition of an item repaired in the Ammo Cleaner. |
| `TableSawMaxGainedWoodenPlanks` | Integer | `4` or greater | Number of wooden planks produced by the Table Saw. |
| `AlwaysShowProxies` | Boolean | `0` or `1` | Keeps proxy attachments visible instead of hiding or showing them when a container is opened or closed. |
| `EnableWeaponCleanerSound` | Boolean | `0` or `1` | Enables the Weapon Cleaner operating sound. |
| `EnableTrashcanSound` | Boolean | `0` or `1` | Enables the Trash Can operating sound. |
| `EnableCarliftNotifications` | Boolean | `0` or `1` | Displays in-game diagnostic notifications for damaged vehicle attachments and components. |
| `EnableCraftDecoPumpkin` | Boolean | `0` or `1` | Enables crafting a decorative pumpkin from a Pumpkin Seeds Pack. |
| `EnableDamageCarliftNotebook` | Boolean | `0` or `1` | Damages the attached notebook after each car-lift scan. |
| `CarliftNotebookDamageAmount` | Float | `0.0`–`250.0` | Damage applied to the attached notebook after a scan. |

## Workbench crafting

Every entry inside `WorkbenchCrafting` is a Boolean. Set a recipe to `1` to enable it or `0` to disable it.

| Setting | Crafting result |
| --- | --- |
| `EnableCraftFlamingo` | Flamingo |
| `EnableCraftFishingBox` | Fishing tackle box |
| `EnableCraftBeachBall` | Beach ball |
| `EnableCraftVolleyBall` | Volleyball |
| `EnableCraftAmmoCleaner` | Ammo Cleaner |
| `EnableCraftMetalAmmoBox` | Metal ammunition box, default variant |
| `EnableCraftMetalAmmoBoxBlack` | Black metal ammunition box |
| `EnableCraftMetalAmmoBoxGreen` | Green metal ammunition box |
| `EnableCraftFirewoodHolder` | Firewood holder |
| `EnableCraftBarrelFurnace` | Barrel furnace |
| `EnableCraftWateringCan` | Watering can |
| `EnableCraftTrashCan` | Trash can |
| `EnableCraftWallPicture` | Wall painting |
| `EnableCraftGrenadeCrate` | Grenade crate |
| `EnableCraftPistolAmmoCrate` | Pistol-ammunition crate |
| `EnableCraftSmallGunCrate` | Small-gun crate |
| `EnableCraftSmokeGrenadeCrate` | Smoke-grenade crate |
| `EnableCraftLargeRifleCrate` | Large-rifle crate |
| `EnableCraftLargeShotgunCrate` | Large-shotgun crate |
| `EnableCraftRifleAmmoCrate` | Rifle-ammunition crate |
| `EnableCraftShotgunAmmoCrate` | Shotgun-ammunition crate |
| `EnableCraftWellsFargoCrate` | Wells Fargo crate |
| `EnableCraftLargeSlideCrate` | Large slide crate |
| `EnableCraftMilitaryCrate` | Military crate |
| `EnableCraftWaterBarrel` | Water barrel |
| `EnableCraftPlants` | Decorative plants |
| `EnableCraftGrindStone` | Grindstone |
| `EnableCraftCarpet` | Carpets |
| `EnableCraftDoorBell` | Doorbell |

See [Workbench recipes](Workbench) for the documented material requirements.

## Christmas settings

Christmas date checks use the server's real date and time, not the in-game date.

| Setting | Type | Description |
| --- | --- | --- |
| `EnableMineChristmasTree` | Boolean | Enables mining or harvesting the Christmas Tree. |
| `EnableXmasTreeGifts` | Boolean | Enables gifts at the Christmas Tree on the configured date. |
| `XmasTreeMinGiftsAmount` | Integer | Minimum number of gift boxes spawned at the tree. |
| `XmasTreeMaxGiftsAmount` | Integer | Maximum number of gift boxes spawned at the tree. |
| `XmasStockingsMinGiftsAmount` | Integer | Minimum number of items produced when a stocking is opened. |
| `XmasStockingsMaxGiftsAmount` | Integer | Maximum number of items produced when a stocking is opened. |
| `ChristmasDay` | Integer | Real server-calendar day used for the Christmas event. |
| `ChristmasMonth` | Integer | Real server-calendar month used for the Christmas event. |
| `XmasTreeGifts` | Array | Item class names used as random gift-box contents. Each box selects one entry. |
| `XmasStockingsGifts` | Array | Item class names that can spawn when a stocking is opened. |
| `XmasCalendarsGifts` | Array | Item class names that can spawn from a calendar door, limited to one per day. |

Use valid item class names in all gift arrays. Keep minimum values less than or equal to their corresponding maximum values.
