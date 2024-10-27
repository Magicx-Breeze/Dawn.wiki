To add supported standalone emulators in Dawn, you need to do two things.

***

First, ensure your device is connected to the PC via Type-C. Navigate to My Computer - QUAD-CORE A133 aw4 -> Internal Storage -> Android -> data -> magic.mini.m -> file -> Config -> json -> EmulatorConfig.json

1. In the EmulatorConfig.json file, edit the corresponding platform and add the standalone emulator name in the "sa_core" field, for example, `ppsspp-sa`.

2. Find My Computer - QUAD-CORE A133 aw4 -> Internal Storage -> Android -> data -> magic.mini.m -> file -> Config -> json -> LaunchEmulator.json

This file configures launching standalone emulators and is composed of multiple JSON objects. Now you need to add a run configuration for the standalone emulator you just added. You can refer to existing configurations; I'm sure you'll understand easily. Below are some parameter descriptions:

| Field           | Description                                           |
|----------------|------------------------------------------------------|
| **{file.path}** | This is the path variable for the ROM.               |
| **{file.uri}**  | This is the ROM path in URI format.                  |
