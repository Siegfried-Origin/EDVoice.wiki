# Introduction

To create your own voice pack, you need to describe voice actions in a JSON file. This file contains three main sections: `status`, `event` and `special`.


```json
{
    "status": { ... },
    "event": { ... },
    "special": { ... }
}
```

You can check the default soundpack here: [Aria.json](https://github.com/lambda-pixel/EDVoice/blob/master/assets/voicepack/Aria/Aria.json). All sound files are located in a subdirectory, and paths are relative to the JSON file.

# Event types

Voice triggers are grouped into three categories, each declared in the relevant section of the JSON:
- `status`: triggers based on changes in Status.json. Each status can have two states: true and false. You can also scope a status to trigger only when the commander is in a Ship, SRV, or On Foot.
- `event`: triggers on journal events recorded in Journal.*.log files.
- `special`: higher-level composite events, built from multiple journal entries, intelligently detected by the program (e.g., when cargo is full).


## Status Definition

Statuses correspond to flags defined in the [Elite Dangerous Status File Documentation](https://elite-journal.readthedocs.io/en/latest/Status%20File.html)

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
        "true": "sounds/LandingGear_Down.mp3",
        "false": "sounds/LandingGear_Up.mp3"
    }
}
```

You **don’t have to provide a file for every status or state**.

For example, to trigger a voice line only when FSD is charging:

```json
"status": {
    "Fsd_Charging": {
        "true": "sounds/Fsd_Charging.mp3"
    }
}
```

### Scoped Statuses (Ship / SRV / On Foot)
Statuses can be restricted to a specific context: `Ship`, `SRV` or `OnFoot`:

```json
"status": {
    "Ship": {
        "Shields_Up": {
            "true": "sounds/Shields_Online.mp3",
            "false": "sounds/Shields_Offline.mp3"
        }
    },
    "SRV": {
        "Srv_Handbrake": {
            "true": "sounds/Srv_Handbrake_On.mp3"
        }
    },
    "OnFoot": {
        "Shields_Up": {
            "true": "sounds/Shields_Online.mp3",
            "false": "sounds/Shields_Offline.mp3"
        }
    }
}
```

If a status is declared **outside of any scope**, it will be triggered in **all situations** (ship, SRV, or on foot).

## Journal Events Definition

A voice line can be triggered whenever a journal event occurs.

1. Check the exact event name in the console logs: `Journal Entry: <event name>`.
2. Set the corresponding voice file in the `event` section.

Example: trigger `DockingGranted.wav` when the `DockingGranted` event occurs:

```json
"event": {
    "DockingGranted": "sounds/DockingGranted.mp3",
    "DockingDenied": "sounds/DockingDenied.mp3"
}
```

## Special Events Definition

Special events are not single journal entries, but conditions detected by the program based on multiple events or contextual logic.

Current list of supported special events:
- CargoFull
- CargoEmpty
- CollectPod
- Activating
- Deactivating
- FuelScoopFinished
- HullIntegrity_Compromised
- HullIntegrity_Critical
- AutoPilot_Liftoff
- AutoPilot_Touchdown

Example:

```json
"special": {
    "CargoFull": "sounds/CargoFull.mp3",
    "FuelScoopFinished": "sounds/FuelScoopFinished.mp3",
    "HullIntegrity_Critical": "sounds/HullCritical.mp3"
}
```

# New Features (since v0.5.0)

From version 0.5.0, you can enrich your voicepack with:

## 1. Cooldowns

A cooldown prevents the same voiceline from being triggered too frequently.
Cooldowns are expressed in milliseconds.

Example: prevent Low_Fuel from spamming more than once every 300 ms:

```json
"status": {
    "Low_Fuel": {
        "true": {
            "files": ["sounds/LowFuel.mp3"],
            "cooldown": 300
        }
    }
}
```

## 2. Alternative voicelines (with probabilities)

You can now declare multiple possible files for the same event.
When triggered, the program will pick one randomly.

If you pass an array of strings, each file has equal chance:

```json
"special": {
    "CollectPod": {
        "files": [
            "sounds/GetPod.mp3",
            "sounds/GetPod1.mp3",
            "sounds/GetPod2.mp3"
        ],
        "cooldown": 30000
    }
}
```

If you pass an array of objects, you can define per-file probabilities:

```json
"status": {
    "Low_Fuel": {
        "true": {
            "files": [
                { "file": "sounds/LowFuel.mp3", "probability": 0.5 },
                { "file": "sounds/Cargo_Scoop_Deployed.mp3", "probability": 0.5 }
            ],
            "cooldown": 300
        }
    }
}
```

Probabilities don’t have to sum to 1.0 — they will be normalized automatically.

## 3. Backward compatibility

The previous JSON format still works.
For example:

```json
"special": {
    "HullIntegrity_Critical": "sounds/HullIntegrity_Critical.mp3",
    "CargoFull": "sounds/Cargo.mp3"
}
```

is still valid, and equivalent to:

```json
"special": {
    "HullIntegrity_Critical": {
        "files": ["sounds/HullIntegrity_Critical.mp3"]
    },
    "CargoFull": {
        "files": ["sounds/Cargo.mp3"]
    }
}
```

# Final Recommendations

* Always use relative paths for portability. Paths are relative to the JSON file.
* When the voice pack is loaded, the program checks for file existence and ignores missing files.
