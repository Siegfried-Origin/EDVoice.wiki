# Introduction
To create your own voice pack, you need to describe voice actions in a **JSON file**. This file contains two main sections:

- **`status`**: corresponds to changes in `Status.json`. Each status can have two states: `true` and `false`.
- **`event`**: corresponds to journal events recorded in `Journal.*.log` files.

```json
{
    "status": {
        …
    },
    "event": {
        …
    }
}
```

Currently, the program **only supports `.wav` files**.

You can check the default soundpack here: [Bean.json](https://github.com/lambda-pixel/EDVoice/blob/master/assets/voicepack/Bean.json). All sound files are located in a subdirectory, and paths are relative to the JSON file.

# Status Definition

Each status corresponds to a string found in the [Elite Dangerous Status File Documentation](https://elite-journal.readthedocs.io/en/latest/Status%20File.html)

* `Docked`
* `Landed`
* `LandingGear_Down`
* `Shields_Up`
* `Supercruise`
* `FlightAssist_Off`
* `Hardpoints_Deployed`
* `In_Wing`
* `LightsOn`
* `Cargo_Scoop_Deployed`
* `Silent_Running`
* `Scooping_Fuel`
* `Srv_Handbrake`
* `Srv_using_Turret_view`
* `Srv_Turret_retracted`
* `Srv_DriveAssist`
* `Fsd_MassLocked`
* `Fsd_Charging`
* `Fsd_Cooldown`
* `Low_Fuel`
* `Over_Heating`
* `Has_Lat_Long`
* `IsInDanger`
* `Being_Interdicted`
* `In_MainShip`
* `In_Fighter`
* `In_SRV`
* `Hud_in_Analysis_mode`
* `Night_Vision`
* `Altitude_from_Average_radius`
* `fsdJump`
* `srvHighBeam`

To declare a voice line for a given status, provide the status name and the path to the file(s) for each state. For example, to set voice lines for `LandingGear_Down`:

```json
"status": {
    "LandingGear_Down": {
        "true": "LandingGear_Down_1.wav",
        "false": "LandingGear_Down_0.wav"
    }
}
```

You **don’t have to provide a file for every status or state**.

For example, to trigger a voice line only when FSD is charging:

```json
"status": {
    "Fsd_Charging": {
        "true": "Sound_FSD_Charging.wav"
    }
}
```

# Journal Events Definition

A voice line can be triggered whenever a journal event occurs.

1. Check the exact event name in the console logs: `Journal Entry: <event name>`.
2. Set the corresponding voice file in the `event` section.

Example: trigger `DockingGranted.wav` when the `DockingGranted` event occurs:

```json
"event": {
    "DockingGranted": "DockingGranted.wav"
}
```

# Final Recommendations

* Only .wav files are supported. Using 44.1 kHz, 16-bit PCM is recommended.
* Always use relative paths for portability. Paths are relative to the JSON file.
* When the voice pack is loaded, the program checks for file existence and ignores missing files.

