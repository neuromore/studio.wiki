# Devices

About device support in neuromore Studio 1.4.4 and later

## 1) Overview

### Electroencephalography (EEG)

| Vendor      | Device                 | Model    | OOB | SDK | Win10     | Linux | MacOS | Brainflow |
| ----------- | ---------------------- | -------- | --- | --- | --------- | ----- | ----- | --------- |
| ABM         | B-Alert                | X10, X24 | No  | Yes | Yes (x86) | No    | No    | No        |
| ANT Neuro   | eego amplifiers        | ---      | Yes | No  | Yes       | No    | No    | Both      |
| Brainbit    | Brainbit EEG           | ---      | Yes | No  | Yes       | No    | Yes   | Yes       |
| Brainmaster | Discovery              | 20       | Yes | Yes | Yes (x86) | No    | No    | No        |
| Brainquiry  | PET                    | 4.0      | No  | Yes | Yes (x86) | No    | No    | No        |
| Callibri    | EEG                    | ---      | Yes | No  | Yes       | No    | Yes   | Yes       |
| G.TEC       | Unicorn                | ---      | Yes | No  | Yes       | Yes   | No    | Yes       |
| Emotiv      | EPOC                   | 1.0      | No  | Yes | Yes       | No    | WIP   | No        |
| Emotiv      | Insight                | 1.0      | No  | Yes | Yes       | No    | WIP   | No        |
| FreeEEG32   | ---                    | ---      | Yes | No  | Yes       | Yes   | Yes   | Yes       |
| Interaxon   | Muse                   | 2014     | Yes | Yes | Yes       | Yes   | Yes   | Both      |
| Mitsar      | EEG                    | 201      | Yes | Yes | Yes       | ?     | ?     | No        |
| NeuroSky    | MindWave Mobile        | MW003    | No  | Yes | Yes       | No    | WIP   | No        |
| Neurosity   | Notion, Notion2, Crown | 1, 2     | Yes | No  | Yes       | Yes   | Yes   | Both      |
| OpenBCI     | Cyton (+Daisy)         | V3-32    | Yes | No  | Yes       | Yes   | Yes   | Both      |
| SenseLabs   | VERSUS                 | ---      | Yes | No  | Yes       | Yes   | Yes   | No        |

- OOB (out of box): No self-compile needed. Works with our github release versions.
- SDK: Vendor provides a (proprietary) SDK that is required at compile-/runtime
- Brainflow: Works through the Brainflow node in neuromore Studio. All Brainflow devices are listed at the bottom under the Brainflow section

### Heart Rate Monitoring (HRM)

All Bluetooth LE based heart rate monitors should work.
The following ones have been tested explicitly:

| Vendor   | Device | OOB | Win10 | Linux | MacOS | Brainflow | Notes                     |
| -------- | ------ | --- | ----- | ----- | ----- | --------- | ------------------------- |
| Callibri | ECG    | Yes | Yes   | No    | Yes   | Yes       |                           |
| Polar    | H7     | Yes | Yes   | Yes   | Yes   | No        | Must be paired on Windows |

### Electromyography (EMG)

| Vendor   | Device             | OOB | Win10 | Linux | MacOS | Brainflow |
| -------- | ------------------ | --- | ----- | ----- | ----- | --------- |
| Callibri | EMG                | Yes | Yes   | No    | Yes   | Yes       |
| Oymotion | gForce, gForce Pro | Yes | Yes   | No    | No    | Yes       |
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

### ANT Neuro

- Platforms: Windows

The amplifiers of ANT Neuro can be used out of the box on Windows machines. Just make sure that ANT devices are enabled in the Settings in neuromore Studio and you're ready to go.

### Brainquiry PET 4.0

* Requires proprietary SDK
* Ours includes WIN-X86 only
* No Download link

**Steps**
* Copy __BQPetDLL.h__ from SDK to [here](https://github.com/neuromore/studio/tree/master/deps/include/brainquiry)
* Copy __BQPetDLL.lib__ and __BQPetDLL.dll__ from SDK to [here](https://github.com/neuromore/studio/tree/master/deps/prebuilt/win/x86)
* Enable `INCLUDE_DEVICE_BRAINQUIRY` in [Config.h](https://github.com/neuromore/studio/blob/master/src/Engine/Config.h) of Engine
* Build (Windows x86 only)

### Brainmaster

- Platforms: Windows (x86)
- Devices: Discovery 20

**Steps**
To use the Brainmaster Discovery 20 you first need to contact Brainmaster to get the .dll library file called bmrcm.dll which you will need to copy into the folder where the Studio.exe resides.
Once you have done that you can start Studio (x86) and can start streaming EEG. To also read impedance values at runtime go to Settings>Devices and set the serial number and device password. Then you will be able to test the impedance in the "Devices" window.


### Emotiv EPOC/Insight

Uses public, but proprietary [community-sdk](https://github.com/pandark/emotiv-community-sdk) for integration.

**Steps**
- Copy \*.h from [here](https://github.com/pandark/emotiv-community-sdk/tree/master/include) and [here](https://github.com/pandark/emotiv-community-sdk/tree/master/include/Legacy%20header%20files) to [here](https://github.com/neuromore/studio/tree/master/deps/include/emotiv)
- Copy _.lib from [here](hhttps://github.com/pandark/emotiv-community-sdk/tree/master/lib/win32) and _.dll from [here](https://github.com/pandark/emotiv-community-sdk/tree/master/bin/win32) to [here](https://github.com/neuromore/studio/tree/master/deps/prebuilt/win/x86)
- Copy _.lib from [here](https://github.com/pandark/emotiv-community-sdk/tree/master/lib/win64) and _.dll from [here](https://github.com/pandark/emotiv-community-sdk/tree/master/bin/win64) to [here](https://github.com/neuromore/studio/tree/master/deps/prebuilt/win/x64)
- Enable `INCLUDE_DEVICE_EMOTIV` in [Config.h](https://github.com/neuromore/studio/blob/master/src/Engine/Config.h) of Engine
- Build

### Interaxon Muse 2014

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

### Neurosity

- Platforms: Windows, MacOS, Linux
- Devices: Notion, Notion2 (Crown coming soon)

To use Neurosity devices with neuromore Studio, you'll have to prepare a few steps:

#### Enabling OSC in the Neurosity developer console
You'll have to enable OSC support in the Neurosity developer console.

1. In case you don't have a Neurosity dev account yet, follow [this short guide](https://support.neurosity.co/hc/en-us/articles/360036196792-Create-account-with-Neurosity) to set up your account.
2. Go to your device settings in to the [developer console](https://console.neurosity.co/settings) and enable OSC.
   ![Neurosity OSC](../neuromoreStudio/Images/Biosensors/Neurosity_Enable_OSC.png)

#### Connecting your Neurosity device in neuromore Studio

1. Go to the Network Settings (go to _Edit>Settings>Network_ (Windows) or _NMStudio>Settings>Network_ (MacOS)) and set the Input UDP port to 9000. This is necessary as the Notion devices stream their data through OSC to the Studio.

2. Make sure the device is on the same WIFI network as your computer.
3. Start the device, go to the "Devices" window and click on the search icon (if it is not automatically recognized)
4. Find the device ID in the "Devices" window in neuromore Studio.
   ![Neurosity Device ID](../neuromoreStudio/Images/Biosensors/Neurosity_Device_ID.png)
5. Set the "Device Number" of the Neurosity node in the classifer to the device ID incremented by 1 (e.g. if the device ID is 33285 set it to 33286 in the classifier).
   Note: at the moment we still experience a drift when streaming from Neurosity devices which means that the signal might not be consistently streamed. We are working on a fix for that at the moment with the Neurosity team.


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
