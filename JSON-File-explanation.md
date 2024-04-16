```c
RepairStationRepairedHealth: 1,	Integer; range 0-4 || resulted Health-Level of repaired item; 0 = Pristine; 1 = Worn; 2 = Damaged; 3 = Badly Damaged; 4 = Ruined
```
```c
WeaponCleanerRepairedHealth: 0,	Integer; range 0-4 || resulted Health-Level of repaired item; 0 = Pristine; 1 = Worn; 2 = Damaged; 3 = Badly Damaged; 4 = Ruined
```
```c
SewingMachineRepairedHealth: 1,	Integer; range 0-4 || resulted Health-Level of repaired item; 0 = Pristine; 1 = Worn; 2 = Damaged; 3 = Badly Damaged; 4 = Ruined
```
```c
AmmoCleanerRepairedHealth: 0,		Integer; range 0-4 || resulted Health-Level of repaired item; 0 = Pristine; 1 = Worn; 2 = Damaged; 3 = Badly Damaged; 4 = Ruined
```
```c
TableSawMaxGainedWoodenPlanks: 10, Integer; must be bigger or equal than 4. This will be the amount of Woodenplanks a player receives after using the Tablesaw.
```
```c
AlwaysShowProxies: 0,				bool; 0 = false; 1 = true. Ignore hide/show proxies when open/close any Container/Locker etc.
```
```c
EnableWeaponCleanerSound: 1,		bool; 0 = false; 1 = true. Weapon Cleaner goes brrrr (or not)
```
```c
EnableTrashcanSound: 1,			bool; 0 = false; 1 = true. Trashcan goes brrrr (or not)
```
```c
EnableCarliftNotifications: 1,	bool; 0 = false; 1 = true. Should the Player receive a ingame Notification about all damaged Vehicle attachments/components etc?
```
```c
EnableCraftDecoPumpkin: 1,		bool; 0 = false; 1 = true. Using a PumpkinSeedsPack to craft a Deco Pumpkin.
```
```c
EnableDamageCarliftNotebook: 1,		bool; 0 = false; 1 = true. Applies damage to the attached Notebook after each Scan.
```
```c
CarliftNotebookDamageAmount: 10,	float; range 0.0 - 250.0 || Damage amount which will be applied to the attached Notebook.
```
```c
WorkbenchCrafting: array, ---> bool ---> 0 = false; 1 = true.
```
```c
EnableMineChristmasTree: 0,	bool ---> 0 = false; 1 = true.
```
```c
EnableXmasTreeGifts: 1,	bool ---> 0 = false; 1 = true.
```
```c
XmasTreeMinGiftsAmount: 4,	Integer ---> Minimum amount of Giftboxes to spawn on Christmas Day
```
```c
XmasTreeMaxGiftsAmount: 7,	Integer ---> Maximum amount of Giftboxes to spawn on Christmas Day
```
```c
XmasStockingsMinGiftsAmount: 4,	Integer ---> Minimum amount of items to spawn when player opens a Xmas Stockings
```
```c
XmasStockingsMaxGiftsAmount: 7, Integer ---> Maximum amount of items to spawn when player opens a Xmas Stockings
```
```c
ChristmasDay: 24, Integer ---> Actual Day of Christmas (Be aware that this will check for REAL SERVER TIME, not ingame time!)
```
```c
XmasTreeGifts: array ---> Classnames of items to spawn INSIDE Giftboxes on Christmas Day. Each Giftbox will pick 1 random item.
```
```c
XmasStockingsGifts: array ---> Classnames of items to spawn after player opens a Xmas Stockings
```
```c
XmasCalendarsGifts: array ---> Classnames of items to spawn after player opens a Xmas Calendar Door (Spawns only one each day)
```