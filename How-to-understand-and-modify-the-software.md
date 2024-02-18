# Getting started
OMOTE can be used with almost any device that can be controlled with
* IR signals (infrared)
* MQTT messages
* a BLE keyboard

The software comes with a predefined set of devices that can be taken as starting point.
device | what is it used for | communication | remark
------------ | ------------- | ------------- | -------------
device_samsungTV | TV showing the picture | IR (SAMSUNG) | full set of IR commands for Samsung UE32EH5300
device_yamahaAmp | AV receiver | IR (NEC) | full set of IR commands for Yamaha RX-V359
device_denonAvr  | AV receiver | IR (DENON) | full set of IR commands for Denon AVR-S660H
device_appleTV   | Apple TV media player  | IR (SONY) | only a small set of IR commands
device_smarthome | control your smart home with MQTT | MQTT | example on how to switch and set brightness of a bulb 
device_keyboard_ble | BLE keyboard that can be connected to a media player | BLE | can be used to connect to e.g. a Fire TV or anything else that can be controlled with an BLE keyboard
device_keyboard_mqtt | a special "keyboard" that can send MQTT messages | MQTT | Can be used together with [another ESP32 emulating a hardware keyboard](https://github.com/KlausMu/esp32-mqtt-keyboard) that can be connected to a media player with an USB port. Use this if you can't or don't want to connect your media player with BLE to the OMOTE (BLE needs lot of resources on the OMOTE)

## What is the minimum I have to do?
If you simply want to use this setup and to see how it looks like, then
* copy file `secrets_override_example.h` to `secrets_override.h`
* put in this file your WiFi credentials and the address of your MQTT broker
* compile the firmware and upload it to your OMOTE

If you want to understand how to adjust the software to your needs, please continue reading the next sections.

# Basic concepts

## Devices
In OMOTE, devices are described with their capabilities they can provide. A device can be anything that can be controlled via IR signals, MQTT messages or the BLE keyboard provided by OMOTE.
* a TV
* an AV receiver
* media players like DVD player, Apple TV, etc.
* smart home devices that can be controlled with MQTT messages
* the BLE keyboard is a special device that can be used to control any device which is paired to the OMOTE, e.g. a Fire TV. Such devices don't need to be defined in OMOTE, they simply have to be paired to the BLE keyboard.

Each device definition is placed in a separate folder. The definition of a device is simply a list of commands a device can receive.
* the *.h file lists all available commands (e.g. Volume up, Power toggle etc.)
* the *.cpp file needs to provide a function that is called in `main.cpp` to register this device to be available at runtime.

A lot of devices can be available in your source code, but they are only active at runtime if e.g. `register_device_samsung();` is called in function `setup()` in `main.cpp`.

## Commands
As explained in section "devices", all devices can be registered with the commands they can receive.
Wherever you are in code, a command like `executeCommand(SAMSUNG_POWER_OFF);` can be send. The parameter can be any command that was registered by any device.

Commands can also be used for switching scenes or to do some special purposes. Both will be explained later.

## Scenes
Scenes are made up of a set of devices, selecting the correct inputs for each device and other things. In most cases scenes are something like:
* watching TV
* watching DVD
* watching Apple TV, Fire TV or Google TV

For each scene you can define:
* a start sequence to start up all the devices needed for that scene
* a stop sequence that is executed if you leave a scene
* a keymap that defines which hardware keys on the OMOTE will send which commands

The software comes with a predefined set of scenes:
scene| what is it used for
------------ | -------------
TV | turn on TV and AV receiver, set correct input of TV and receiver
Fire TV | turn on TV and AV receiver, set correct input of TV and receiver, hit HOME on BLE keyboard to bring Fire TV to the start page
Chromecast | turn on TV and AV receiver, set correct input of TV and receiver
Off | turn off all devices

By default, the first three scenes are assigned to the first three hardware keys at the bottom of the OMOTE. The scene 'off' is selected with the power button in the upper right corner of the OMOTE.

Programmatically, a scene can be selected e.g. with `executeCommand(SCENE_FIRETV);`

Logitech Harmony users are used to know "Activities", which is something very similar.

## User frontends
There are two kind of user frontends available in OMOTE: hardware keys and the touchscreen.
### Hardware keys
All hardware keys can be fully customized. They can send any command registered by a device, can switch a scene or can be bind to a special command that can do anything you want to do in code.

For each key you can define a command that is executed if a key is short pressed, and another command (if wanted) that is executed if a key is long pressed. And you can define if the command for a short press is repeated if the key is hold.
```
enum repeatModes {
  // only as fallback
  REPEAT_MODE_UNKNOWN,
  // if you short press or hold a key on the keypad, only one single command from keyCommands_short is sent
  // -> best used if you do not want a command to be sent more than once, even if you press the key (too) long, e.g. when toggling power
  SHORT,
  // if you hold a key on the keypad, a command from keyCommands_short is sent repeatedly
  // -> best used e.g. for holding the key for "volume up"
  SHORT_REPEATED,
  // if you short press a key, a command from keyCommands_short is sent once.
  // if you hold a key on the keypad, a command from keyCommands_long is sent (no command from keyCommands_short before)
  // -> best used if a long key press should send a different command than a short press
  SHORTorLONG,
};
```
A default definition for the hardware keys is provided in `sceneRegistry.cpp` and looks like this:
```
std::map<char, repeatModes> key_repeatModes_default {
                                                                                              {'o', SHORT         },
  {'=', SHORT         },          {'<', SHORTorLONG   },       {'p', SHORT         },         {'>', SHORTorLONG   },
  {'c', SHORT         },                                                                      {'i', SHORT         },
                                                {'u', SHORT         },
                    {'l', SHORT         },      {'k', SHORT         },      {'r', SHORT         },
                                                {'d', SHORT         },
  {'b', SHORT         },                                                                      {'s', SHORT         },
  {'+', SHORT_REPEATED},                        {'m', SHORT         },                        {'^', SHORT         },
  {'-', SHORT_REPEATED},                        {'e', SHORT         },                        {'v', SHORT         },
  {'1', SHORT         },          {'2', SHORT         },       {'3', SHORT          },        {'4', SHORT         },
};

std::map<char, std::string> key_commands_short_default {
                                                                                               {'o', SCENE_ALLOFF},
/*{'=', COMMAND_UNKNOWN},*/     /*{'<', COMMAND_UNKNOWN},*/  /*{'p', COMMAND_UNKNOWN},*/     /*{'>', COMMAND_UNKNOWN},*/
/*{'c', COMMAND_UNKNOWN},  */                                                                /*{'i', COMMAND_UNKNOWN},*/
                                              /*{'u', COMMAND_UNKNOWN},*/
                  /*{'l', COMMAND_UNKNOWN},*/ /*{'k', COMMAND_UNKNOWN},*/ /*{'r', COMMAND_UNKNOWN},*/
                                              /*{'d', COMMAND_UNKNOWN},*/
/* {'b', COMMAND_UNKNOWN},*/                                                                 /*{'s', COMMAND_UNKNOWN},*/
  {'+', YAMAHA_VOL_PLUS},                       {'m', YAMAHA_MUTE_TOGGLE},                   /*{'^', COMMAND_UNKNOWN},*/
  {'-', YAMAHA_VOL_MINUS},                    /*{'e', COMMAND_UNKNOWN},*/                    /*{'v', COMMAND_UNKNOWN},*/
  {'1', SCENE_TV},                {'2', SCENE_FIRETV},         {'3', SCENE_CHROMECAST},        {'4', YAMAHA_STANDARD},
};
```
Remark: you can both use the command `COMMAND_UNKNOWN` or simply comment out the definition to have no definition for a key.

For each scene, you can override the key definitions. Have a look in files `scene_allOff.cpp`, `scene_TV.cpp` etc. for an example.
In a scene file, you can override none of the keys, only some, or all. At runtime, a scene specific definition is used first. If not available, the default definition is taken. If no default definition is available, then no command is executed.

### Touchscreen
The touchscreen can also be used to get status information about devices or to send commands.
The touchscreen is organized in so called tabs. You can swipe left or right to get to the next tab.

If you want a specific action to happen, simply call the `commandHandler` like `executeCommand(SAMSUNG_POWER_OFF);` in the callback function of a GUI element (button, slider etc.). See one of the examples on how to do it, e.g. `gui_smarthome.cpp.`

Currently, we don't provide standard bindings and scene specific bindings for gui actions as we do for the hardware keys. This is something for the near future.
But of course, you can trigger scene specific commands based on the currently active scene. You know at runtime which scene currently is active, so that you can do context specific actions. But it has to be done in code by yourself.

OMOTE is using the [Light and Versatile Graphics Library](https://lvgl.io/), which is very powerful, but also resource demanding.
There is ongoing work to minimize memory usage of lvgl in OMOTE, but this has not yet been finished.
Until then, please be aware that you might encounter memory issues. If you are interested, please read this discussion about [Memory usage and optimization](https://github.com/CoretechR/OMOTE/discussions/59)

If you want to learn more about how to use lvgl, [this is a good starting point](https://docs.lvgl.io/8.3/overview/index.html).

# Architectural overview
The software is divided into components which have only loose coupling, following the MVP pattern.
## commandHandler
* devices register at startup at the commandHandler with the commands they can execute
* can be called at runtime to execute a registered command
* uses the hardware which is needed to execute the command (IR sender, MQTT, BLE)
* can define own commands like `MY_SPECIAL_COMMAND` which is not binded to a single device. Can be used at runtime for whatever you like, e.g. for sending a sequence of commands
## sceneRegistry
* scenes can register at setup to be available at runtime
* each scene must have a unique name
* each scene must provide functions to start and end a scene (which can use the commandHandler to send commands)
* can provide scene specific hardware key definitions
## sceneHandler
* will be called by commandHandler to switch a scene. Since switching a scene is a more complex task, this is forwarded by the commandHandler to the sceneHandler
## guiRegistry
* every tab available on the touchscreen needs to be registered at the guiRegistry
* each gui must provide functions the create the content of the tab
* guiRegistry will be called by guiBase (which is called by main) to create the content of the touchscreen
* if you want to deactivate a gui, simply comment out the corresponding line in `main.cpp`
## keys
* hardware keys already have been explained in detail above 

## components involved at setup
<img width="965" alt="01componentsAtStartup_b" src="https://github.com/KlausMu/OMOTE/assets/14290221/f2459011-60b4-43bc-9755-1a38ccb58e9c">

## components involved for executing a simple command triggered by a hardware key
<img width="965" alt="02componentsForSimpleCommand_c" src="https://github.com/KlausMu/OMOTE/assets/14290221/40ee66c4-5d7f-4cd6-9c91-1406d2ae1604">

## components involved for executing a scene switch
<img width="965" alt="03componentsForSceneSwitching_c" src="https://github.com/KlausMu/OMOTE/assets/14290221/a6c35cf0-795d-45b9-8b8f-e5a536d6f33f">

# How to

## add WiFi credentials
Copy file `secrets_override_example.h` to file `secrets_override.h`. This file will never by under version control, so you can safely put your secrets in this file.

## register new device
* create new folder, similar to `device_samsungTV`
* take an existing device as template and copy e.g. the two files from `device_samsungTV` to your new folder and rename files
* rename function `register_device_samsung()`
* list all the available commands in the header file
* register the commands in the cpp file
* register device in `main.cpp` with a call to `register_device_*()`
* if you need a different kind if IR code to be sent which is currently not supported, add it to `enum commandHandlers` or ask for support

## register new gui
* take an existing gui as template and copy the two files (.h and .cpp)
* if the new gui is specific for a single device, then place the files in the same folder as the device
* if the new gui is for more than one device or not related at all to a device, place it in folder `gui_general_and_keys`
* rename function `register_gui_*`
* register device in `main.cpp` with a call to `register_gui_*()`

## register a scene
* take an existing scene as template and copy the two files (.h and .cpp)
* place them in folder `scenes`
* rename function `register_scene_*`
* define scene specific overrides for the hardware keys
* define start and end sequences for the scene
* register scene in `main.cpp` with a call to `register_scene_*()`