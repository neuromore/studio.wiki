Work In Progress - Applies only to MASTER/Next Version 1.4.4

# Devices

About device support in neuromore Studio

## 1) Overview

### Electroencephalography (EEG)

| Vendor        | Device          | Model    | OOB | SDK | Win10   | Linux | OSX |
| ------------- | --------------- | -------- | --- | --- | ------- | ----- | --- |
| ABM           | B-Alert         | X10, X24 | No  | Yes | Yes (x86) | No    | No  |
| Brainquiry    | PET             | 4.0      | No  | Yes | Yes (x86) | No    | No  |
| Emotiv        | EPOC            | 1.0      | No  | Yes | Yes     | No    | WIP |
| Emotiv        | Insight         | 1.0      | No  | Yes | Yes     | No    | WIP |
| Interaxon     | Muse            | 2016     | Yes | Yes | Yes     | Yes   | Yes |
| Mitsar        | EEG             | 201      | Yes | Yes | Yes     | ?     | ?   |
| NeuroSky      | MindWave Mobile | MW003    | No  | Yes | Yes     | No    | WIP |
| OpenBCI       | Cyton (+Daisy)  | V3-32    | Yes | No  | Yes     | Yes   | Yes |
| SenseLabs     | VERSUS          | ?        | Yes | No  | Yes     | Yes   | Yes |

* OOB: No self-compile needed. Works with our github release versions.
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

### Interaxon Muse 2016

**SDK v3.4.1**

_Note: These links are from Google's [cache](https://sites.google.com/a/interaxon.ca/muse-developer-site/download). Vendor took the old SDK sites offline, see [here](https://choosemuse.com/development/)._

* [Windows](http://storage.googleapis.com/ix_downloads/musesdk-3.4.1/musesdk-3.4.1-windows-installer.exe)
* [OSX](http://storage.googleapis.com/ix_downloads/musesdk-3.4.1/musesdk-3.4.1-osx-installer.app.zip)
* [Linux](http://storage.googleapis.com/ix_downloads/musesdk-3.4.1/musesdk-3.4.1-linux-installer.run)

**Steps**
* Download and install the SDK(s)
* Win10: Copy the __Muse__ folder from the installed location `%PROGRAMFILES(X86)%` to the folder of the Studio executable.
* Start Studio and run __muse-io__ from the `Tools` menu bar entry
 
[[/img/studio_muse_start_io_entry.png|Muse IO entry in menu bar]]

* Win10: Will automatically start the __muse-io.exe__ in subfolder __Muse__
* OSX/Linux: Will show a dialog and ask you to manually locate and start __muse-io__ from the SDK
* No compiling required. `INCLUDE_DEVICE_INTERAXON_MUSE` is enabled by default.

### Mitsar EEG 201

* Requires proprietary SDK
* Requires __MitsarConnector.exe__ from SDK to stream to Studio using OSC
* No Download link

**Steps**
* Download SDK
* Copy SDK folder __Mitsar__ (__MitsarConnector.exe__ must be inside) to the location of the Studio executable.
* The __MitsarConnector.exe__ is started automatically (if present) by triggering a device search in Studio 
* No compiling required. `INCLUDE_DEVICE_MITSAR` is enabled by default.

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

## 5) Additional References

* [Documentation for Biosensors/Devices before OpenSource](https://doc.neuromore.com/?cat=0&page=2) 
