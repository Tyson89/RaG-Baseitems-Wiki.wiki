![](https://i.postimg.cc/hGwdc8B2/Main-Title.png)

# RaG Baseitems

* Low-Poly Models (many self-made)
* Every Model has up to 6 LOD's
* Proxy Attachments Hide when closed.
* Many Custom Open/Close sounds.
* All Music for the Gramophone is Royalty-Free.
* Lantern lights are only visible during night.
* Every Item which is openable, will automatically close after a Server restart - if it's open.
* Every openable item can be locked with a Codelock.
* Own Codelock config for Server Owners.
* If you have "disableContainerDamage = 1;" in your serverDZ.cfg, then RaG Baseitems are also included. (For PVE Servers mainly)
* Most Items can be placed with a Kit.
* If there is no Kit, then it can be crafted on the Workbench.
* Small Metal Sheets = Hacksaw + Metal Plate
* Small Plastic Sheets = Pliers + any plastic item

### JSON file for Server Owners:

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

**Note: In order to use Coffee as a liquid you will need:**

[RaG Liquid Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=2921783686)

**For more logs in CF-Cloud:**

[RaG Baseitems Extended Logging](https://steamcommunity.com/sharedfiles/filedetails/?id=2943528928)

## Info and Troubleshooting

**If you encounter issues with placing items, make sure to:**

1. Open your serverDZ.cfg and make sure you have "enableCfgGameplayFile = 1"
1. Open your "cfggameplay.json".
1. Under the Category "HologramData" make sure that collision and clipping checks are disabled.

## Donations

If you want to support me:

[Ko-fi](https://ko-fi.com/rag_tyson)

[Patreon](patreon.com/RaGTyson)

## Monetization and Repacking

**This mod is not allowed to be monetized, repacked or reuploaded.**
**However, you are allowed to use this Mod on your approved Monetized Server, as long as this Mod is not part of the Monetization.**

read more here: [Monetization](https://www.bohemia.net/monetization)

Discord Perma Link: [Discord](discord.gg/MRfe4c9h3x)

## Credits:

* Thanks to Lugge for general support and simply being awesome.
* Thanks to Creep for teaching and helping me with Modelling and Substance Painter and Modelling the Big Greenhouse.
* Thanks to Helkhiana for allowing me to use parts of MSP scripts.
* Thanks to Spud from DDU for the Gunwall Models.