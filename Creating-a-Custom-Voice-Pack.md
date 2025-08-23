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

Currently, the program **only supports `.wav` files**.

You can check the default soundpack here: [Bean.json](https://github.com/lambda-pixel/EDVoice/blob/master/assets/voicepack/Bean.json). All sound files are located in a subdirectory, and paths are relative to the JSON file.

