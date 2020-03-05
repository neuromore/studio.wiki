Work In Progress - Applies only to MASTER/Next Version 1.4.4

# Devices

About device support in neuromore Studio

## 1) Overview

### Electroencephalography (EEG)

| Vendor        | Device          | Model    | OOB | SDK | Win10 | Linux | OSX |
| ------------- | --------------- | -------- | --- | --- | ----- | ----- | --- |
| ABM           | B-Alert         | X10, X24 | No  | Yes | Yes   | No    | No  |
| Brainquiry    | PET             | 4.0      | No  | Yes | Yes   | No    | No  |
| Emotiv        | EPOC            | 1.0      | No  | Yes | Yes   | No    | WIP |
| Emotiv        | Insight         | 1.0      | No  | Yes | Yes   | No    | WIP |
| Interaxon     | Muse            |          | No  | ?   | ?     | ?     | ?   |
| Mitsar        | EEG             | 201      | Yes | ?   | ?     | ?     | ?   |
| NeuroSky      | MindWave Mobile | MW003    | No  | Yes | Yes   | No    | WIP |
| OpenBCI       | Cyton (+Daisy)  | V3-32    | Yes | No  | Yes   | Yes   | Yes |
| SenseLabs     | VERSUS          | ?        | Yes | No  | Yes   | Yes   | Yes |

* OOB: Out-Of-Box (works directly with our github release versions)
* SDK: Vendor provides a (proprietary) SDK that is required at compile-/runtime

### Heart Rate Monitoring (HRM)

All Bluetooth LE based heart rate monitors should work.
The following ones have been tested explicitly:

| Vendor        | Device       | OOB | Win10 | Linux | OSX | Notes |
| ------------- | ------------ | --- | ----- | ----- | --- | ----- |
| Polar         | H7           | Yes | Yes   | Yes   | Yes | Must be paired on Windows      |
|  | | | |
|  | | | |

## 2) Device Details

### ABM B-Alert X10/X24

* Requires proprietary SDK
* Ours includes WIN-X86 only
* No Download link

**Steps**
* Copy *.h from SDK to [here](https://github.com/neuromore/studio/tree/master/deps/include/ABM)
* Copy ABM*.lib and ABM*.dll from SDK to [here](https://github.com/neuromore/studio/tree/master/deps/prebuilt/win/x86)
* Enable `INCLUDE_DEVICE_ADVANCEDBRAINMONITORING` in [Config.h](https://github.com/neuromore/studio/blob/master/src/Engine/Config.h) of Engine
* Build (Windows x86 only)

### Brainquiry PET 4.0

* Requires proprietary SDK
* Ours includes WIN-X86 only
* No Download link

**Steps**
* Copy __BQPetDLL.h__ from SDK to [here](https://github.com/neuromore/studio/tree/master/deps/include/brainquiry)
* Copy __BQPetDLL.lib__ and __BQPetDLL.dll__ from SDK to [here](https://github.com/neuromore/studio/tree/master/deps/prebuilt/win/x86)
* Enable `INCLUDE_DEVICE_BRAINQUIRY` in [Config.h](https://github.com/neuromore/studio/blob/master/src/Engine/Config.h) of Engine
* Build (Windows x86 only)

### Emotiv EPOC/Insight

Uses public, but proprietary [community-sdk](https://github.com/Emotiv/community-sdk) for integration.

**Steps**

* Copy *.h from [here](https://github.com/Emotiv/community-sdk/tree/master/include) and [here](https://github.com/Emotiv/community-sdk/tree/master/include/Legacy%20header%20files) to [here](https://github.com/neuromore/studio/tree/master/deps/include/emotiv)
* Copy *.lib from [here](https://github.com/Emotiv/community-sdk/tree/master/lib/win32) and *.dll from [here](https://github.com/Emotiv/community-sdk/tree/master/bin/win32) to [here](https://github.com/neuromore/studio/tree/master/deps/prebuilt/win/x86) 
* Copy *.lib from [here](https://github.com/Emotiv/community-sdk/tree/master/lib/win64) and *.dll from [here](https://github.com/Emotiv/community-sdk/tree/master/bin/win64) to [here](https://github.com/neuromore/studio/tree/master/deps/prebuilt/win/x64)
* Enable `INCLUDE_DEVICE_EMOTIV` in [Config.h](https://github.com/neuromore/studio/blob/master/src/Engine/Config.h) of Engine
* Build

### NeuroSky MindWave Mobile

**SDK**
* [Windows Developer Tools 3.2](https://store.neurosky.com/products/pc-developer-tools)
* [Mac Developer Tools 3.3](https://store.neurosky.com/products/mac-developer-tools)

**Steps**
* Download SDK(s)
* Copy __thinkgear.h__ from SDK to [here](https://github.com/neuromore/studio/tree/master/deps/include/neurosky)
* Copy __thinkgear.lib__ and __thinkgear.dll__ from SDK to [here](https://github.com/neuromore/studio/tree/master/deps/prebuilt/win/x86)
* Copy __thinkgear64.lib__ and __thinkgear64.dll__ from SDK to [here](https://github.com/neuromore/studio/tree/master/deps/prebuilt/win/x64)
* Enable `INCLUDE_DEVICE_NEUROSKY_MINDWAVE` in [Config.h](https://github.com/neuromore/studio/blob/master/src/Engine/Config.h) of Engine
* Build

### SenseLabs VERSUS

* No SDK or any further steps needed
* Our implementation directly uses the serial port (bluetooth) of the device.

## 3) Device Settings in Studio

Can be accessed using the menu bar entry `Edit`->`Settings`

[[/img/studio_settings_devices.png|Settings Devices]]

Check:

* Your real/desired device is enabled here
* The test device is disabled if you got a real EEG (not required, but recommended)

Others:

* By default devices are not discovered automatically (see `Automatic Device Search` setting).
* Manual scan is initiated by clicking the loupe icon in the Devices widget.

[[/img/studio_devices_loupe.png|Devices Scan Icon]]

## 4) OSC Streaming / Unsupported Devices

* Any device can be integrated if its SDK supports OSC streaming
* Use the `OSC Input` node and send data to its configured OSC address.
