# Weapon Cleaner

The Weapon Cleaner repairs weapons, magazines, and other items supported by the vanilla Weapon Cleaning Kit.

## Compatibility

If an item can be repaired with a vanilla Weapon Cleaning Kit, it can also be repaired in the Weapon Cleaner. This rule supports compatible modded items without requiring class overrides.

## Capacity

Only one item can be cleaned at a time. The machine can hold one of the following:

- One rifle in the rifle attachment slot
- One pistol in the pistol attachment slot
- One compatible item in cargo, such as a magazine

Using one location prevents the other attachment and cargo locations from accepting another item.

## Operation

1. Place the Weapon Cleaner using its kit.
2. Attach a rifle or pistol, or place one compatible item in its cargo.
3. Attach Cleaning Solvent.
4. Attach Cleaning Patches.
5. Confirm that the item is worn, damaged, or badly damaged.
6. Start the cleaning process.

The process consumes some solvent and cleaning-patch quantity. By default, the cleaned item is restored to pristine condition; server owners can change the resulting condition with `WeaponCleanerRepairedHealth` in the [server configuration](JSON-File-explanation).

[Watch the Weapon Cleaner showcase](https://www.youtube.com/watch?v=TpxD-9trzGY)
