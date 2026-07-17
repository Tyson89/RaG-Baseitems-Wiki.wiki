# Server Setup and Troubleshooting

## Required and optional integrations

- Coffee as a liquid requires the [RaG Liquid Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=2921783686).
- Additional CF-Cloud logs are available through [RaG Baseitems Extended Logging](https://steamcommunity.com/sharedfiles/filedetails/?id=2943528928).

## Container damage on PVE servers

RaG Baseitems respects the following DayZ server setting:

```c
disableContainerDamage = 1;
```

When enabled in `serverDZ.cfg`, RaG Baseitems containers are included in the container-damage restriction.

## Placement problems

If players cannot place items correctly:

1. Open `serverDZ.cfg`.
2. Confirm that gameplay-file loading is enabled:

   ```c
   enableCfgGameplayFile = 1;
   ```

3. Open `cfggameplay.json`.
4. Find the `HologramData` section.
5. Confirm that the relevant collision and clipping checks are disabled for your intended placement rules.
6. Validate the JSON and restart the server.

## Configuration changes

Use the [server-configuration reference](JSON-File-explanation) for repair health, Workbench recipes, car-lift behavior, sounds, and Christmas events.

Always back up a working configuration before editing it. A malformed JSON file can prevent settings from loading.
