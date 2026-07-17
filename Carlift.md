# Car Lift

The car lift diagnoses damaged vehicle attachments and components, then allows the vehicle to be repaired while it remains raised.

## Requirements

- Car-lift kit
- Cable reel
- Connected power source
- Notebook
- Supported vehicle

## Operation

1. Place the car lift using its kit.
2. Connect the car lift to a power source using a cable reel.
3. Attach the notebook to the car lift.
4. Drive the vehicle onto the platform and park it.
5. Use the control at the front of the lift to raise the vehicle.
6. Start the diagnostic process from the notebook.
7. Review the in-game notification containing the diagnostic results.
8. If damage was found, use the notebook to repair the vehicle.
9. Lower the vehicle when the work is complete.

## Diagnostic rules

- A repair can only be started after a diagnostic scan finds damage.
- Repairing does not damage the notebook.
- Each diagnostic scan can damage the notebook when that behavior is enabled in the [server configuration](JSON-File-explanation).
- A full-health notebook supports up to five scans under the documented behavior.
- Lowering the vehicle invalidates the current diagnostic. Raise and scan the vehicle again before another repair.

## Vehicle compatibility

The lift has been tested with vanilla vehicles and RaG vehicles. A modded vehicle with incorrectly configured damage systems can produce null-pointer errors or incomplete results. Compatibility with every third-party vehicle cannot be guaranteed.

[Watch the car-lift showcase](https://www.youtube.com/watch?v=XseV4CR7qK8)
