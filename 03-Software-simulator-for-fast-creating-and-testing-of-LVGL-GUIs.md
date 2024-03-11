## What the simulator can do
If you adjust the software to your needs, most likely you will need several iterations. Each time you have to compile the firmware, upload it to your ESP32 and test the result. Especially creating the LVGL screens is new to most of the users, so a lot of iterations are needed.

This is where the software simulator comes in place. You can compile and run the OMOTE code on your local Windows or Linux machine, showing the LVGL screen. Exactly the same code is used in the simulator as when you compile the firmware.

The simulator runs in Visual Studio Code with PlatformIO. This is what you need anyway for compiling the firmware. No need for any other compiler or development environment. No Visual Studio is needed as often used in other LVGL simulators.

What is not working in the simulator is anything where the ESP32 hardware is needed:
* the hardware keys of the OMOTE (maybe support for simulating the hardware keys will be added in a future version)
* sending and receiving IR messages
* BLE keyboard (bluetooth keyboard) for controlling e.g. a Fire TV or other media players
* battery voltage
* sleep and wakeup
* the last used scene and screen are not saved. After restart, you start with no scene and the first screen.

Sending MQTT messages is on the to do list, but not yet fully working.

## How fast is it
Using the simulator saves a lot of time. And using WSL2/Linux over Windows also saves a lot of time (both for compiling the firmware and using the simulator). Later it will be briefly explained on how to setup WSL2.

environment | ESP32, incl. flashing | simulator
------------ | ------------- | -------------
Windows, full rebuild | 220 sec | 55 sec
Linux/WSL2, full rebuild | 85 sec | 7 sec
Windows, single file change | 80 sec | 12 sec
Linux/WSL2, single file change | 55 sec | 2 sec

Flashing the ESP32 needs 30 sec (included in the numbers above).

## How does it look like
<img width="1000" alt="Windows Simulator" src="https://github.com/CoretechR/OMOTE/assets/14290221/fcd9bf7f-c4af-49d9-9ee9-16ecb3553182">


