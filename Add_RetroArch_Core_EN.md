Adding RetroArch cores in Dawn is a simple task.

***

First, ensure your device is connected to the PC via Type-C.

It is a JSON list composed of multiple objects, located at:

My Computer - QUAD-CORE A133 aw4 -> Internal Storage -> Android -> data -> magic.mini.m -> file -> Config -> json -> EmulatorConfig.json

Find the "Ra_core" field and simply add the name of the core. Note that it is in array format, so don’t forget to add a comma after the previous value.