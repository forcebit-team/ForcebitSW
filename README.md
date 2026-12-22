# User Manual - Forcebit Wireless Measurement

## Table of Contents
- [User Manual - Forcebit Wireless Measurement](#user-manual---forcebit-wireless-measurement)
  - [Table of Contents](#table-of-contents)
  - [Repository Contents](#repository-contents)
  - [Tutorials](#tutorials)
  - [General info](#general-info)
  - [Data processing and storage on the gateway](#data-processing-and-storage-on-the-gateway)
  - [Product info](#product-info)
    - [Dot](#dot)
    - [Accbit](#accbit)
    - [Telbit](#telbit)
    - [Forcebit](#forcebit)
    - [Thermobit](#thermobit)
  - [Disclaimer](#disclaimer)
  - [Requirements](#requirements)
  - [Installation](#installation)
    - [Updating the gateway software](#updating-the-gateway-software)
    - [Upgrading an older gateway to version 2](#upgrading-an-older-gateway-to-version-2)
  - [Connectivity Test](#connectivity-test)
  - [Measurements](#measurements)
  - [1. How to run a measurement with GUI](#1-how-to-run-a-measurement-with-gui)
    - [1.1 Measurement](#11-measurement)
    - [1.2 Calibration](#12-calibration)
    - [1.3 Nulling](#13-nulling)
    - [1.4 Advanced Settings](#14-advanced-settings)
    - [1.5 Measuring without the PC (Stop streaming)](#15-measuring-without-the-pc-stop-streaming)
    - [1.6 Retrieval](#16-retrieval)
    - [1.7 Analysis](#17-analysis)
    - [1.8 Settings (Gateway and Network)](#18-settings-gateway-and-network)
  - [2. How to run a measurement with BAT files](#2-how-to-run-a-measurement-with-bat-files)
    - [2.1 Measurement](#21-measurement)
  - [3. How to integrate Python script into your application](#3-how-to-integrate-python-script-into-your-application)
    - [3.1 Using Python Scripting with Pycharm](#31-using-python-scripting-with-pycharm)
    - [3.2 Using Command Prompt](#32-using-command-prompt)
  - [4. How to integrate Matlab script into your application](#4-how-to-integrate-matlab-script-into-your-application)
  - [Frequently Asked Questions (FAQs)](#frequently-asked-questions-faqs)
    - [Installation and Setup](#installation-and-setup)
    - [Gateway and Sensor Connection](#gateway-and-sensor-connection)
    - [Measurement and Settings](#measurement-and-settings)
    - [Calibration and Nulling](#calibration-and-nulling)
    - [Data, Results and Post-processing](#data-results-and-post-processing)
    - [Troubleshooting](#troubleshooting)

## Repository Contents

| File / Folder | Description |
|---|---|
| `ForcebitSW.zip` | The complete Forcebit software package. Extract this to your PC to install the measurement application, GUI, BAT scripts, Python (with PyForcebit environment), Matlab utilities, the files for [upgrading an older gateway](#upgrading-an-older-gateway-to-version-2) (`migration`). The [Wi-Fi power fix](#wifi-power-fix) and the network route for a secondary gateway (see [Preparing your PC](#preparing-your-pc-one-time-only)) are applied from the `Settings` page of the GUI. |
| `Forcebit_Sensor_User_Manual_and_Safety_Regulations.pdf` | Official PDF document covering hardware safety regulations, sensor handling guidelines, and product specifications for the Forcebit sensor family. |
| `README.md` | This file. A step-by-step software user manual explaining installation, GUI usage, BAT file usage, and Python/Matlab scripting integration. |
| `README_figures/` | Folder of screenshots and diagrams referenced throughout this manual. |

## Tutorials

You can find the video tutorials for installation and measurement with Forcebit software in [here](https://www.forcebit.eu/videos).

<!--
## Version History

### 1.0.1 - Date: 18/06/2026

**Major updates:**
- Telbit channels V1↔V3 and V4↔V5 rewired

**Minor updates:**
- MatlabFunctionForPython/resultMeasurement reads results from `.h5` files in the measurement folder
- Bug fixes in GUI

**Should you upgrade?** Recommended if you use Telbit sensors with V1–V5 channels or the Matlab result-reading utility.

**Disclaimer:** Customers who received a Telbit before 18/06/2026 should contact us before updating.

### 1.0.0 - Date: 03/06/2026

**Major updates:**
- A script to update the software in the gateway

**Minor updates:**
- Bug fixes in sampling/connection/disconnection messages

**Should you upgrade?**
Recommended if you received a gateway with automatic updating capabilities.

**Disclaimer:** Customers who received a gateway after 03/06/2026 can contact us if their gateway has the auto update feature.
-->

## General info

This is the user manual for performing wireless measurements using Forcebit products.
This manual is tailored for installation and usage of the software on Windows operating system (Win10 or higher).
In order to use the software, you need at least one Forcebit gateway and one or more Forcebit sensors (Dot, Accbit, Telbit, Forcebit or Thermobit).
With two gateways you can run one time-synchronized measurement with more sensors, see [Measuring with two gateways](#measuring-with-multiple-gateways).
Make sure your laptop is not in power save mode, as it may cause connection issues or problems with displaying.
If you measure on battery power, also apply the [Wi-Fi power fix](#wifi-power-fix).
We recommend using a laptop with at least 8GB RAM and a dual-core processor, ensuring it's connected to a power source during measurements.

<a id="powering-the-gateway"></a>You can power the gateway by plugging it into a power adapter or a powerbank for mobile applications, see the figure below.
The power source should be providing 5V, and at least 15 Watts and 3A current.
The power sources below these requirements might work, but it is not guaranteed.
The gateway also has a unique ID, which is written on the gateway box. 
The gateway is the server of the system and it connects to the computer via Wi-Fi or Ethernet. 
Note that the user must connect to the gateway at least once via Wi-Fi to set up the Ethernet connection correctly.
Afterwards, the user can connect to the gateway via Ethernet cable. 

<a id="powering-the-gateway-figure"></a>[![Three ways of powering the gateway: from a laptop, marked wrong, and from a mains adapter or a powerbank, both marked correct](./README_figures/Powering_gateway.png)](#powering-the-gateway)

A gateway has 2 modes:

1. connected mode: the gateway is connected and ready to receive commands.
2. sampling mode: the gateway is receiving data from the connected sensors, processing and recording them, and streaming them to the computer.

While a gateway is in sampling mode, it keeps measuring and recording even if the computer disconnects, see [Data processing and storage on the gateway](#data-processing-and-storage-on-the-gateway).

Each sensor has a unique ID, which is written on the sensor box and also on the sensor itself.
The first digit of the ID tells the sensor type, and the sensor file is named after the type and the ID, e.g. `Telbit300002.txt`:

| Sensor | Sensor ID | Example sensor file |
|---|---|---|
| Forcebit | 2xxxxx | `Forcebit200009.txt` |
| Telbit | 3xxxxx | `Telbit300009.txt` |
| Accbit | 4xxxxx | `Accbit400005.txt` |
| Dot | 5000xx | `Dot500001.txt` |
| Dot with gyroscope | 5100xx | `Dot510001.txt` |
| Thermobit | 6xxxxx | `Thermobit600001.txt` |

A sensor has 3 modes: 

1. standby mode: the sensor is only advertising its presence to the nearby gateways. 
2. connected mode: the sensor is connected to a gateway and ready to receive commands.
3. sampling mode: the sensor is sampling the selected signals and sending them to the gateway.

**Important Note:** Sensors consume ~20x more power in connected mode than in standby mode.
Always disconnect sensors when not in use.
To protect their battery, the gateway disconnects its sensors by itself when they are not used for 1 hour, see [Idle sensors are disconnected after 1 hour](#idle-disconnect).

<a id="idle-disconnect"></a>
**Idle sensors are disconnected after 1 hour.** When connected sensors are not used for 1 hour (no measurement and no command from the PC), the gateway disconnects them and they return to standby mode.

* The status checks that the GUI sends in the background do not count as use, so an open GUI does not keep the sensors awake.
* The timer starts again at the end of every run, and a running measurement is never interrupted.
* With two gateways, the sensors of both gateways are disconnected.
* The GUI tells you that the sensors were disconnected after 1 hour without use, instead of reporting a lost connection. On the `Measure` tab, the plotted results stay on screen and only the status bar informs you, so you can reconnect the sensors before your next measurement.

The sampling frequency and the number of channels depend on the sensor type:

* A Dot sensor has 3 channels (Ax, Ay, Az) and can sample up to 16 kHz per channel.
* A Dot with gyroscope (5100xx) also has 3 gyroscope channels (Gx, Gy, Gz) for the angular velocity in deg/s. Its acceleration range goes from 4 g to 32 g and its gyroscope range from 62 to 4000 deg/s. At 16 kHz, at most 3 of its 6 channels can be sampled together.
* An Accbit sensor has 4 channels (C1, C2, C3, C4), outputs 3 signals (angle, velocity and acceleration) and can sample up to 8 kHz per channel.
* A Telbit sensor has 5 channels (V1, V2, V3, V4, V5) and can sample up to 4 kHz per channel with ADC signals, and up to 8 kHz per channel without ADC signals.
* A Thermobit sensor has 6 thermocouple channels (Temp1 to Temp6) and a cold-junction channel (Tempcold), and can sample from 8 Hz up to 1024 Hz per channel.

| Sensor  | Max Sampling Frequency |
|---------|-------------------------|
| Dot     | &lt;= 16 kHz |
| Accbit  | &lt;= 8 kHz |
| Telbit  | &lt;= 4 kHz (ADC), &lt;= 8 kHz (non-ADC) |
| Thermobit | 8 Hz to 1024 Hz |
| Aggregate | &lt;= 48 kHz per gateway |

A gateway can connect up to 6 sensors at the same time.
It has a limit of aggregated sampling frequency of 48 kHz.
With two gateways, each gateway has its own limit of 6 sensors and 48 kHz, so one run can hold up to 12 sensors and 96 kHz in total.
Aggregated sampling frequency is the sum of the sampling rates of the channels of connected sensors.
If a Dot is sampling at 16 kHz with 3 channels (Ax, Ay, Az), it consumes 16 x 3 = 48 kHz from the aggregated sampling frequency.
If you sample an Accbit at 4 kHz and a Dot at 4 kHz with all channels, the aggregate sampling rate is 4 x 3 + 4 x 4 = 28 kHz.

## Data processing and storage on the gateway

The gateway does the heavy lifting of a measurement: it processes the sensor data itself and records every run on its own storage.
Your PC only displays the live data and receives the finished results.

**Processing on the gateway.** The gateway converts the raw sensor data into physical units, applies the filters and estimates the angle, velocity and acceleration of Accbits, Telbits and Forcebits.
After the run, a smoothing filter refines the angle, velocity and acceleration estimates.
The processing is optimized so that up to 48 kHz per gateway is processed and sent to your PC in quasi real time.

**Every run is recorded on the gateway.** During a measurement, the gateway writes the results of every sensor to a run folder on its own storage, under the run name you chose.
The live data that your PC receives over Wi-Fi is only used for displaying.
If the Wi-Fi link between your PC and the gateway breaks down, the gateway keeps measuring and recording until the end of the run.

**Results after the run.** When the run ends, the gateway time-synchronizes the results of all sensors and updates the angle, velocity and acceleration with the smoothing filter.
Your PC then downloads these finished results into your data folder.
You can also download any stored run later from the [Retrieval](#16-retrieval) page, for example after a measurement without the PC, see [1.5 Measuring without the PC](#15-measuring-without-the-pc-stop-streaming).

**Absolute time.** Every result file contains the absolute UTC time of every sample (`unixtime` in `.h5`, `UNIXtime` in `.csv`).
The gateway takes this time from your PC's clock when you connect, so keep your PC clock synchronized (Windows does this automatically when the PC is online).
The time between the sensors and between the gateways is synchronized by the gateways themselves and does not depend on your PC.

**Diagnostics.** The gateway writes a `measurement.log` file into every run folder. It lists the sample frames that were lost, the channels that were clipping and other events during the run, so you can check afterwards whether the run was complete.

**Storage.** The gateway keeps a fixed amount of storage for runs and manages it for you:

* Before a run starts, the software checks that the run fits. If it does not, a `Gateway storage` warning tells you how long the gateway can record at these settings, and you can choose `Start anyway` or `Cancel`.
* When a new run does not fit, the oldest runs on the gateway are deleted to make room, and the warning tells you how many runs will be deleted.
* You can see the used storage and delete runs yourself on the [Retrieval](#16-retrieval) page. (Recommended)

**One file per sensor.** All configuration of a sensor is stored in its sensor file in `[installation_path]\SensorAndGatewayFiles`, e.g. `Telbit300002.txt` or `Accbit400001.txt`: the calibration constants and smoothing level, the ADC gains and offsets, the numerical gains and offsets from nulling, and the filter cut-off frequencies.
For a Thermobit, e.g. `Thermobit600001.txt`, it holds the gain and the temperature tables of its thermocouples, see [Thermobit settings](#thermobit-settings).
The software sends this file to the gateway when the sensor is set up, so the gateway always measures with your latest settings.
The same information is also written into the `.h5` and `.csv` result files of every sensor.
To send the calibration of a sensor for support or analysis, send its sensor file.

## Product info

### Dot

The Dot is a small, wireless, triaxial accelerometer for measuring linear vibrations and shocks machinery.
You can find more information and technical specifications of the Dot sensor on [https://forcebit.eu/products/dot/](https://forcebit.eu/products/dot/).

### Accbit

The Accbit is a wireless, multi-axial encoder for measuring shaft angle, angular velocity and angular acceleration.
You can find more information and technical specifications of the Accbit sensor on [https://forcebit.eu/products/accbit/](https://forcebit.eu/products/accbit/).

### Telbit

The Telbit is a wireless, multi-axial telemetry system for measuring shaft angle, angular velocity, angular acceleration, strain and temperature.
You can find more information and technical specifications of the Telbit sensor on [https://forcebit.eu/products/telbit/](https://forcebit.eu/products/telbit/).

### Forcebit

The Forcebit is a wireless, multi-axial telemetry system for measuring shaft torque, bending moments and forces, along with shaft angle, angular velocity and angular acceleration.
You can find more information and technical specifications of the Forcebit sensor on [https://forcebit.eu/products/forcebit-1/](https://forcebit.eu/products/forcebit-1/).

### Thermobit

The Thermobit is a wireless, 6-channel thermocouple logger for measuring temperatures on machinery.
It measures the temperature of up to 6 thermocouples (Temp1 to Temp6) together with the temperature of its cold junction (Tempcold), which it uses to compensate the thermocouple readings.
The Thermobit is supported in the GUI and the BAT files. The Matlab functions do not support it yet.

## Disclaimer

This software is developed to perform wireless measurements with Forcebit sensors.
It is tested on Windows 10 and 11 operating systems.
The software is provided for free of charge for Forcebit customers.

This version only works with gateways that have the version 2 gateway software and firmware.
Gateways delivered before version 2.0.0 cannot be updated with the `Update` button: upgrade them once with the `Migrate` button first, see [Upgrading an older gateway to version 2](#upgrading-an-older-gateway-to-version-2).

## Requirements

* Operating system: Windows10 or higher.
* Memory: 1.2 GB free space at your hard drive.
* Processor: Minimum 2 core CPU with 2.0GHz or higher
* RAM: 4GB or higher
* For migrating an older gateway only: the Windows optional feature `OpenSSH Client`, which is installed by default on Windows 10 and 11.

## Installation

* Please unzip `ForcebitSW.zip` to **a local drive (C:\ or D:\ drive) at your PC**, preferably with 7Zip [[download here](https://www.7-zip.org/download.html)]. The directory that you extract `ForcebitSW.zip` file is the [installation_path], e.g. `C:\ForcebitSW`.
* Save the provided sensor and gateway files to `[installation_path]\SensorAndGatewayFiles`.
* That's all! You are set to go.

### Updating the gateway software

When we release a new version of the gateway software, you can install it yourself:

1. Turn on the gateway and connect your PC to its `forcebit[ID]-gw` Wi-Fi.
2. Start the GUI with `ForcebitApp.bat`, choose `Settings` in the Main Menu and check that the name of your gateway is shown above the buttons, see [1.8 Settings](#18-settings-gateway-and-network).
3. Press `Update`. The software sends the new gateway software, restarts it on the gateway and asks the gateway which version it runs.
4. Wait until the status line reports `Gateway updated from ... to ... (confirmed by the gateway)`.

With two gateways, update each gateway separately by connecting to its own Wi-Fi.

Update your gateways every time you install a new version of the Forcebit software, since some features and fixes run on the gateway (e.g. the [idle disconnect](#idle-disconnect) of version 2.0.1).
The update only replaces the gateway software. It cannot update a gateway that was delivered before version 2.0.0; such a gateway has to be upgraded once with the `Migrate` button, see below.

### Upgrading an older gateway to version 2

Gateways delivered before version 2.0.0 lack the packages and services that version 2 needs, e.g. the PTP time synchronization for [measuring with two gateways](#measuring-with-multiple-gateways).
You do not have to send these gateways back to us: the `Migrate` button on the [Settings](#18-settings-gateway-and-network) page brings a gateway to the version 2 state in one go.
It installs the missing packages, the PTP time synchronization, the timestamping service and the latest gateway software.
The `Update` button stays the quick update of the gateway software only.

**Before you start:**

* The migration needs files that are not part of the `ForcebitSW.zip` download. Please [contact us](https://www.forcebit.eu/contact) and we will send you the files for the `[installation_path]\migration` folder.
* Your PC needs the Windows optional feature `OpenSSH Client`, which is installed by default on Windows 10 and 11.
* Decide the PTP role of the gateway: the gateway your PC connects to over Wi-Fi in a two-gateway measurement is the **master**, the other one the **slave**, see [Gateway roles](#gateway-roles). A gateway that you only use on its own can be a master.

**Step 1 - Create the gateway file (once per gateway).**
If you did not receive a version 2 gateway file for this gateway, create it yourself:

1. Double-click `CreateGatewayFile.bat` in `[installation_path]\migration`. A console window (black screen) opens.
2. Enter the gateway number from the sticker on the gateway, e.g. `100007` (or `7`).
3. Enter the PTP role: `master` or `slave`.
4. For a slave, enter which slave it is: `1` for the first slave gateway, `2` for the second, and so on.

The file is saved as `[installation_path]\SensorAndGatewayFiles\Gateway[nr].txt`, e.g. `Gateway00007.txt`.
If a file of that gateway already exists, you are asked whether to replace it; a Wi-Fi MAC address already stored in it is kept.
The Wi-Fi MACaddress row of a new file is a placeholder that the migration fills in, in Step 2.

**Step 2 - Migrate the gateway.**

1. Power the gateway, see [powering the gateway](#powering-the-gateway-figure), and connect your PC to its `forcebit[ID]-gw` Wi-Fi.
2. Plug the Ethernet port of the gateway into a router with internet access. The gateway downloads the missing packages via internet through Ethernet.
3. Start the GUI with `ForcebitApp.bat`, choose `Settings` in the Main Menu and press `Migrate`.
4. Follow the progress in the `Output` box. The migration might take more than 10 minutes. Do not close the software and do not unplug the gateway: once the installation on the gateway has started, it cannot be cancelled safely.
5. The gateway then reboots. When its Wi-Fi is back after about a minute, reconnect your PC to it. The software waits up to 5 minutes for the gateway and checks that its services run.
6. The migration is complete when the status line reports that the gateway is `migrated` and `back online after the restart`.

The gateway is recognized automatically from its Wi-Fi name, and its gateway file in `[installation_path]\SensorAndGatewayFiles` is completed with its Wi-Fi MAC address, which the GUI needs to connect to the gateway automatically.
It is safe to run the migration again on the same gateway, for example after an interrupted run.
If it reports `Migration failed`, check that your PC is still on the gateway Wi-Fi and the router has internet access, and run it again. If it keeps failing, contact us with the text of the `Output` box.

With two gateways, migrate each gateway separately, each with its own gateway file and role, and connect your PC to its own Wi-Fi.

## Connectivity Test

Before running any measurement, we strongly recommend performing a **connectivity test**.
The measurement data is streamed from the gateway to your PC over Wi-Fi, therefore a weak or slow Wi-Fi link causes packet loss, data gaps or aborted measurements.
The connectivity test checks the quality of the link between your PC and the gateway *before* you start measuring, and tells you what to fix if the link is not good enough.

**How to run the test:**

* Turn on your gateway by plugging it into a stable power source, see [powering the gateway section above](#powering-the-gateway-figure).
* Connect your PC to the `forcebit[ID]-gw` Wi-Fi of your gateway, e.g. `forcebit7-gw` for `GATEWAY 100007`.
* Go to the directory where `ForcebitSW` is installed, double-click on `.\ForcebitApp.bat` and choose `Settings` in the Main Menu.
* Check that the name of your gateway is shown above the buttons, see [1.8 Settings](#18-settings-gateway-and-network).
* Press `Run test`. The test connects to the gateway, checks the link once per second for **15 seconds** and collects the round-trip latency, the Wi-Fi signal strength and the Wi-Fi receive rate. The measured values are printed in the `Output` box. Press `Cancel` to stop the test.
* Perform the test in the same position and with the same power setup that you will use during the measurement, since both the distance to the gateway and the power mode of your PC influence the result.

**Test criteria:**

The test averages the collected values over the 15 seconds and compares them to the following limits:

| Measured quantity | Limit | Meaning |
|---|---|---|
| Average latency | &lt; 10 ms | Round-trip time between your PC and the gateway. Higher values usually indicate a power saving problem. |
| Average signal strength | &gt; 15 % | Strength of the gateway Wi-Fi signal at your PC. Lower values indicate too much distance or obstacles. |

If both criteria are fulfilled, the test reports `Good Wi-Fi connection` and you can continue with the measurement.

![Settings page after a successful test, with the status line reporting Good Wi-Fi connection with 3.4 ms average latency and 78 percent average signal](./README_figures/SettingsConnectivityGood.png)

If one of the criteria fails, the test reports `Bad connection` in red, and the `Output` box lists the actions to take.

![Settings page after a failed test, with the status line reporting Bad connection in red and the Output box listing the actions to take for high latency and low signal strength](./README_figures/SettingsConnectivityBad.png)

**What to do if the test fails:**

* **High latency:**
  1. Make sure your gateway is powered with a 5V and at least 15W/3A stable power source.
  2. Make sure your PC is at least in balanced energy mode (not in power save mode).
  3. Plug your computer in, or use the external Wi-Fi adapter to connect to the gateway Wi-Fi.
  4. If you must work on battery, apply the [Wi-Fi power fix](#wifi-power-fix).
* **Low signal strength:**
  1. Move closer to the gateway.
  2. Remove the obstacles between your PC and the gateway.

After you have addressed the issues, press `Run test` again to retest. Repeat the test until it reports a `Good Wi-Fi connection`.

**Note:** If the gateway connection is lost during the test, the test stops with a message in red and you have to reconnect to the gateway Wi-Fi and start again.

<a id="wifi-power-fix"></a>
**Wi-Fi power fix (laptops on battery):**

Windows keeps separate Wi-Fi `Power Saving Mode` settings for mains and battery power, and by default the battery one saves power.
On battery, the Wi-Fi adapter then sleeps between transmissions and the latency to the gateway becomes irregular, with occasional delays of 200-350 ms.
This can make commands time out and the GUI stop responding, even next to the gateway.
The fix sets the adapter to Maximum Performance for all Windows power plans, so that the connection on battery behaves like the connection on mains.

1. In the Main Menu, choose `Settings`, see [1.8 Settings](#18-settings-gateway-and-network).
2. Press `Apply` next to `Wi-Fi Power Management` and accept the Administrator prompt.
3. Run the Connectivity Test again.

To restore your original Windows settings, press `Restore`.
The fix increases the battery consumption of your laptop slightly while it is applied.

## Measurements

## 1. How to run a measurement with GUI

* Turn on your gateway by plugging it into a stable power source, see [powering the gateway section above](#powering-the-gateway-figure).
* Check out the number written on your gateway, e.g. `GATEWAY 100007`. Then, 7 is the ID of your gateway.
* Connect to `forcebit[ID]-gw` Wi-Fi, in this case `forcebit7-gw`.
* Use the password instead of a PIN to access Forcebit Hotspot. Enter the password provided to connect to the Wi-Fi.
* Go to the directory that `ForcebitSW` is installed.
* Double-click on the `.\ForcebitApp.bat` and the GUI starts.

* First, the Main Menu will appear. In the main menu, you have 5 options:
  1. Measurement: Select Measurement if your sensors are already calibrated after mounting to the shaft or you want to perform linear acceleration measurements. The nulling of the load sensors (Telbit or Forcebit) can be done in the Measurement Window.
  2. Calibration: Select Calibration if you want to calibrate your Accbit, Telbit or Forcebit for rotational kinematics (angle, velocity and acceleration) after mounting to a shaft. This option is only shown if you have an Accbit, Telbit or Forcebit sensor file.
  3. Retrieval: Select Retrieval to copy runs that are stored on the gateway to your PC, or to delete them, see [1.6 Retrieval](#16-retrieval).
  4. Analysis: Select Analysis to open measurement files or whole run folders on your PC and compare their curves in one plot. It needs no gateway, see [1.7 Analysis](#17-analysis).
  5. Settings: Select Settings to test the connection to the gateway, to update or migrate a gateway, and to set up the network of your PC, see [1.8 Settings](#18-settings-gateway-and-network).

Every page has a `Menu` button that brings you back to the Main Menu, see [step 14](#11-measurement) of the measurement.
The steps of the task are shown at the top of the page, e.g. `Connect`, `Settings` and `Measure`, with the current step highlighted.

![Main menu with the Measurement, Calibration, Retrieval, Analysis and Settings cards](./README_figures/MainMenu.jpg)

A console window (black screen) pops up to give you more information during the measurement process and for troubleshooting.

### 1.1 Measurement

You can measure with one gateway, or with two gateways in one time-synchronized run.
The steps below are the same for both. For two gateways, first set up the gateways and your PC as described in [Measuring with two gateways](#measuring-with-multiple-gateways) at the end of this section.

**Steps:**

1. The GUI starts from the `Connect` tab, where you can connect to the gateway and sensors.
The GUI connects to the gateway automatically if there is only one gateway file in `[installation_path]\SensorAndGatewayFiles`, or if one of the gateway files belongs to the gateway whose Wi-Fi your PC is connected to.
Otherwise, press the `Drop Primary Gateway File Here` button and select the desired file, or drag the gateway file from `[installation_path]\SensorAndGatewayFiles` into the designated area.
A successful gateway connection is indicated by the `Gateway connected` message in the status bar, and the area shows `PRIMARY GATEWAY`, the gateway name with its PTP role, e.g. `Gateway00016 (Master)`, and the status `Online`.
If the connection fails, ensure that your Wi-Fi is connected to `forcebit[ID]-gw` of that gateway.

![Connect tab with the progress tabs, the gateway file import area and the status bar marked](./README_figures/GatewayConnection.png)

**If the gateway is still measuring.** A gateway that is still running a measurement, for example after [Stop streaming](#15-measuring-without-the-pc-stop-streaming) or after your PC lost its connection, cannot be used for a new measurement until that run has ended.
The status bar then tells you until when the run continues, e.g. `Measurement run_1 running until 14:30. Press stop to end prematurely.`, and the `Scan` button is replaced by a `Stop` button.

* Wait until the run has ended: the gateway finishes the run and the GUI connects again by itself.
* Or press `Stop` to end the run prematurely. The gateway stops the sensors and finishes the run as usual: the time-synchronized, post-processed results are stored on the gateway under the same run name, and you can retrieve them from the [Retrieval](#16-retrieval) page. After you pressed stop, the gateway is connected automatically after completing the postprocessing of the results.

![Gateway is still busy with an ongoing measurement](./README_figures/GatewayBusy.png)

2. After the connection is successful, `Scan` button is enabled. Then, you press the `Scan` button to list the Forcebit sensors in the vicinity (&lt; 20m) which are not connected to a gateway. Please make sure the sensor has enough power by plugging it, if you cannot see a sensor in the list.  

![Connect tab listing the scanned sensors, some marked Selected and some Available](./README_figures/SensorConnection.png)

3. Please select the sensor you want to measure with and Press `Connect` button. This may take a while if you select more than 4 sensors at once **(max. 6 sensors)**. When all sensors connected, status bar notifies you with `Connected` message. You can also see the connected sensors at the top right.

![Connect tab after connecting, with the connected sensors shown at the top right and the Connect button replaced by Disconnect](./README_figures/SensorConnected.png)

4. After the connection, the `Connect` button is replaced with `Disconnect` button. You can disconnect the sensors by pressing the `Disconnect` button. If you want to reconnect, you can select the sensors again and press `Connect` button. 

   **Adding the secondary gateway (two gateways only).** Once at least one sensor of the primary gateway is connected, the `Add Gateway` button becomes active.
   * Press `Add Gateway`. A second page is added to the `Connect` tab, and the status bar shows `Checking gateway's Ethernet connections...` while the primary gateway looks for the other gateway on its Ethernet cable.
   If it finds a gateway that matches one of the gateway files in `[installation_path]\SensorAndGatewayFiles`, that gateway is connected automatically. Otherwise, drop the gateway file of the slave gateway on the `Drop Secondary Gateway File Here` area.
   Once connected, the area shows `SECONDARY GATEWAY`, `Gateway00017 (Slave)` and the status `Online`. You do not have to change the Wi-Fi of your PC.
   * Press `Scan` and `Connect` on the second page to connect the sensors of the secondary gateway, as in steps 2 and 3. The scan only lists the sensors that this gateway can see.
   * The buttons at the top of the tab, one per gateway, switch between the gateway pages, so you can check which sensors are connected where. The sensor icons at the top right show the sensors of the selected gateway.
   * While the secondary gateway is connected, the `Disconnect` button of the primary gateway is disabled. Press `Remove Gateway` to remove the secondary gateway: its sensors are disconnected first, then the gateway is removed and the GUI returns to the primary gateway page. The primary gateway cannot be removed, but dropping another gateway file on the first page replaces it.

![Secondary gateway added and connected to sensors](./README_figures/MultiGW_AddGateway.png)

   If your PC does not have the Forcebit network route yet, a `Gateway Network Route Missing` warning appears when you press `Add Gateway`. Go back to the Main Menu, add the route on the `Settings` page and connect again, see [Preparing your PC](#preparing-your-pc-one-time-only). The script named in the warning does the same.

   ![Gateway Network Route Missing warning asking to press Add next to Network Route on the Settings page](./README_figures/MultiGW_RouteMissing.png)


5. If you plan to use the sensor and gateway configuration later on, you can save the configuration by specifying the name and pressing the `Save` button. To a load a saved configuration, you can press the `Load` button and select the configuration. This will automatically select the gateway and sensors and connects to them.
With two gateways, `Save` and `Load` store and load the gateway and sensors of the selected gateway page.

6. After you are connected to the gateway and sensors, you can press the `Next` button to proceed to the `Settings` tab. 

7. In the settings tab, you can configure the measurement settings for each sensor. 
Each sensor has a dedicated box. You can select frequency, acceleration range and signal power for each sensor.
You can select signals to be sampled by checking the checkboxes of the desired signals.
The `Frequency` drop-down only offers the rates that the sensor can deliver with the ticked signals:

| Sensor and ticked signals | Highest rate offered |
|---|---|
| Accbit | 8 kHz |
| Telbit with `V1`–`V5` or `Temp` ticked | 4 kHz |
| Telbit or Forcebit with `Angle`, `Vel` or `Acc` ticked | 8 kHz |

When you tick a signal that lowers the limit, the frequency is lowered with it, and the higher rates come back when you untick it.
A saved setting of 16 kHz for an Accbit is loaded as 8 kHz.
Moreover, you can also set the folder where the measurement results are saved on the bottom left.

`Signal Power` sets the transmit power of the sensor. Higher values give a more robust link but drain the battery faster. If you also use the BAT files or your own scripts, the equivalent `txPower` values are:

| Signal Power | txPower |
|---|---|
| Minimum | -16 dB |
| Low | -8 dB |
| Medium | 0 dB (default) |
| High | 8 dB |

<!-- ![Settings tab with one configuration box per sensor for frequency, range, signal power and signal selection, and the data folder at the bottom left](./README_figures/MeasurementSettings.png) -->

![Settings tab with one configuration box per sensor for frequency, range, signal power and signal selection, and the data folder at the bottom left](./README_figures/MeasurementSettingsPrimary.png)

   With two gateways, the gateway buttons at the top switch between the settings of the sensors of each gateway, and the label at the top shows which gateway is selected. Set the sensors of the primary gateway, select the secondary gateway and set its sensors.

![Settings tab with one configuration box per sensor for frequency, range, signal power and signal selection, and the data folder at the bottom left](./README_figures/MeasurementSettingsSecondary.png)

8. For Accbit and Telbit, if you want to measure the acceleration directly from the sensor, you can press the `show more` button to check the acceleration signals. ADC signals can be filtered with a low-pass 4th order Butterworth filter for Telbit. You can set the cut-off frequency in Hz from the dialog that pops-up with `show more` button.
The same dialog also carries the `Smoothing` setting of that sensor, so you can change the smoothing of the rotational signals (`Angle`, `Vel` and `Acc`) without calibrating the sensor again, see [1.2 Calibration](#12-calibration). It is recommended to reduce the smoothing if critical dynamics are too much attenuated.  

![The show more dialogs: acceleration checkboxes and the Smoothing setting for an Accbit, and the same plus the filter cut-off frequencies for a Telbit](./README_figures/MoreSignals.png)

The filter cut-off frequencies are stored in the sensor file of that sensor, see [One file per sensor](#data-processing-and-storage-on-the-gateway).

   <a id="thermobit-settings"></a>
   **Thermobit settings.** The box of a Thermobit differs from the other sensors:
   * **Signals:** tick the thermocouples you want to measure, `Temp1` to `Temp6`. None is ticked by default. `Tempcold`, the cold-junction temperature, is always measured, so it has no checkbox.
   * **Frequency:** the sampling rate per thermocouple, from 8 Hz to 1024 Hz (default 128 Hz).
   * **Gain:** the electronic gain of the thermocouple inputs, from 1 to 128, in place of the acceleration range of the other sensors. A higher gain gives a finer resolution but a smaller temperature range. The gain is preset from the sensor file, and the temperature tables in the sensor file are made for that gain. Keep it unless we advise you otherwise.
   * There is no `show more` button: a Thermobit has no acceleration signals and no filters.

![Thermobit box in the Settings tab with the Temp1 to Temp6 checkboxes, the Frequency, the Gain and the Signal Power](./README_figures/ThermobitSettings.png)

   The Thermobit converts each thermocouple to °C with the temperature tables in its sensor file and compensates it with the cold-junction temperature.
   If the sensor file of a ticked thermocouple has no temperature table, a `Sensor warning` appears when you go to the `Measure` tab: that channel then shows raw ADC codes instead of °C, or is not compensated with the cold-junction temperature. [Contact us](https://www.forcebit.eu/contact) for the sensor file with the tables of your Thermobit.

![Sensor warning that the temperature tables of a Thermobit are missing in its sensor file, listing the affected channels](./README_figures/ThermobitTableWarning.png)
 
9. After setting the measurement settings, you can proceed to the `Measure` tab by pressing the `Next` button. GUI will set the sensor settings while proceeding to the `Measure` tab. This may take a while if you have many sensors connected.
The GUI also sends the sensor file of every sensor to its gateway at this point.
The settings that are applied to the connected sensors are stored in `sensor_settings.txt` file in the `[installation_path]\temp` folder to be remembered for the next measurement.

10. In the `Measure` tab, you can set the measurement duration (as hours, minutes and seconds) at the bottom left and name the measurement run on the top right to access the results in the data folder. 
If you want to display specific signals on the plots, you can tick the desired signals in the `Signals to plot` panel on the left. With more than one plot, first choose the plot with the `Plot` buttons (`1`, `2`, `3`) above the panel.
The other controls of this tab are:
   * **Number of plots:** how many plots are shown, from 1 to 3. Each plot has its own signal selection.
   * **Time Window:** how many seconds of data the live plots show at a time.

   The y-axis of a plot is labeled with the unit of the selected signals, e.g. `Acceleration [g]`. When the selected signals have different units, the y-axis has no label.

   For load sensors you can null the signals from this tab with the `Nulling` button, see [1.3 Nulling](#13-nulling).
   How the results are stored is set with the `Advanced` button in the `Settings` tab, see [1.4 Advanced Settings](#14-advanced-settings).

![Measure tab before a run, with the signal selection panel, Number of Plots, Run Name, Duration and Time Window](./README_figures/MeasurementTab_v2.png)

11. After you are set (or you are OK with default values), you can start the measurement by pressing the `Start` button.
If the run does not fit in the free storage of a gateway, a `Gateway storage` warning appears first, see [Storage](#data-processing-and-storage-on-the-gateway).
After pressing the `Start` button, the green `Start` button turns to a red `Stop` button.
The live plots will be shown during the measurement if you selected any signals to display.
You can prematurely stop the measurement by pressing the `Stop` button.
Otherwise, the measurement stops automatically after the specified duration. 
With two gateways, both gateways start and stop together, and the sensors of both gateways appear in the same live plots.

![Measure tab during a run, with live velocity and acceleration plots of the Accbit, and the Stop streaming and Stop buttons](./README_figures/DuringMeasurement_v2.png)
The temperatures of a Thermobit (`Temp1` to `Temp6` and `Tempcold`) are plotted in °C.

If you ticked `Logging` in the [Advanced Settings](#14-advanced-settings), a `Stop streaming` button is also shown during the run, see [1.5 Measuring without the PC](#15-measuring-without-the-pc-stop-streaming).

12. When the measurement is completed, the gateway time-synchronizes the results and updates the angle, velocity and acceleration with the smoothing filter, see [Data processing and storage on the gateway](#data-processing-and-storage-on-the-gateway).
This may take several seconds depending on the number of sensors used and the measurement duration. The console window reports each sensor that is time synced and updated.
Your PC then downloads the finished results, the measurement results (`.h5` and/or `.csv` files, see [1.4 Advanced Settings](#14-advanced-settings)) and the plots are updated, and the status bar shows `Time synchronization completed.`
The red `Stop` button turns back to the green `Start` button. The sensors stay connected and are ready for another measurement.
You can start another measurement by pressing the `Start` button again.

![Measure tab after a run, with the status line reading Measurement completed. Time synching ..., the greyed-out Stop streaming button and the Start button](./README_figures/TimeSynching_v2.png)

   <a id="reading-the-results-of-a-multiple-gateway-run"></a>
   **Results of a two-gateway run.** The results of all sensors of both gateways are written to the same measurement folder, one file per sensor.
   All files share an absolute time base: the `unixtime` dataset in `.h5` files (next to the usual `time` dataset) and the `UNIXtime` column in `.csv` files (the last column).
   The usual `time` column of all sensors starts at the start of the sensor that started last, so it can be used to line up the sensors of both gateways. This holds for a streamed run and for a run copied from the [Retrieval](#16-retrieval) page.
   `unixtime` / `UNIXtime` is the absolute UTC time in seconds (UNIX time), common to both gateways. Use it whenever you compare or merge the data of sensors on different gateways.

   The figure below shows the time synchronized result of such a run. Two Dots were mounted side by side and excited by the same vibration: `Dot500016` connected to `Gateway00016` and `Dot500017` connected to `Gateway00017`. The two curves lie on top of each other, although the sensors were measured by different gateways.

   ![Az of Dot500016 on Gateway00016 and Dot500017 on Gateway00017 after time synchronization, zoomed in on 0.3 s: the two curves lie on top of each other](./README_figures/TimeSyncedDots.png)

   After a run, each plot has a toolbar on its left with which you can zoom in, pan and save the displayed figure as an image file.
   This works in both the Measurement and the Calibration Window. The toolbar is hidden during a run and appears when the plots are updated with the finished results.
   It is independent of the `Save figures after measurement` option, which stores all plots automatically after every run, see [1.4 Advanced Settings](#14-advanced-settings).

13. If you want to change the measurement settings, you can go back to the `Settings` tab by pressing the `Previous` button. If you want to change the connected sensors, you can go back to the `Connect` tab by pressing the `Previous` button twice.

14. If you are done with your measurements, you can close the Measurement Window with pressing the `X` button on the top right. Then it will ask you 3 options, 1. Go to Main Menu, 2. Exit and 3. Cancel. If you want to exit the software, you can press the `Exit` button. You are then asked `Do you want to disconnect the sensors before exiting?`:
   * `Yes` disconnects the sensors and the gateway and closes the software.
   * `No` (default) closes the software and keeps the sensors connected to the gateway, for example when a gateway should keep logging after you close the GUI. The gateway disconnects them itself after 1 hour without a measurement, see [Idle sensors are disconnected after 1 hour](#idle-disconnect).
   * `Cancel` keeps the software open.

   If a gateway is still measuring, for example after [Stop streaming](#15-measuring-without-the-pc-stop-streaming), its sensors always stay connected and you are not asked.
   If you want to do a calibration, you can press the `Main Menu` button. This will disconnect the sensors and gateway and bring you to the main menu.

   You can also press the `Menu` button of the page. It asks `Return to the Main Menu? The sensors will be disconnected.`, or, during a run, `A measurement is running. Return to the Main Menu and stop it?`. Press `Yes` to disconnect the sensors and the gateway and return to the Main Menu, or `Cancel` to stay on the page.
With two gateways, the sensors and both gateways are disconnected in the correct order. Wait until the software reports that everything is disconnected before you power the gateways off.

![Exit or Return dialog asking whether to go back to the Main Menu or quit, with Main Menu, Exit and Cancel buttons](./README_figures/exit_return.jpg)

**If a gateway or sensor disconnects:**

* If your PC loses the Wi-Fi connection to the gateway during a run, the gateway keeps measuring and recording the run. With two gateways, your PC also loses the secondary gateway, because it reaches it through the primary one, but both gateways keep measuring. Retrieve the run from the [Retrieval](#16-retrieval) page after it has ended; with two gateways, the primary gateway connects the secondary gateway there by itself and both parts are retrieved together, see [Two-gateway runs](#retrieving-two-gateway-runs).
* If the secondary gateway loses its connection during a run, the primary gateway and its sensors continue the measurement.
* If a sensor disconnects while you are connecting or preparing a run, the GUI returns to the `Connect` tab of that sensor's gateway. If it was a sensor of the primary gateway, the secondary gateway is removed too, so that you can reconnect both in order.
* If a sensor disconnects during a run, the other sensors keep measuring and are time-synchronized as usual. The data of the disconnected sensor up to the disconnection is kept. If it is too corrupted to be time-synchronized, its file is kept without UTC time.

<a id="measuring-with-multiple-gateways"></a>
**Measuring with two gateways.**
One gateway carries at most 6 sensors and 48 kHz of aggregated sampling rate, see [General info](#general-info).
When your test needs more sensors than that, or the sensors are spread too far apart for one gateway to reach all of them, you can link two gateways and run them as one measurement.
The gateways are connected to each other with an Ethernet cable and keep their clocks aligned over that cable with PTP (Precision Time Protocol, IEEE 1588), so the data of a sensor on one gateway can be compared sample by sample with the data of a sensor on the other gateway.

![A two-gateway measurement: the PC connected over Wi-Fi to the primary gateway (PTP master), an Ethernet cable carrying the PTP clock sync to the secondary gateway (PTP slave), and up to 6 sensors connected over Bluetooth to each gateway](./README_figures/MultiGW_Overview.png)

<a id="gateway-roles"></a>
*Gateway roles.* The roles are set at the factory: one gateway is the **master**, the other the **slave**. Your PC connects over Wi-Fi to the master gateway, the **primary** gateway; the slave gateway is added as the **secondary** gateway and reached through the master over the Ethernet cable. The GUI shows the role behind the name of a connected gateway, e.g. `Gateway00016 (Master)`.
The slave gateway can also be used on its own: connect your PC to its Wi-Fi and measure as with a single gateway. The `Add Gateway` and `Remove Gateway` buttons are then hidden.

*Setting up the gateways.* Connect the two gateways to each other with an Ethernet cable (Cat 5e or better) and power each from its own 5V/15W/3A power source. The order in which you power them on does not matter: the gateways align their clocks between themselves. Then connect your PC to the Wi-Fi of the master gateway, `forcebit[ID]-gw`. The gateway files of both gateways have to be in `[installation_path]\SensorAndGatewayFiles`.

![Multiple Gateway Ethernet and Power Cabling](./README_figures/MultiGW_Cabling.jpg)

<a id="preparing-your-pc-one-time-only"></a>
*Preparing your PC (one time only).* Your PC talks to the secondary gateway through the primary gateway, and for this Windows needs one additional network route. It has to be installed once per PC and stays in place afterwards, also after a restart:

1. In the Main Menu, choose `Settings`, see [1.8 Settings](#18-settings-gateway-and-network). If you use an external Wi-Fi adapter, plug it in and connect it first.
2. Press `Add` next to `Network Route` and confirm the Windows security prompt.
3. The status line reports for which Wi-Fi adapters the route was added.

If you skip this step, the GUI warns you with `Gateway Network Route Missing` when you press `Add Gateway`; you can continue, but the secondary gateway will most likely fail to connect. On the Retrieval page, the status bar asks you to add the network route on the `Settings` page when the secondary gateway cannot be reached.
To undo the change, for example before returning a laptop, press `Remove` next to `Network Route`.
The route is only needed for the secondary gateway; measuring with a single gateway works without it.

*Limits and rules.*

* Each gateway keeps its own budget: max. 6 sensors and max. 48 kHz aggregated sampling rate per gateway.
* A sensor belongs to exactly one gateway. Decide before the measurement which sensor is connected to which gateway.
* The sensors of the primary gateway have to be connected before the secondary gateway is added, and the secondary gateway is always removed before the primary gateway.
* Both gateways have to stay powered and cabled for the whole measurement. If the Ethernet link drops, the common time base is lost.
* Calibration and nulling always use a single sensor on a single gateway, see [1.2 Calibration](#12-calibration) and [1.3 Nulling](#13-nulling).

### 1.2 Calibration

The calibration is required after mounting the Accbit or Telbit to a shaft.
Every time you re-mount the sensor, or move it to another shaft, you have to calibrate it again.
The steps for calibration are similar to the measurement until the `Calibrate` Tab (steps 1-9). The differences are explained below:

* You can select only one Accbit or Telbit for calibration at a time.
* A Thermobits are calibrated in-house, so it is not listed when you scan in the Calibration Window.
* The Calibration Window always uses a single figure.
* In the `Settings` tab, you can only set frequency, acceleration range, signal power and `Smoothing`. The signals to be measured are fixed for calibration: the four channels `C1` to `C4` of the sensor.
* It is advised to set the frequency and acceleration range as high as possible (8kHz and 16g) for better calibration results.
* How the calibration results are stored is set with the `Advanced` button in the `Settings` tab, next to the data folder, see [1.4 Advanced Settings](#14-advanced-settings).

**Smoothing.** `Smoothing` determines how strongly the rotational signals (`Angle`, `Vel` and `Acc`) are smoothed when you measure with the calibrated sensor afterwards. The default is `Balanced`, which is suitable for most shafts.

| Setting | Choose it when |
|---|---|
| `High` | If you are interested in low frequency dynamics of the acceleration signal. |
| `Balanced` (default) | Normal operation. |
| `Moderate`, `Light` | When you want a compromise between capturing the high frequency and attenuating the noise. |
| `Minimal`, `Absent` | You measure fast speed changes, shocks or start-ups and the signals have to follow them as closely as possible. Select this choice for order tracking and eigenfrequency analysis. |

The selected level is stored together with the calibration, so it is applied automatically in your next measurement.
You can change it afterwards without calibrating again: in the Measurement Window, press `show more` for that sensor in the `Settings` tab and select another level.

![The sensor box in the Settings tab of the Calibration Window, showing the Smoothing drop-down below Signal Power](./README_figures/SmoothingSetting.png)

1. In the `Calibrate` tab, you can set the calibration duration at the bottom left.
Longer calibration durations generally produce more accurate results.
However, the calibration duration should be at least 3-5 min for a good calibration.
You can name the calibration run on the top right to access the results in the data folder.

![Calibrate tab with the C1 to C4 signals selected and the Calibrate button still disabled before the run](./README_figures/CalibrationTab.png)

2. When you are ready, you can start the calibration by pressing the `Start` button.
After pressing the `Start` button, the green `Start` button turns to a red `Stop` button.
The live plots will be shown during the calibration with the calibration variables (accelerations). 
It is important to rotate the shaft in the speed range that you want to measure.
The best calibration procedure is to increase the speed step by step until the maximum speed and then decrease it step by step to median.
It is also  good practice to have high accelerations at low speeds to distinguish the accelerations from the speed components and noise.

![A completed calibration run, with the four C1 to C4 acceleration traces plotted against time](./README_figures/CalibrationExample.png)

3. After the calibration measurement is completed, you can press the `Calibrate` button to perform the calibration.
This may take several seconds depending on the measurement duration.
After the calibration, both the `C1` to `C4` channels recorded during the run (in `calibrationPeripheral[nr]_[date/time].h5` or `.csv` file) and the calibration results (in `Peripheral[nr]_[date/time].h5` or `.csv` file) are saved in the selected data folder.
If you selected `CSV (.csv)` in the `Advanced Settings`, the recorded channels are exported to CSV directly after the run, so they are already on disk while the calibration is still being computed.

When the calibration is finished, the signals that are ticked on the signal selection panel on the left are drawn together in one plot. If no signal is ticked, `Vel` is ticked for you, so you can judge the result right away without selecting it yourself.
You can tick and untick any of `C1` to `C4`, `Angle`, `Vel` and `Acc` to compare them in the same plot. The y-axis shows their unit, or no label when they have different units.
Now, you can use the calibrated sensor for measurements.
If you start a measurement with `Angle`, `Vel` or `Acc` selected for a sensor that has not been calibrated yet, the software stops the run and asks you to calibrate first, see the [FAQs](#calibration-and-nulling).

4. If the calibration could not determine reliable calibration constants, you are notified with an `Unsuccessful calibration` message.
The status bar then shows `Calibration failed.` in red, and it stays red until you press `Calibrate` or `Start` again.

![Unsuccessful calibration dialog reading Calibration results are off. Please send an email to info@forcebit.eu for an explanation.](./README_figures/CalibrationFailed.png)

The calibration constants and the smoothing level are stored in the sensor file in `[installation_path]\SensorAndGatewayFiles`, e.g. `Accbit400001.txt`, so you can send it along with the data for further analysis or support.
They are also written into every result file of that sensor.

### 1.3 Nulling 

Our load sensors (Telbit and Forcebit) can be nulled to remove any offset in the strain and temperature measurements.
Along with the nulling, the user can also determine the sensitivity of the sensor by changing the gains of strain and temperature channels.
The steps for nulling are similar to the measurement until the `Measure` Tab (steps 1-9). 
Nulling is done at the Measurement Window in `Measure` tab.
Note that nulling requires at least one completed measurement: the dialog takes the last recorded sample as the reference value it has to compensate.
If no result file is available yet, it reports `No Result File` and asks you to run a measurement first.
The differences are explained below:

* You can select only one Telbit or Forcebit for nulling at a time.
* A Thermobit cannot be nulled: its temperatures are set by the gain and the temperature tables in its sensor file, see [Thermobit settings](#thermobit-settings).

1. When there is only one Telbit or Forcebit connected, the `Nulling` button is enabled.

![Measure tab with a single Telbit connected and the Nulling button highlighted](./README_figures/NullingButton.png)

2. When the Nulling button is pressed, a dialog pops up. 
In the dialog, you can see two categories: electronic and numerical gains and offsets. 
The user should start setting electronic gains and offsets by setting the analog-digital-converter (ADC) values.

Electronic gains and offsets are the values that are set on the hardware side of the sensor.
   * The current ADC values of strain and temperature channels are displayed in the dialog. 
   * ADC gains scales an input signal's voltage to match the optimal measuring range of the converter. They can be selected between 1-5 integer values where 1 is the most sensitive and lowest range and 5 is the least sensitive, highest range. The default ADC gain value is 5, which is where the voltage is scaled between 0.6-3.0V.
   * ADC offsets are the values to be subtracted from the raw measurements on the hardware side. The default value is 2048 which is the midpoint of the ADC range, 12-bit. The user can set the ADC offsets between 0-4095 integer values.

Numerical gains and offsets are the values that are set on the software side of the sensor.
   * The gains are the multipliers for the raw measurements that defines the sensitivity of a channel. The default value for the gains is 1.
   * The offsets are determined at the end to correct any remaining measurement errors after applying the gains. The user can set the reference value for the signal and the offset is calculated automatically by the software. The default value for the offsets is 0. 

![Nulling dialog showing, per channel, the electronic ADC gain and offset and the numerical gain and reference value](./README_figures/NullingDialog.png)

**Note:** When an ADC gain or offset is modified for a specific channel, the numerical gain and offset values are automatically reset to 1 and 0, respectively, for that channel.

3. You can do the nulling by selecting the values and pressing `OK` button in the ADC dialog during and in-between measurements. You can see that the nulling is successful by checking the live plots and seeing the `New ADC values set.` message on the status label.
The electronic and numerical gains and offsets are stored in the sensor file of that sensor and sent to the gateway straight away, so they are also used by the BAT files and your own scripts.

![Live plot after nulling, with the V2 trace stepping from about 2048 down to the reference value 1000](./README_figures/NullingResult.png)

* It is advised to bring the channel into range with the ADC gains and offsets first, and to determine the numerical gains and offsets afterwards. Changing an ADC gain or offset resets that channel's numerical gain to 1 and its offset to 0, so any numerical values determined beforehand are lost.
* It is advised to choose a suitable time window, for example 5s, to see the effect of the changes in the plots if you do a live nulling.

**Example.** In the dialog above, `1000` is written in the `Ref Value` field of channel V2. This tells the software that V2 should read 1000 from now on. After pressing `OK`, the V2 trace in the live plot steps from about 2048 down to 1000, as shown in the figure above. 

### 1.4 Advanced Settings

In the `Settings` tab, you can press the `Advanced` button to open the `Advanced Settings` dialog and configure how the measurement results are stored.

![Settings tab with the Advanced button highlighted at the bottom right](./README_figures/AdvancedSettingsButton.png)

* **Save results automatically:** When checked (default), the measurement results are kept on disk automatically once a run completes. When unchecked, you are asked `Do you want to save the measurement results?` after each measurement. Answering `No` deletes the measurement folder; answering `Yes` keeps it.
* **Save figures after measurement:** When checked, a `.png` snapshot (200 dpi) of each plot is saved to the measurement folder after the run completes, named `[run_name]_figure_[n].png`. Unchecked by default.
* **Output Format:** Choose whether the results are stored as `HDF5 (.h5)` (checked by default), `CSV (.csv)` (unchecked by default), or both. If you only select `.csv`, the `.h5` files created during the measurement are automatically removed afterwards. If neither format is selected and `Save results automatically` is checked, you get a warning when closing the dialog, since the measurement data will not be saved to disk.
* **Telbit / Forcebit Data - Store raw ADC data (12-bit, unscaled):** This option is only shown when a Telbit or Forcebit sensor is connected. When checked, the V1–V5 and temperature channels are stored as the raw, unscaled 12-bit ADC counts instead of being converted with the gain and offset values. Unchecked by default.
* **Logging - Show 'Stop streaming':** When checked, a `Stop streaming` button is shown in the `Measure` tab during a run. With it you can disconnect your PC while the gateway keeps measuring and recording, see [1.5 Measuring without the PC](#15-measuring-without-the-pc-stop-streaming). Unchecked by default.

When `CSV (.csv)` is selected, two more options appear:

* **Delimiter:** `Semicolon ( ; )` (default) or `Comma ( , )`. Choose the one your Excel expects.
* **Decimal separator:** `system` (default, follows your Windows setting), `dot` or `comma`. A comma cannot be used as delimiter and as decimal separator at the same time, so that combination is disabled.

![Advanced Settings dialog with CSV selected, showing the delimiter and decimal separator options, and the Logging option ticked](./README_figures/AdvancedSettingsDialog_v2.png)

**In the Calibration Window.** The same `Advanced` button is available in the `Settings` tab of the Calibration Window, with two differences:

* **Save measurement figures after the run:** the same option as above, applied to the calibration run itself. It saves the `C1` to `C4` plots that were recorded during the run.
* **Save state figures after calibration:** writes one extra `[run_name]_states.png` containing the calibrated angle, velocity and acceleration. This figure is always written after a successful calibration, whether or not you displayed those signals in the plots.

The raw ADC option is not offered for a calibration run, because a calibration records the `C1` to `C4` channels only.
The `Logging` option is not offered either, because a calibration needs the PC for the whole run.

These settings are saved in `[installation_path]\temp\sensor_settings.txt` and are remembered for your next measurement.

### 1.5 Measuring without the PC (Stop streaming)

For long measurements you do not have to keep your PC connected: you can start the run, disconnect your PC, and retrieve the results later.

1. In the `Settings` tab, press `Advanced` and tick `Logging - Show 'Stop streaming'`, see [1.4 Advanced Settings](#14-advanced-settings).
2. Start the measurement in the `Measure` tab as usual.
3. Press `Stop streaming`. A dialog asks you to confirm and tells you until when the gateway keeps measuring.
4. After you confirm, the live stream ends and you return to the Main Menu. The gateway keeps measuring and recording the run, and the sensors stay connected to it. The data received on your PC so far is deleted, because the complete run is on the gateway.
5. When the run has ended, the gateway time-synchronizes and post-processes the results as usual and stores them under the same run name. Retrieve them from the [Retrieval](#16-retrieval) page.

![Stop streaming confirmation telling that the gateway keeps measuring and logging the run until about 14:30](./README_figures/StopStreaming.png)

If you connect to the gateway again while the run is still going on, the GUI tells you until when the run continues, and you can stop it prematurely, see [If the gateway is still measuring](#11-measurement).

### 1.6 Retrieval

Every run is stored on the gateway, see [Data processing and storage on the gateway](#data-processing-and-storage-on-the-gateway).
With the `Retrieval` page you can copy any stored run to your PC at any time after the measurement, and delete runs you no longer need.

1. In the Main Menu, choose `Retrieval`.
2. The gateway is connected automatically, as in the Measurement Window. Otherwise, drop its gateway file on the `Drop Gateway File Here` area. When the status bar shows `Gateway connected. Press Load Results.`, you can continue.
3. Press `Load Results`. The runs stored on the gateway are listed with their run name, date and time, size, sensors and gateways, the newest first, and the status bar shows how many runs the gateway holds.
The bar above the list shows how much of the storage that the gateway keeps for runs is used, e.g. `Gateway storage: 1.5 GB of 10.0 GB used (8.5 GB free for new runs)`.

![Retrieval page with Gateway00016 connected: the storage bar, the list of stored runs with their date, size, sensors and gateways, and the Data Folder, Delete and Retrieve buttons](./README_figures/Retrieval.png)

4. Select the runs you want to copy by pressing `Select` next to them; the button turns green and reads `Selected`. Press it again to deselect the run. Choose the `Data Folder` the runs are copied to (default `[installation_path]\data`).
5. Press `Retrieve`. A progress bar appears below the list, and the status bar shows which run is copied from which gateway to which folder. When it is done, the status bar shows how many runs were retrieved and where. If a folder with the same run name already exists, the copy gets a `_1`, `_2`, ... suffix.
A retrieved run is processed the same way as the results of a live measurement:
   * the `time` column of every sensor starts at the common start of the run, so the sensors (also of both gateways) line up,
   * the output format of the [Advanced Settings](#14-advanced-settings) is applied: CSV files are written if you selected `CSV (.csv)`, and the `.h5` files are removed if you did not select `HDF5 (.h5)`. The `.h5` files are always kept when a CSV file could not be written.

   If a retrieved run has a problem, for example a missing part of a two-gateway run or a sensor file without UTC time, a `Some retrieved runs have a problem` message lists it after the copy.
6. To make space, select the runs and press `Delete`, and confirm the question. The runs are deleted from the gateway permanently, so retrieve them first if you still need them.

<a id="retrieving-two-gateway-runs"></a>
**Two-gateway runs.** Each gateway stores the results of its own sensors under the same run name. The Retrieval page puts the two parts back together for you:

1. Connect the primary gateway as in steps 1 and 2.
2. When the primary gateway is a PTP master, it looks for the secondary gateway on its Ethernet cable by itself, and the status bar shows `Gateway connected. Looking for a secondary gateway on its Ethernet...`. You do not have to press a button or change the Wi-Fi of your PC.
   * When the secondary gateway is connected, the status bar shows `Secondary Gateway[nr] connected. Press Load Results: ...`.
   * When there is no secondary gateway on the Ethernet cable, the status bar shows `Gateway connected. Press Load Results.` and only the primary gateway is used.
   * When the secondary gateway is found but cannot be connected, the status bar tells you so in red, and only the primary gateway's part of the runs can be retrieved. If your PC does not have the Forcebit network route yet, the message asks you to press `Add` next to `Network Route` on the `Settings` page, see [Preparing your PC](#preparing-your-pc-one-time-only). After fixing the problem, connect the primary gateway again.
3. Press `Load Results` on the primary gateway's page. The `Gateways` column shows which gateways hold a part of each run, and the `Sensors` column lists the sensors of both gateways.
In the example below, `dots_cantilever` was measured with `Dot500016` on `Gateway 100016` and `Dot500017` on `Gateway 100017`, and is selected.

![Retrieval page with Gateway00016 and Gateway00017 connected: the two-gateway run dots_cantilever lists both Dots and both gateways and is selected](./README_figures/RetrievalTwoGateways.png)

4. Select the runs and press `Retrieve`. The parts of both gateways are copied into one run folder, so you get the same folder as after a live two-gateway measurement. While the run is copied, the buttons are greyed out and the progress bar shows how far it is.

![Retrieval in progress: the buttons are greyed out, the progress bar stands at 45 percent and the status bar reads Retrieving dots_cantilever (1/1)](./README_figures/RetrievingMeasurement.png)

5. `Delete` on the primary gateway's page deletes the selected runs from both gateways. The question names the gateways the runs are deleted from; press `Yes` to delete them or `No` to keep them.

![Delete Runs question asking to delete 1 run from Gateway 100016 and Gateway 100017, with Yes and No buttons](./README_figures/DeletingMeasurement.png)

The secondary gateway's own page lists the runs stored on that gateway, and retrieves and deletes them from that gateway only.

**Notes:**

* Only runs that have ended are listed. While a gateway is still measuring, the status bar tells you until when, and you can load the results again afterwards.
* Only runs whose sensors are all time-synchronized are listed.
* The two parts of a run are matched by their run name and start time. If the secondary gateway is still measuring or does not answer, only the primary gateway's part is listed.
* A retrieved run folder contains the result files of every sensor and the `measurement.log` of the run. For a two-gateway run, each gateway's log is kept as `measurement_Gateway_[nr].log`.

### 1.7 Analysis

With the `Analysis` page you can look at the results of finished runs on your PC and compare runs with each other in one plot.
It only reads files, so it needs no gateway and no sensors.

1. In the Main Menu, choose `Analysis`.
2. Press `Open Files` to open one or more measurement files (`.h5` or `.csv`), or `Open Run Folders` to open whole run folders with all their sensor files. In the folder dialog you can select several folders with `Ctrl` or `Shift`. Both dialogs start in `[installation_path]\data`.
3. The `Signals to plot` list on the left groups the signals by run and by sensor. Press the name of a run to fold or unfold its sensors.
4. Tick the signals you want to see. All ticked signals are drawn in the same plot, and the color next to a signal shows the color of its curve. When you open several runs, the legend names the run and the sensor of each curve.
   * When you open the first file, its first 3 signals are ticked.
   * When you open more runs, the same kinds of signals are ticked in them, e.g. `Az` of a Dot, so you can compare the runs straight away.
5. Opening more files or folders adds them to what is shown. Opening a file that is already shown loads it again.
6. Press `Remove` next to a run to take it out of the plot, or `Clear all` to start over.

The status bar shows how many runs, sensor recordings and signals are shown, and names the files that could not be opened.
The x-axis is the `time` column of each file. Only result files written by this software can be opened.
The y-axis shows the unit of the ticked signals, or no label when they have different units.
Very long recordings are drawn with their peaks preserved, so the plot stays fast.
Like the live plots, the plot has a toolbar with which you can zoom in, pan and save the figure as an image file.

### 1.8 Settings (Gateway and Network)

The `Settings` page (`Gateway & Network`) collects the tools for your gateway and for the network of your PC.
It is not part of a measurement: the settings of the sensors are in the `Settings` tab of the Measurement and Calibration Windows.

1. Connect your PC to the `forcebit[ID]-gw` Wi-Fi of your gateway.
2. In the Main Menu, choose `Settings`. The software looks for the gateway file that belongs to the connected gateway in `[installation_path]\SensorAndGatewayFiles` and shows its name above the buttons, e.g. `Gateway00016`.
3. Press the button of the action you need. One action runs at a time.

![Settings page with the actions Connectivity Test, Update Gateway, Migrate Gateway, Network Route and Wi-Fi Power Management on the left and the Output box on the right](./README_figures/SettingsWindow.png)

| Action | Button | What it does |
|---|---|---|
| Connectivity Test | `Run test` | Measures the latency and the signal strength to the gateway for 15 seconds, see [Connectivity Test](#connectivity-test) |
| Update Gateway | `Update` | Installs the gateway software of this package on the gateway and confirms the installed version, see [Updating the gateway software](#updating-the-gateway-software) |
| Migrate Gateway | `Migrate` | Upgrades a gateway delivered before version 2.0.0, see [Upgrading an older gateway to version 2](#upgrading-an-older-gateway-to-version-2) |
| Network Route | `Add` / `Remove` | Adds or removes the network route that your PC needs for a secondary gateway, see [Preparing your PC](#preparing-your-pc-one-time-only) |
| Wi-Fi Power Management | `Apply` / `Restore` | Sets the Wi-Fi adapter to maximum performance, or puts your original Windows settings back, see [Wi-Fi power fix](#wifi-power-fix) |

* The `Output` box shows the progress of the action. The line below it shows the result, in red when the action failed.
* `Cancel` stops a running connectivity test, update or migration. A migration cannot be cancelled anymore once the installation on the gateway has started.
* `Network Route` and `Wi-Fi Power Management` change Windows settings, so Windows asks for permission first. If you refuse, nothing is changed. They need no gateway.
* When `No matching gateway file` is shown, `Run test` and `Update` are disabled. Check that your PC is on the gateway Wi-Fi and that the gateway file is in `[installation_path]\SensorAndGatewayFiles`, then go back with `Menu` and open the page again.

## 2. How to run a measurement with BAT files

### 2.1 Measurement

Using the BAT file is a quick way to perform a measurement without using the GUI and without writing a script: you select the sensors and the measurement settings in two text files and double-click `clickRun.bat`.

1. Turn on your gateway by plugging it into a power source.
2. Check out the number written on your gateway, e.g. `GATEWAY 100007`. Then, 7 is the ID of your gateway.
3. Connect to `forcebit[ID]-gw` Wi-Fi, in this case `forcebit7-gw`.
4. Go to the directory that `ForcebitSW` is installed.
5. Select the gateway that you will host and the sensors that you use for measurement in `gateway_and_sensor_selection.txt`. The user can find the sensor and gateway file in `[installation_path]\SensorAndGatewayFiles`. **Select maximum 6 sensors per gateway.** Just select the file names (without the extension) like in the example below:

```
Gateway00001
Dot500001
Accbit400005 
Telbit300009 
Dot500002 001
```

* `Gateway00001` represents the server to be selected. 
* `Dot500001` selects the Dot sensor with sensor number 500001. 
* `Dot510098` selects the Dot with gyroscope with sensor number 510098.
* `Accbit400005` selects the Accbit sensor with sensor number 400005.
* `Telbit300009` selects the Telbit sensor with sensor number 300009.
* `Forcebit200009` selects the Forcebit sensor with sensor number 200009.
* `Thermobit600001` selects the Thermobit sensor with sensor number 600001.
* `Dot500002 001` line selects the dot sensor with sensor number 500002 but only measures acceleration in z-direction (Az).
If no number is indicated the signals will be selected as default.

Here is the syntax for signal selection for each sensor:

**Dot**

* 3 digits select the axes `Ax`, `Ay`, `Az` individually.
* Default: all three axes.

Examples:

* `Dot500002` : means Ax, Ay, Az are measured by default.
* `Dot500002 001` : means only Az is measured.
* `Dot500002 101` : means Ax and Az are measured.

**Dot with gyroscope (5100xx)**

* The first 3 digits select the axes `Ax`, `Ay`, `Az`, as for the Dot.
* A second group of 3 digits selects the gyroscope axes `Gx`, `Gy`, `Gz`.
* Default: all three acceleration axes and no gyroscope axes.
* The gyroscope range is set with `GRange` in `measurement_settings.txt`, see below.

Examples:

* `Dot510098` : means Ax, Ay, Az are measured by default.
* `Dot510098 111 111` : means Ax, Ay, Az and Gx, Gy, Gz are measured.
* `Dot510098 000 001` : means only Gz is measured.

The live plot shows the gyroscope axes in deg/s in a separate plot below the accelerations.
At 16 kHz, at most 3 of the 6 axes can be selected; otherwise the program stops before the measurement with a message.
Only a Dot with gyroscope takes a second 3-digit group. For any other sensor, e.g. `Telbit300009 111 000`, the program stops with a message.

**Accbit**

* 12 digits select the accelerations `A1x, A1y, A1z, A2x, ... A4z`, e.g. `100100100100` selects the tangential acceleration `Ax` of all 4 accelerometers.
* 3 digits switch angle, velocity and acceleration on or off together. Write `000` to turn them off.
* Default: angle, velocity, acceleration.

Examples:

* `Accbit400005` : means angle, velocity, acceleration are measured by default.
* `Accbit400005 100100100100` : means the tangential acceleration `Ax` of all 4 accelerometers is measured along with angle, velocity, acceleration.
* `Accbit400005 000 100100100100` : means Ax for all 4 sensors are measured but no angle, velocity, acceleration.

**Telbit and Forcebit**

* 6 digits select the load and temperature channels `V1, V2, V3, V4, V5, Temp`.
* 12 digits select the accelerations `A1x, A1y, A1z, A2x, ... A4z`.
* 3 digits switch angle, velocity and acceleration on or off together. Write `000` to turn them off.
* Default: all load and temperature channels `V1, V2, V3, V4, V5, Temp`, as with `111111`. Angle, velocity and acceleration are measured only if you write the 3-digit group.

Examples:

* `Telbit300009` : means only ADC signals V1, V2, V3, V4, V5, Temp are measured by default.
* `Telbit300009 111111` : means only ADC signals V1, V2, V3, V4, V5, Temp are measured.
* `Telbit300009 111 111111` : measures all ADC signals together with angle, velocity and acceleration.
* `Telbit300009 000 100100100100` : means Ax for all 4 accelerometers are measured but no ADC signals, angle, velocity, acceleration.
* `Telbit300009 011000 100100100100` : means V2, V3 and Ax for all 4 accelerometers are measured but no angle, velocity, acceleration.
* `Telbit300009 111` : means that Telbit is used as an Accbit and only angle, velocity and acceleration are measured.
* `Forcebit200009 111111` : means only the load and temperature channels of the Forcebit are measured.

**Thermobit**

* 6 digits select the thermocouples `Temp1, Temp2, Temp3, Temp4, Temp5, Temp6`.
* `Tempcold` is always measured.
* Default: all six thermocouples.
* The gain is read from the sensor file, see [Thermobit settings](#thermobit-settings).
* If the sensor file has no temperature table for a selected thermocouple, the console shows a warning: that channel stores raw ADC codes instead of °C, or has no cold-junction correction.
* The Thermobit samples at 8 Hz to 1024 Hz. `frequency` in `measurement_settings.txt` applies to all sensors, so for a Thermobit it is rounded to the nearest of 8, 16, 32, 64, 128, 256, 512 and 1024 Hz. The console reports the rounded value.

Examples:

* `Thermobit600001` : means Temp1 to Temp6 and Tempcold are measured.
* `Thermobit600001 101001` : means Temp1, Temp3, Temp6 and Tempcold are measured.

The live plot shows all temperatures of a Thermobit in one plot in °C.
At low sampling rates with few thermocouples, e.g. 8 Hz or 16 Hz, the Thermobit sends its first data late. If no data has arrived after 100 s, the console shows a warning and the live plot of that Thermobit is not shown, but the measurement is not stopped. Choose 32 Hz or higher to see the live plot.

It is also possible to comment out some of the sensors during the sensor selection by adding `#` symbol at the beginning of the line. In the example below, the Dot500014 will not be used in the measurement.

```
Gateway00001
# Dot500014
Dot500015 001
```

**Two gateways.** Write the primary (master) gateway first, followed by its sensors, then the secondary (slave) gateway, followed by its sensors.
Every sensor belongs to the gateway written above it, and each gateway has its own limit of 6 sensors and 48 kHz:

```
Gateway00016
Dot500001
Telbit300009 111111
Gateway00017
Dot500002
Accbit400005
```

The program connects to the primary gateway and its sensors first, then adds the secondary gateway and connects its sensors.
Before the measurement starts, it waits until the clock of the secondary gateway is aligned with the primary gateway.
Your PC needs the Forcebit network route for this, see [Preparing your PC](#preparing-your-pc-one-time-only).

The filter cut-off frequencies and the ADC gains and offsets of the load sensors (Telbit and Forcebit) are read from their sensor files, see [One file per sensor](#data-processing-and-storage-on-the-gateway).
Set them once in the GUI (`show more` and [Nulling](#13-nulling)) and the BAT files use them too.

1. Set the measurement settings by editing `measurement_settings.txt`. The measurement settings are: 
  * **frequency:** the frequency of the sampling of the selected sensors as an `int`.
  * **ARange:** the measurement range of the accelerometer in g as an `int`. ARange value can be selected from a discrete set [2, 4, 8, 16], or [4, 8, 16, 32] for a Dot with gyroscope. You must set acceleration range based on the expected acceleration levels. If the acceleration range is set too low, the sensor may saturate and the measurement will be invalid. If the acceleration range is set too high, the resolution of the measurement decreases. 
  * **GRange:** the measurement range of the gyroscope in deg/s as an `int`, only used by a Dot with gyroscope. GRange value can be selected from a discrete set [62, 125, 250, 500, 1000, 2000, 4000]. The default is 2000 deg/s.
  * **txPower:** the signal strength of the peripheral in dB as an `int` type. txPower value can be selected from [-20, -16, -12, -8, -4, 0, 4, 8]. Higher values mean higher signal strength, but also higher power consumption.
  * **measurementTime:** the measurement duration per loop as `HH:MM:SS`, e.g. `00:01:30` for one and a half minutes. This is not an integer number of seconds.
  * **loops:** the number of loops to be performed as an `int`. Total measurement time = measurementTime x loops.
  * **saveDataFolder:** the name of the folder (as `string`) where measurement results are saved `.\data\[saveDataFolder]`.
  * **diameter:** the shaft diameter in mm as an `int`, used by Accbit and Telbit. The default is 48 mm. Set it to your shaft, otherwise the rotational results are wrong.
  * **timeWindow:** the width of the live plot in s as an `int`.
  * **downsampling:** plots every n-th sample instead of every sample, as an `int`. Increase it if the live plots stutter.
  * **logging:** `true` or `false` (default). With `logging = true`, the program starts the run and then lets the gateways measure and record it on their own: nothing is streamed to your PC or plotted. Retrieve the results from the [Retrieval](#16-retrieval) page after the run has ended. This is the equivalent of [Stop streaming](#15-measuring-without-the-pc-stop-streaming).

**Note:** The 48 kHz aggregate sampling rate limit per gateway also applies here, see [General info](#general-info). Unlike the GUI, the BAT files do not warn you when you exceed it.

2. Double-click on `clickRun.bat`. A command prompt will pop-up. The program will connect to the gateway, the gateway will scan the sensors in vicinity and connect the selected sensors if they are in range and charged.

**Note:** For long measurements, it is advised to run without live plotting to avoid any display issues during the measurement. You can do this by double-clicking `clickRunNOPLOT.bat`. 
You can also split your measurement into several pieces by setting the number of loops and measurement time per loop in `measurement_settings.txt`.


3. When the user is ready, please press `Enter` to start the measurement on the command prompt. By pressing the button, the measurement will start and a live plot will pop up for each sensor.

## 3. How to integrate Python script into your application

The essential functionalities of the measurement software can be found in `Measurement.py`. 
It is a good template, therefore, please take a copy of the original `Measurement.py` file or modify it at your own risk. 
`Measurement.py` measures with two gateways: list the gateways in `gatewayIDs` (primary first) and the sensors of each gateway in `sensorIDs`. For a single gateway, keep only the first entry of both lists.
After creating a copy, `Measurement.py` is at your disposal to understand and debug the code and its functionalities.

### 3.1 Using Python Scripting with Pycharm 

Pycharm is a convenient IDE for many python users.
What you need to do to run or debug your python application using PyForcebit measurement functions and modules is listed as follows:

1. Download and install Pycharm community edition to your computer from clicking this [link](https://www.jetbrains.com/pycharm/download/?section=windows), if you don't have one. (optional)
2. Open the `ForcebitSW` folder at your `installation_path`.
3. Set the Python interpreter to `.\PyForcebit\python.exe`.
   1. See the general view below, you can have two options: 1. setting manually, 2. Pycharms automatically sets PyForcebit for you.

   ![Pycharm with no interpreter configured, with the interpreter selector at the bottom right and the configure prompt at the top right marked](./README_figures/general_view.png)

   2. If you go with manual selection press, "No Interpreter" tab. Then, this tab will open:

   ![Pycharm interpreter menu with Add Local Interpreter and Add New Interpreter](./README_figures/interpretter_log.png)

   3. Select Add New Interpreter > Add local Interpreter.

   4. A window pops up below:

   ![Add Python Interpreter dialog with System Interpreter selected and the path set to the PyForcebit python.exe](./README_figures/set_interpretter.png)

   5. Select "System Interpreter" and browse to the `.\PyForcebit\python.exe`.

4. Run or debug the python code using the button's shown below. It is possible to set a breakpoint at any line and watch the local variables in the code.

![Pycharm with the Run and Debug buttons highlighted at the top right](./README_figures/run_measurement.png)

### 3.2 Using Command Prompt

Turn on the gateway, read its ID from the label (e.g. `7` for `GATEWAY 100007`) and connect your PC to the `forcebit[ID]-gw` Wi-Fi, as described in the [GUI section](#1-how-to-run-a-measurement-with-gui).

1. Open the command prompt by pressing the `Win` key and type `Command Prompt`.
2. Go to installation folder by using `cd [installation folder]`
3. Activate the dedicated python by `.\PyForcebit\Scripts\activate.bat`.
4. Run your python code on the command prompt, e.g. `python Measurement.py`.
You can also debug your code in command prompt using the debug module in python, e.g. `python -m pdb Measurement.py`.
Check the official Python website to learn how to use pdb for debugging [here](https://docs.python.org/3/library/pdb.html).
5. Deactivate the python by `deactivate`.

## 4. How to integrate Matlab script into your application

The utility functions are stored in the `MatlabfunctionsForPython` folder.
Here you can find all the necessary functions to perform a measurement or a calibration.
`Measurement.m`, which sits in `[installation_path]` itself, serves as a reference on how to integrate the Matlab functions into your scripts.
It covers all the steps described in Measurement with GUI above:

* Selecting the gateway and connecting to it,
* Creating sensor instances,
* Scanning for the sensors,
* Connecting the selected sensors if they were in scanned sensors,
* Adding the secondary gateway (`AddGateway.m`) and scanning and connecting its sensors,
* Setting the measurement settings and signals to measure for different type of sensors,
* Performing the measurement for a predefined time,
* Reading the measurement results and live plotting,
* Disconnecting sensors,
* Postprocessing after the run (e.g. clock synchronization),
* Disconnecting the gateway.

Similarly, `Calibrate.m`, also in `[installation_path]`, shows how to calibrate an Accbit or Telbit.

The gateway files are listed in `gatewayFiles` at the top of `Measurement.m` (primary first). For a single gateway, keep only the first one.
The ADC gains and offsets of the load sensors are read from their sensor files (`SetADCvalues.m`), so the values you set with [Nulling](#13-nulling) in the GUI are used here too.

Note that your Matlab script uses `PyForcebit` Python interface to call the functions in `MatlabfunctionsForPython` folder.
If you used another python environment for a different purpose before Forcebit scripting, you have to restart Matlab to use the PyForcebit python environment.
You can check which python environment is used by Matlab by `pyenv` command and it has to point to `PyForcebit` in order to use Matlab scripting.
If it does not, set it once with:

```matlab
pyenv(Version="[installation_path]\PyForcebit\python.exe")
```

You can find more information about Matlab-Python integration [here](https://www.mathworks.com/help/matlab/matlab_external/install-supported-python-versions.html).

<!-- ```matlab
clear all, %close all; clc;

tic

% we add the appropriate path
addpath('MatlabfunctionsForPython')

currentWorkingDirectory = pwd;
Gateway00001 = fullfile(currentWorkingDirectory, 'SensorAndGatewayFiles', 'Gateway00001.txt');
mysensor1 = fullfile(currentWorkingDirectory, 'SensorAndGatewayFiles', 'Telbit300010.txt');
mysensor2 = fullfile(currentWorkingDirectory, 'SensorAndGatewayFiles', 'Dot500010.txt');
mysensor3 = fullfile(currentWorkingDirectory, 'SensorAndGatewayFiles', 'Accbit400005.txt');

sensors = {
mysensor1,
mysensor2,
mysensor3,
};
numSensors = size(sensors,1);
sensorNrList = [];

utils = includePythonLibraries();

% read gateway & sensor
[myrun, success, message] = ReadGateway(utils, Gateway00001, false, false);
if ~success
    error(message);
end
for i=1:numSensors
    [Peripheral, myrun, success, Nr, message]   = CreatesAsensorInstance(utils, myrun,sensors{i});
    sensorNrList = [sensorNrList; Nr];
end

 % readCPUtemperatureGateway(myrun)

% set the location where to drop your fies
path = fullfile(currentWorkingDirectory, 'data');
folder = 'here'; 

% scan to get all your peripherals
[Peripheral, myrun, success] =  Scan(utils, myrun);

% process only when all peripherals are found in the scanning process
if ~areallPeripheralsScanned(utils, myrun)
    error('Not all peripherals are scanned. Execution stopped.');
end

% we connect to the peripheral
[Peripheral, myrun, success] = Connect(utils, myrun);

for i=1:numSensors
    Nr =  sensorNrList(i);
    if Nr >= 500000 && Nr < 600000 % dot
        Peripheral(i).A1x = 1;
        Peripheral(i).A1y = 1;
        Peripheral(i).A1z = 1;
        Peripheral(i).samplerate = 2000; %Hz
        Peripheral(i).Arange = 16; % 4-16g range
        Peripheral(i).txPower = 0; % 0dB default
    elseif Nr >= 400000 && Nr < 500000 % accbit
        % Peripheral(i).A1x = 1;
        Peripheral(i).combo=1;
        Peripheral(i).samplerate = 2000; % Hz
        Peripheral(i).Arange = 16; % 4-16g range
        Peripheral(i).txPower = 0; % 0dB default
    elseif Nr >= 300000 && Nr < 400000 % telbit
        DACfilename = sprintf('./temp/DAC_values_%d.txt', Nr);
        if exist(DACfilename, 'file')
            DAC_values = readmatrix(DACfilename);  % or use load() if it's pure numeric
            Peripheral(i).DAC1 = DAC_values(1);
            Peripheral(i).DAC2 = DAC_values(2);
            Peripheral(i).DAC3 = DAC_values(3);
            Peripheral(i).DAC4 = DAC_values(4);
            Peripheral(i).DAC5 = DAC_values(5);
            Peripheral(i).DAC6 = DAC_values(6);
        else
            % default DAC values
            Peripheral(i).DAC1 = round(2048 * 1.0);
            Peripheral(i).DAC2 = round(2048 * 1.0);
            Peripheral(i).DAC3 = round(2048 * 1.0);
            Peripheral(i).DAC4 = round(2048 * 1.0);
            Peripheral(i).DAC5 = round(2048 * 1.0);
            Peripheral(i).DAC6 = round(2048 * 1.0);
        end
        % set DAC values
        setDAC(myrun,Peripheral(i));
        % filters
        channels = {'V1', 'V2', 'V3', 'V4', 'V5', 'T'}; % channels to be filtered
        cutoff = [5, 100, 100, 5, 5, 5]; % Hz
        setFilter(myrun, Nr, channels, cutoff); 
        % selecting signals to sample
        Peripheral(i).combo = 1; % means angular acceleration, velocity and angle
        Peripheral(i).V1 = 1;
        Peripheral(i).V2 = 1;
        Peripheral(i).V3 = 1;
        Peripheral(i).V4 = 1;
        Peripheral(i).V5 = 1;
        Peripheral(i).Temp = 1;
        % Peripheral(i).A1x = 1;
        % Peripheral(i).A2x = 1;
        % Peripheral(i).A3x = 1;
        % Peripheral(i).A4x = 1;
        % measurement settings
        Peripheral(i).samplerate = 2000; % Hz
        Peripheral(i).Arange = 16; % 4-16g range
        Peripheral(i).txPower = 0; % 0dB default
    else
        error(sprintf('Sensor %d is not recognized', Nr));
    end
end
[Peripheral, succes] = setSensor(utils, myrun, Peripheral);
 
% start the measurement
measurementTime = 30; % in s
refresh = 1;

disp('starting the measurement')
[Peripheral, myrun, foldername] = SetFastRun(utils, myrun, measurementTime,Peripheral, path, folder); 

% plot the data
screenSize = get(0, 'ScreenSize');
screenSize_x = screenSize(3);
screenSize_y = screenSize(4);
margin_x = 50;
margin_y = 50;
plotsize_x = 600;
plotsize_y = 600;
numScreens = 0;

figures = gobjects(1, numSensors);
next_x = margin_x;
next_y = margin_y;
for i = 1:numSensors
    figures(i) = figure('Position',[next_x, next_y, plotsize_x, plotsize_y]); % Create a new figure and store its handle
    next_x = next_x + plotsize_x;
    if (next_x > screenSize_x)
        next_x = margin_x;
        next_y = next_y + plotsize_y;
        if next_y > screenSize_y
            % screen is full - create a new screen
            next_y = margin_y;
            numScreens = numScreens + 1;
            next_x = next_x + numScreens * margin_x;
            next_y = next_y + numScreens * margin_y;
        end
    end
end

done = 0;
run=[];
while ~done

    % read CSV and extract measurement data
    [run, slowtable, done] = readMeasurementFolder(foldername, run);

    for i=1:numSensors
        figure(figures(i));
        Nr =  sensorNrList(i);
        if(run(i).length > 0)
            if Nr >= 500000 && Nr < 600000 % dot
                legends = {};
                for j = 1:numel(run(i).ArrayofVariables)
                    plot(run(i).time,run(i).data(:,j)); hold on; grid on;
                    titleStr = split(run(i).ArrayofVariables{j}, '_');
                    legends{end+1} = titleStr{1};
                end
                hold off;
                xlabel('Time [s]');
                ylabel('Acceleration [g]')
                legend(legends);
                globalTitleStr = strcat("Sensor ", titleStr{2});
                title(globalTitleStr)
            elseif Nr >= 400000 && Nr < 500000 % accbit
                for j = 1:numel(run(i).ArrayofVariables)
                    unitLabel = findUnitFromVarName(run(i).ArrayofVariables{j});
                    subplot(numel(run(i).ArrayofVariables),1,j)
                    plot(run(i).time,run(i).data(:,j));
                    xlabel("Time [s]");
                    ylabel(unitLabel);
                    titleStr = split(run(i).ArrayofVariables{j}, '_');
                    localTitleStr = titleStr{1};
                    title(localTitleStr);
                end
                globalTitleStr = strcat("Sensor ", titleStr{2});
                sgtitle(globalTitleStr, 'FontWeight', 'bold')
            elseif Nr >= 300000 && Nr < 400000 % telbit
                numCols = 3;
                for j = 1:numel(run(i).ArrayofVariables)
                    unitLabel = findUnitFromVarName(run(i).ArrayofVariables{j});
                    subplot(ceil(numel(run(i).ArrayofVariables)/numCols),numCols,j)
                    plot(run(i).time,run(i).data(:,j));
                    xlabel("Time [s]");
                    ylabel(unitLabel);
                    titleStr = split(run(i).ArrayofVariables{j}, '_');
                    localTitleStr = titleStr{1};
                    title(localTitleStr);
                end
                globalTitleStr = strcat("Sensor ", titleStr{2});
                sgtitle(globalTitleStr, 'FontWeight', 'bold')
            end
        end
    end
    pause(refresh)
end

% disconect sensor
[Peripheral, myrun, success] = Disconnect(utils,myrun);
if success
    fprintf("Sensors disconnected!\n");
end

% post-processing
[myrun, success] = Postprocessing(utils, myrun, foldername);

% clean-up
killclient(utils,myrun)

``` -->

## Frequently Asked Questions (FAQs)

This section collects the questions we receive most often about the usage of the Forcebit software.
The answers refer to the sections above, where the topic is explained in detail.
If your question is not answered here, please contact us at [https://www.forcebit.eu](https://www.forcebit.eu).

### Installation and Setup

<details>
<summary><b>Q:</b> Do I have to install Python or any other software before I can use the Forcebit software?</summary>

**Answer:** No. `ForcebitSW.zip` already contains its own Python environment (`PyForcebit`) with all required libraries. You only need to unzip the package and start the `.bat` files.

**See also:** [Installation](#installation)

</details>

<details>
<summary><b>Q:</b> Where do I have to extract <code>ForcebitSW.zip</code>?</summary>

**Answer:** Extract it to a local drive of your PC, e.g. `C:\ForcebitSW` or `D:\ForcebitSW`. This folder is what the manual calls the `[installation_path]`.

Do not run the software from inside the `.zip` file, or do not extract it to cloud or a shared drive.  Extracting with [7-Zip](https://www.7-zip.org/download.html) is recommended. 
Please make sure that the path you extracted does not include special characters.

**See also:** [Installation](#installation)

</details>

<details>
<summary><b>Q:</b> The GUI shows <code>No Sensor Files Found</code>. What is missing?</summary>

**Answer:** The folder `[installation_path]\SensorAndGatewayFiles` is empty or does not exist. This folder must contain the `.txt` gateway and sensor files that were provided with your hardware, e.g. `Gateway00007.txt` and `Telbit300009.txt`.

**Steps:**
1. Copy all provided `.txt` files into `[installation_path]\SensorAndGatewayFiles`.
2. Restart the GUI.

**See also:** [Installation](#installation)

</details>

<details>
<summary><b>Q:</b> I double-click <code>ForcebitApp.bat</code> and the console window (black screen) closes immediately.</summary>

**Answer:** The `.bat` files activate the bundled Python environment with a relative path, so they only work from inside the installation folder.

**Steps:**
1. Make sure you double-click the `.bat` file in `[installation_path]` itself, and not a shortcut or a copy on your desktop.
2. Check that the folder `[installation_path]\PyForcebit` exists. If it does not, the package was not extracted completely — unzip it again (preferably with 7-Zip).
3. If the window still closes, open a command prompt in `[installation_path]`, run `ForcebitApp.bat` from there, read the error message that stays on the screen and contact us with that information.

</details>

<details>
<summary><b>Q:</b> Where are the other <code>click....bat</code> files of the earlier versions?</summary>

**Answer:** They are removed. Everything they did is now available in the GUI, which you start with `ForcebitApp.bat`. `clickRun.bat` and `clickRunNOPLOT.bat` stay for measurements with the text files, see [2. How to run a measurement with BAT files](#2-how-to-run-a-measurement-with-bat-files).

| Removed file | Use instead |
|---|---|
| `MainGUI.bat` | `ForcebitApp.bat` |
| `clickCalibrate.bat`, `clickCalibrationRunAccbit.bat`, `clickCalibrationRunTelbit.bat` | `Calibration` in the Main Menu |
| `clickNulling.bat` | The `Nulling` button in the `Measure` tab |
| `clickRetrieve.bat` | `Retrieval` in the Main Menu |

**See also:** [1. How to run a measurement with GUI](#1-how-to-run-a-measurement-with-gui), [2. How to run a measurement with BAT files](#2-how-to-run-a-measurement-with-bat-files)

</details>

<details>
<summary><b>Q:</b> My gateway was delivered before version 2.0.0. Can I use it with this version?</summary>

**Answer:** Yes, after a one-time upgrade with the `Migrate` button on the [Settings](#18-settings-gateway-and-network) page. `Update` cannot do this, because it only replaces the gateway software, while version 2 also needs new packages and services on the gateway.

**Steps:**
1. Contact us for the files of the `[installation_path]\migration` folder.
2. Create the gateway file with `migration\CreateGatewayFile.bat`, if you did not receive a version 2 gateway file.
3. Connect your PC to the gateway Wi-Fi, plug the gateway's Ethernet port into a router with internet access and press `Migrate` on the `Settings` page.

**See also:** [Upgrading an older gateway to version 2](#upgrading-an-older-gateway-to-version-2)

</details>

<details>
<summary><b>Q:</b> The gateway migration (<code>Migrate</code>) stops with an error.</summary>

**Answer:** The status line of the `Settings` page names the step that failed.

| Message | What to do |
|---|---|
| `ssh or scp not found` | Enable the Windows optional feature `OpenSSH Client` (Settings → Apps → Optional features) |
| `SSH key not found` | The `migration` folder is incomplete. Copy the files we sent you into `[installation_path]\migration` |
| `Could not reach and prepare the gateway` | Your PC is not on the gateway Wi-Fi. Reconnect to `forcebit[ID]-gw` and run it again |
| `Gateway[nr].txt not found in SensorAndGatewayFiles` | Create the gateway file with `migration\CreateGatewayFile.bat` |
| `outdated gateway file` or `no PTP role row` | Replace the gateway file with one made by `migration\CreateGatewayFile.bat` |
| `Migration failed` | Check that the gateway's Ethernet port is plugged into a router with internet access, and run it again |
| `The migration finished, but the gateway did not come back` | Reconnect your PC to the gateway Wi-Fi and run the [Connectivity Test](#connectivity-test) |

It is safe to run the migration again on the same gateway. If it keeps failing, contact us with the text of the `Output` box.

**See also:** [Upgrading an older gateway to version 2](#upgrading-an-older-gateway-to-version-2)

</details>
### Gateway and Sensor Connection

<details>
<summary><b>Q:</b> The gateway does not connect and I get <code>Error in gateway</code> or <code>Please reconnect the gateway and try again</code>.</summary>

**Answer:** In almost all cases the PC is not (or no longer) connected to the Wi-Fi of the gateway.

**Steps:**
1. Check that the gateway is powered from a 5V source that supplies at least 15W/3A. An underpowered gateway boots, but its Wi-Fi becomes unstable.
2. Check your Wi-Fi connection. It must be `forcebit[ID]-gw`, where `[ID]` is derived from the number on the gateway, e.g. `forcebit7-gw` for `GATEWAY 100007`.
3. If Windows asks for a PIN, choose the option to enter the **password** instead and use the password provided with your gateway.
4. Make sure you dropped the gateway file that belongs to *this* gateway. A file of another gateway points to an address that does not answer.
5. Run the [Connectivity Test](#connectivity-test) to confirm that the link works before you continue.

**See also:** [Connectivity Test](#connectivity-test)

</details>

<details>
<summary><b>Q:</b> The <code>Settings</code> page shows <code>No matching gateway file</code>, and <code>Run test</code> and <code>Update</code> are greyed out.</summary>

**Answer:** The software found no gateway file that belongs to the gateway your PC is connected to. These two actions need to know the gateway. `Migrate`, `Network Route` and `Wi-Fi Power Management` stay available.

**Steps:**
1. Check that your PC is connected to the `forcebit[ID]-gw` Wi-Fi of the gateway.
2. Check that the file of this gateway, e.g. `Gateway00007.txt` for `GATEWAY 100007`, is in `[installation_path]\SensorAndGatewayFiles`.
3. Go back with `Menu` and open the `Settings` page again.
4. If your gateway is still not recognized, contact us with the name of the Wi-Fi network your PC is connected to and the names of the files in `SensorAndGatewayFiles`.

**See also:** [1.8 Settings](#18-settings-gateway-and-network)

</details>

<details>
<summary><b>Q:</b> Why can I not see my sensor in the list after pressing <code>Scan</code>?</summary>

**Answer:** The scan only lists sensors that are within range and are **not** connected to a gateway.

| Possible cause | What to do |
|---|---|
| The sensor is out of battery | Plug the sensor in and charge it, then scan again |
| The sensor is more than ~20 m away or behind an obstacle | Move the sensor or the gateway closer |
| The sensor is still connected to a gateway (of yours or of a colleague) | Disconnect it in the software that holds it, or power your  gateways off and on |
| The sensor was just disconnected | Wait a few seconds and press `Scan` again |

**See also:** [1.1 Measurement](#11-measurement)

</details>

<details>
<summary><b>Q:</b> A sensor appears in the list as <code>Unlisted sensor</code> with a long hexadecimal name and cannot be selected.</summary>

**Answer:** The gateway found a Forcebit sensor for which your installation has no configuration file, so the software can only show its MAC address and does not know its type or calibration data.

**Steps:**
1. Check whether the `.txt` file of that sensor is present in `[installation_path]\SensorAndGatewayFiles`.
2. If it is missing, copy the file that was provided with the sensor into that folder and restart the GUI.
<!-- 3. If it is not your sensor (for example a colleague's sensor nearby), simply ignore the entry. -->

</details>

<details>
<summary><b>Q:</b> The status bar shows <code>Error in connection: [sensor name]</code>. What went wrong?</summary>

**Answer:** The gateway could not establish the connection to the listed sensor(s) within the expected time. The other sensors of the selection may have connected normally.

**Steps:**
1. Charge the listed sensor, or plug it in.
2. Reduce the distance to the gateway and press `Connect` again.
3. Give the connection enough time. Connecting more than four sensors in one go takes noticeably longer, so wait until the status bar reports the result before you press `Connect` again.
4. If the same sensor keeps failing, select it on its own to check whether the problem is with that sensor.

</details>

<details>
<summary><b>Q:</b> I get <code>Connection Lost - Gateway connection lost. Returning to connection page.</code></summary>

**Answer:** The software continuously checks the PC-gateway connection and returns to the `Connect` tab as soon as the gateway stops answering. Your PC left the gateway Wi-Fi or the gateway lost power; it is not a sensor problem.

**Steps:**
1. Check that the gateway is powered and reconnect your PC to the `forcebit[ID]-gw` Wi-Fi.
2. Make sure Windows does not switch back to another known network automatically. Disable the automatic connection of your office/home Wi-Fi while measuring.
3. Set your PC to at least the balanced energy mode and plug it in — power saving can switch off the Wi-Fi adapter.
4. Run the [Connectivity Test](#connectivity-test) before the next measurement.
5. In the `Connect` tab, the gateway area shows `Drop Primary Gateway File Here` again. Drop the gateway file there, then scan and connect the sensors again.

</details>

<details>
<summary><b>Q:</b> My PC lost the connection to the gateway during a measurement. Is the run lost?</summary>

**Answer:** No. The gateway records every run on its own storage and keeps measuring until the end of the run, also without the PC. With two gateways, both keep measuring, even though your PC loses both when the primary gateway's Wi-Fi drops.

**Steps:**
1. Reconnect your PC to the `forcebit[ID]-gw` Wi-Fi of the primary gateway.
2. Wait until the run has ended. If you open the Measurement Window or the Retrieval page while it is still running, the status bar tells you until when.
3. Retrieve the run from the [Retrieval](#16-retrieval) page. With two gateways, the primary gateway connects the secondary gateway there by itself, so that both parts of the run are retrieved together.

**See also:** [Data processing and storage on the gateway](#data-processing-and-storage-on-the-gateway)

</details>

<details>
<summary><b>Q:</b> The status bar shows <code>Measurement [run] running until hh:mm. Press stop to end prematurely.</code> and I cannot scan.</summary>

**Answer:** The gateway is still running a measurement, for example after `Stop streaming`, after your PC lost the connection, or because another PC started it. A gateway can only run one measurement at a time.

**Steps:**
1. Wait until the given time. The gateway finishes the run and the GUI connects again by itself.
2. Or press `Stop` to end the run prematurely. The gateway still finishes the run and stores the results under the same run name.
3. Retrieve the run from the [Retrieval](#16-retrieval) page if you need it.

**See also:** [1.1 Measurement](#11-measurement)

</details>

<details>
<summary><b>Q:</b> The <code>Add Gateway</code> and <code>Remove Gateway</code> buttons are not shown.</summary>

**Answer:** The buttons are hidden when your primary gateway is a PTP slave gateway. They are also hidden when there is only one gateway file in `[installation_path]\SensorAndGatewayFiles`. A slave gateway can be used on its own, but it cannot reach another gateway.

**Steps:**
1. Connect your PC to the Wi-Fi of the master gateway instead, and use the slave gateway as the secondary gateway.
2. Make sure the gateway files of both gateways are in `[installation_path]\SensorAndGatewayFiles`.

**See also:** [Gateway roles](#gateway-roles)

</details>

<details>
<summary><b>Q:</b> I get <code>Sensor(s) [...] were not used for 1 hour, so the gateway disconnected them</code>.</summary>

**Answer:** This is not a fault. When connected sensors are not used for 1 hour (no measurement and no command from the PC), the gateway disconnects them to save their battery. An open GUI does not count as use. With two gateways, the sensors of both gateways are disconnected.

**Steps:**
1. Press `Scan` and `Connect` again before your next measurement.
2. If you were on the `Measure` tab, your plotted results stay on screen; only the status bar tells you that the sensors were disconnected.

**See also:** [Idle sensors are disconnected after 1 hour](#idle-disconnect)

</details>

<details>
<summary><b>Q:</b> The secondary gateway is not connected automatically after <code>Add Gateway</code>, or it fails to connect.</summary>

**Answer:** The primary gateway looks for the other gateway on its Ethernet cable. If it finds none, or the gateway it finds has no gateway file in your installation, you have to drop the gateway file yourself. If it still fails to connect, your PC cannot reach it.

**Steps:**
1. Check that the Ethernet cable is plugged into both gateways and that both gateways are powered.
2. Check that the gateway file of the secondary gateway is in `[installation_path]\SensorAndGatewayFiles`, or drop it on the `Drop Secondary Gateway File Here` area.
3. Check that the Forcebit network route is installed, see [Preparing your PC](#preparing-your-pc-one-time-only). Without it, the GUI warns `Gateway Network Route Missing`.

On the Retrieval page, there is no `Add Gateway` button: a master gateway looks for the secondary gateway on its Ethernet cable by itself as soon as it is connected, and you cannot drop the secondary gateway file there. If it is found but cannot be connected, the status bar shows `The secondary gateway could not be connected: only the master's part of the runs can be retrieved. ...`, or, without the network route, asks you to press `Add` next to `Network Route` on the `Settings` page. Check steps 1 and 3, then connect the primary gateway again.

**See also:** [1.1 Measurement](#11-measurement), [1.6 Retrieval](#retrieving-two-gateway-runs)

</details>

<details>
<summary><b>Q:</b> How many sensors can I use at the same time?</summary>

**Answer:** Up to **6 sensors** per gateway, and the sum of all sampled channels of a gateway must stay within 48 kHz. With two gateways, you can use up to 12 sensors in one run. For calibration, only **one** sensor can be selected at a time.

**See also:** [General info](#general-info)

</details>

<details>
<summary><b>Q:</b> Can I use an Ethernet cable instead of Wi-Fi?</summary>

**Answer:** Yes, but the gateway must be reached over Wi-Fi at least once so that the Ethernet connection is set up correctly. After that you can connect the gateway with an Ethernet cable.

**See also:** [General info](#general-info)

</details>

### Measurement and Settings

<details>
<summary><b>Q:</b> I get <code>Aggregate Sampling Rate Exceeded - Please ask up to 48kHz in aggregate per gateway</code>.</summary>

**Answer:** A gateway can handle 48 kHz in total over all its connected sensors. The aggregate is the sum of (number of selected signals × sampling rate) of every sensor of that gateway. With two gateways, each gateway has its own 48 kHz.

**Steps:**
1. Lower the sampling rate of sensors. (Note that keeping the same sampling rate for every sensor gives the best performance.)
2. Deselect the signals you do not need.
3. Or use fewer sensors in the same run.

For example, one Dot at 16 kHz with `Ax`, `Ay`, `Az` already uses 3 × 16 = 48 kHz, so no other sensor fits next to it.

**See also:** [General info](#general-info)

</details>

<details>
<summary><b>Q:</b> I get <code>Sampling Rate Too High</code> although the rate is offered in the drop-down list.</summary>

**Answer:** The maximum rate depends on the signals you selected, and the software blocks the run instead of delivering channels the sensor cannot sample.
For Accbits, Telbits and Forcebits, the `Frequency` drop-down already leaves out the rates that the ticked signals do not allow, see [1.1 Measurement](#11-measurement) step 7. For the other combinations, the limits are:

| Selected signals | Maximum sampling rate |
|---|---|
| `V1`–`V5` or `Temp` (ADC channels of Telbit/Forcebit) | 4 kHz |
| `Angle` / `Vel` / `Acc` (needs all four accelerometers `A1x`–`A4x`) | 8 kHz |
| More than 3 acceleration signals | below 16 kHz |

Either lower the sampling rate, or deselect the signals that impose the limit.

**See also:** [1.1 Measurement](#11-measurement)

</details>

<details>
<summary><b>Q:</b> I get <code>Calibration File Missing - Please calibrate the sensor [nr] before running the measurement</code>.</summary>

**Answer:** You selected `Angle`, `Vel` or `Acc` for an Accbit or Telbit that has not been calibrated on this shaft yet. These signals are estimated and therefore need the calibration data.

**Steps:**
1. Close the Measurement Window, go back to the Main Menu and choose `Calibration`.
2. Calibrate the sensor as described in [1.2 Calibration](#12-calibration).
3. Return to `Measurement` and start the run again.

If you only need raw accelerations, deselect `Angle`/`Vel`/`Acc` and select the acceleration signals in the `show more` dialog instead.

**See also:** [1.2 Calibration](#12-calibration)

</details>

<details>
<summary><b>Q:</b> A signal in the <code>Signals to plot</code> panel turns dark red or orange during the measurement.</summary>

**Answer:** That signal is clipping: it has reached the end of its measuring range, or is within the final 5% of it. Samples beyond the range are cut off and therefore not usable. The colour shows the state *at that moment*; it disappears by itself when the signal recovers.

| Signal | Colour | Meaning |
|---|---|---|
| Accelerations, `V1`–`V5`, `Temp`, `Mx`, `My`, `Mz` | Dark red | This channel is clipping or close to it |
| `Angle`, `Vel`, `Acc` | Orange | One of the acceleration channels they are computed from is overloaded |
| `Angle`, `Vel`, `Acc` | Dark red | Two or more of these acceleration channels are overloaded |

**Steps:**
1. For an acceleration, or for `Angle`, `Vel` and `Acc`: select a higher `Range [g]` for that sensor in the `Settings` tab.
2. For a strain or temperature channel of a Telbit or Forcebit: press `Nulling` and correct the offset of the channel so that the signal is centred again. If the signal is too large for the range, lower the ADC gain of that channel (5 is the widest range, 1 the most sensitive).
3. Restart the measurement, since the clipped part of the recorded data cannot be recovered.

The clipping channels are also listed in the `measurement.log` file of the run.

**See also:** [1.3 Nulling](#13-nulling)

</details>

<details>
<summary><b>Q:</b> Why does it take so long when I press <code>Next</code> from the <code>Settings</code> tab to the <code>Measure</code> tab?</summary>

**Answer:** The settings are written to every connected sensor at that moment, which takes time proportional to the number of sensors. The status bar shows `Setting sensors, please wait...` while this happens. The applied settings are stored in `[installation_path]\temp\sensor_settings.txt` and are reused for the next measurement.

If it takes much longer than usual, one of the sensors may have lost its connection. Check the console window (black screen) for a sensor that could not be set, and reconnect it in the `Connect` tab.

</details>

<details>
<summary><b>Q:</b> Why do the battery levels of the sensors stay empty?</summary>

**Answer:** The battery level is read from the measurement data stream, so it is only known once data has been received. The battery bars are therefore filled in after the first measurement has completed, not directly after connecting.

</details>

<details>
<summary><b>Q:</b> My sensors run out of battery much faster than expected.</summary>

**Answer:** A sensor consumes about 20x more power in connected mode than in standby mode. Sensors that stay connected while you prepare the next test drain their battery even though nothing is being measured.

**Steps:**
1. Press `Disconnect` whenever you are not measuring for a while, or answer `Yes` to `Do you want to disconnect the sensors before exiting?` when you close the software.
2. Lower `txPower` if the sensors are close to the gateway.
3. Charge the sensors between test campaigns.

Sensors that are left connected are disconnected by the gateway after 1 hour without use, so they do not drain their battery for longer than that, see [Idle sensors are disconnected after 1 hour](#idle-disconnect). Make sure your gateway software is up to date, see [Updating the gateway software](#updating-the-gateway-software).

**See also:** [General info](#general-info)

</details>

### Calibration and Nulling

<details>
<summary><b>Q:</b> When do I have to calibrate, and when is nulling enough?</summary>

**Answer:** They serve different purposes:

| | Calibration | Nulling |
|---|---|---|
| For which sensors | Accbit, Telbit, Forcebit (not Dot or Thermobit) | Telbit, Forcebit (load sensors) |
| What it does | Determines the rotational signals (angle, velocity, acceleration) for the mounted geometry | Removes the offset of the strain/temperature channels and sets their sensitivity |
| When | After mounting the sensor on a shaft | After or during a measurement, whenever the signal is off-zero or out of range |
| Where | Main Menu → `Calibration` | Measurement Window → `Nulling` button |

**See also:** [1.2 Calibration](#12-calibration), [1.3 Nulling](#13-nulling)

</details>

<details>
<summary><b>Q:</b> How long should a calibration run be, and how do I have to rotate the shaft?</summary>

**Answer:** At least 3–5 minutes; longer runs generally give better results. Increase the speed step by step up to the maximum speed you want to measure, then decrease it step by step. High accelerations at low speeds help to separate the acceleration from the speed components and the noise. It is advised to set the sampling rate and the acceleration range as high as possible (8 kHz, 16 g).

**See also:** [1.2 Calibration](#12-calibration)

</details>

<details>
<summary><b>Q:</b> I get <code>Unsuccessful calibration - Calibration results are off.</code></summary>

**Answer:** After a calibration, the software checks the constants it determined. This message means that they are outside the range that is expected for a correctly mounted sensor. The most common cause is that the shaft did not rotate enough, or not over a wide enough speed range, during the calibration run.

The constants are stored anyway, so you can continue to measure with the sensor, but treat the rotational signals (`Angle`, `Vel`, `Acc`) as unreliable until a calibration succeeds.

**Steps:**
1. Check that the sensor is firmly mounted on the shaft and has not moved since you mounted it.
2. Repeat the calibration with a longer duration, at least 3–5 minutes.
3. During the run, increase the speed step by step up to the maximum speed you want to measure and then decrease it step by step, with high accelerations at low speeds.
4. If the message keeps appearing, send an email to [info@forcebit.eu](mailto:info@forcebit.eu) and include your sensor ID and the calibration result file.

**See also:** [1.2 Calibration](#12-calibration)

</details>

<details>
<summary><b>Q:</b> My velocity signal looks too smooth, or too noisy.</summary>

**Answer:** This is set by the `Smoothing` level of the sensor. Choose a lower level (`Moderate`, `Light`, `Minimal` or `Absent`) when the speed changes during the run and those changes are being smoothed away, and a higher level (`High`) when the shaft runs at a nearly constant speed and you want the smoothest possible signals. The default is `Balanced`.

You do not have to calibrate the sensor again to change it: in the Measurement Window, press `show more` for that sensor in the `Settings` tab and select another level.

**See also:** [1.2 Calibration](#12-calibration)

</details>

<details>
<summary><b>Q:</b> Why can I select only one sensor in the Calibration Window?</summary>

**Answer:** Calibration is performed for one sensor at a time, because the procedure depends on how that specific sensor is mounted on the shaft. When you select another sensor, the previous one is deselected automatically. Calibrate your sensors one after the other.

**See also:** [1.2 Calibration](#12-calibration)

</details>

<details>
<summary><b>Q:</b> The <code>Nulling</code> button is greyed out.</summary>

**Answer:** Nulling is only possible when exactly **one** sensor is connected, it is a Telbit or Forcebit, and at least one of its strain or temperature signals is ticked in the `Settings` tab.

**Steps:**
1. If more sensors are connected, go back to the `Connect` tab and connect only the load sensor you want to null.
2. In the `Settings` tab, tick the channels you want to null, e.g. `V2` for a Telbit or `Mz` for a Forcebit, and press `Next`.

**See also:** [1.3 Nulling](#13-nulling)

</details>

<details>
<summary><b>Q:</b> Nulling says <code>No Result File - No result file was found for sensor [nr]. Please run a measurement before nulling.</code></summary>

**Answer:** The nulling dialog takes the last recorded sample of the sensor as the reference value it has to compensate, so it needs a measurement result to start from.

**Steps:**
1. Run a short measurement (a few seconds is enough) with the sensor in its reference state, e.g. unloaded.
2. Open the `Nulling` dialog again.

Note that this also happens when the results of the previous run were not saved to disk, for example when both output formats were deselected in the `Advanced Settings`, or when you answered `No` to `Do you want to save the measurement results?`.

**See also:** [1.3 Nulling](#13-nulling), [1.4 Advanced Settings](#14-advanced-settings)

</details>

<details>
<summary><b>Q:</b> After changing an ADC value I get <code>Numerical Gains/Offsets Reset</code>. Why?</summary>

**Answer:** The numerical gain and offset of a channel are only valid for the electronic (ADC) gain and offset they were determined with. As soon as you change the ADC gain or offset of a channel, its numerical gain is reset to 1 and its offset to 0, and you have to determine the numerical values again for that channel.

**See also:** [1.3 Nulling](#13-nulling)

</details>

### Data, Results and Post-processing

<details>
<summary><b>Q:</b> Where are my measurement results stored, and how are the files named?</summary>

**Answer:** In the data folder you selected in the `Settings` tab, in a subfolder named after the run. Each sensor gets its own file:

```
Peripheral[nr]_[YYYY-MM-DD]_[HH-MM].h5     measurement data
Peripheral[nr]_[YYYY-MM-DD]_[HH-MM].csv    same data as text (if CSV is selected)
calibrationPeripheral[nr]_[date]_[time].h5/.csv   channels recorded during a calibration run
[run_name]_figure_[n].png                  plot snapshots (if enabled)
[run_name]_states.png                      calibrated angle, velocity and acceleration (if enabled)
measurement.log                            lost frames, clipping and other events of the run
measurement_Gateway_[nr].log               the same, one per gateway, for a two-gateway run
```

`measurement.log` is written by the gateway for every run, also for calibration runs. It lists the sample frames that were lost, the channels that were clipping and other events during the run, so you can check afterwards whether the run was complete.

Every result file also contains the absolute UTC time of every sample (`unixtime` in `.h5`, `UNIXtime` in `.csv`) and the configuration of the sensor: calibration constants, smoothing level, ADC and numerical gains and offsets.

The file of a Thermobit contains the ticked thermocouples `Temp1` to `Temp6` and the cold-junction temperature `Tempcold`, all in °C, and the electronic gain as `temperature_gain`.

The default data folder is `[installation_path]\data`, and the default run name is `run`. You can change the data folder in the `Settings` page and you can determine the run name at the top right edit label in `Measure` page.

**See also:** [1.4 Advanced Settings](#14-advanced-settings)

</details>

<details>
<summary><b>Q:</b> Should I save my data as <code>.h5</code> or as <code>.csv</code>?</summary>

**Answer:** `.h5` (HDF5) is the default and is recommended: it is much smaller and faster to read for long, high-frequency measurements, and it carries the measurement settings with it. CSV files are more human readable. You can directly open it on text editor to display the data. Therefore, choose `.csv` in addition if you want to open the data directly on Excel or in a tool that cannot read HDF5. If you select only `.csv`, the `.h5` files that are written during the run are deleted afterwards.

**See also:** [1.4 Advanced Settings](#14-advanced-settings)

</details>

<details>
<summary><b>Q:</b> My measurement folder is empty after the run.</summary>

**Answer:** Check the `Advanced Settings`:

* If no output format (`HDF5` and `CSV`) is selected, the data is not written to disk at all. The dialog warns you about this when you close it.
* If `Save results automatically` is unchecked, you are asked `Do you want to save the measurement results?` after each run. Answering `No` deletes the measurement folder.

**See also:** [1.4 Advanced Settings](#14-advanced-settings)

</details>

<details>
<summary><b>Q:</b> Excel does not open my CSV file completely, or refuses to open it.</summary>

**Answer:** An Excel worksheet holds at most 1,048,576 rows. A measurement at a high sampling rate exceeds that quickly — 4 kHz for 5 minutes is already 1.2 million samples.

**Steps:**
1. Run `CsvForExcel.bat` in `[installation_path]` and give it the CSV file you want to open.
2. Choose the time window you are interested in. If that window is still too long, the tool decimates it uniformly so that it fits, and marks this clearly in the output file name.
3. The original CSV is never modified — keep it as the source for your full analysis in Matlab or Python.

</details>

<details>
<summary><b>Q:</b> The numbers in my CSV end up in one single column in Excel, or the decimal point is wrong.</summary>

**Answer:** This is a mismatch between the separators in the file and the regional settings of your Windows installation. Both can be configured in the `Advanced Settings` dialog:

* **Delimiter:** `Semicolon ( ; )` (default) or `Comma ( , )`.
* **Decimal separator:** `system` (default, follows your Windows setting), `dot` or `comma`.

A comma cannot be used as delimiter and as decimal separator at the same time, so that combination is disabled in the dialog.

**See also:** [1.4 Advanced Settings](#14-advanced-settings)

</details>

<details>
<summary><b>Q:</b> What is the <code>Time synching ...</code> step after the measurement, and why does it take so long?</summary>

**Answer:** Each sensor samples with its own clock. After the run, the gateway aligns the recorded data onto a common time base and adds the absolute UTC time, so that the signals of all sensors, also of different gateways, can be compared sample by sample. In the same step, it updates the angle, velocity and acceleration of Accbits, Telbits and Forcebits with the smoothing filter. Your PC then downloads the finished results. The duration grows with the number of sensors and the length of the measurement.

**See also:** [1.1 Measurement](#11-measurement), [Data processing and storage on the gateway](#data-processing-and-storage-on-the-gateway)

</details>

<details>
<summary><b>Q:</b> My run is not listed on the Retrieval page.</summary>

**Answer:** The Retrieval page only lists runs that have ended and whose sensors are all time-synchronized.

| Possible cause | What to do |
|---|---|
| The gateway is still measuring the run | Wait until the time shown in the status bar, then press `Load Results` again |
| The run is only on the secondary gateway, or its part there is missing from the primary gateway's list | Check that the status bar reported the secondary gateway as connected, then check the secondary gateway's page. If it was not connected, check its Ethernet cable and connect the primary gateway again. A secondary gateway that is still measuring or does not answer is left out of the primary gateway's list |
| One of the sensors could not be time-synchronized, e.g. because it disconnected early in the run | Contact us at [info@forcebit.eu](mailto:info@forcebit.eu) with the run name |
| The run was deleted to make room for newer runs | Retrieve your runs regularly, see [Storage](#data-processing-and-storage-on-the-gateway) |

**See also:** [1.6 Retrieval](#16-retrieval)

</details>

<details>
<summary><b>Q:</b> Do I have to retrieve every run from the Retrieval page?</summary>

**Answer:** No. After a normal measurement, your PC downloads the finished results into your data folder by itself. You only need the Retrieval page for runs that your PC did not receive: after `Stop streaming`, after a measurement with `logging = true` in `measurement_settings.txt`, after your PC lost the connection, or for an older run whose folder you deleted on your PC.

**See also:** [1.6 Retrieval](#16-retrieval)

</details>

<details>
<summary><b>Q:</b> Retrieval reports <code>These runs could not be retrieved</code>, or a run with <code>(part on Gateway [nr] missing)</code>.</summary>

**Answer:** The connection to a gateway broke down while the run was being copied. A run that is listed without the remark could not be copied at all. A run with `(part on Gateway [nr] missing)` was copied, but only with the files of the other gateway.

**Steps:**
1. Check that your PC is still connected to the Wi-Fi of the primary gateway and, for a two-gateway run, that the Ethernet cable and the power of the secondary gateway are fine.
2. Delete the incomplete run folder on your PC, otherwise the next copy gets a `_1` suffix next to it.
3. Press `Load Results` and `Retrieve` the run again. The run stays on the gateway until you delete it there.

**See also:** [1.6 Retrieval](#16-retrieval)

</details>

<details>
<summary><b>Q:</b> Retrieval reports <code>Some retrieved runs have a problem</code>.</summary>

**Answer:** The run was copied, but it could not be processed completely like a live run. The message names the run and the problem:

| Problem | Meaning |
|---|---|
| `[file] has no synchronized time: its time column is left unchanged.` | That sensor could not be time-synchronized, e.g. because it disconnected early in the run. Its `time` column counts from its own first sample |
| `CSV export failed` or `no CSV written for [file]` | The CSV files could not be written. The `.h5` files are kept, so no data is lost |
| `neither H5 nor CSV is selected in Advanced Settings` | Select at least one output format in the [Advanced Settings](#14-advanced-settings). The `.h5` files are kept |
| `[file] could not be updated` or `could not be removed` | Another program, e.g. a virus scanner or an open Matlab session, held the file. Close it and retrieve the run again |

**See also:** [1.6 Retrieval](#16-retrieval)

</details>

<details>
<summary><b>Q:</b> I get a <code>Gateway storage</code> warning when I press <code>Start</code>.</summary>

**Answer:** The run does not fit in the storage that the gateway keeps for runs. The warning tells you how long the gateway can record at these settings, or how many old runs will be deleted to make room.

**Steps:**
1. Press `Cancel` and retrieve the runs you still need from the [Retrieval](#16-retrieval) page, then delete them there. The warning names the gateway that is short of space; for a two-gateway setup, wait until the Retrieval page has connected the secondary gateway, so that `Delete` frees the space on both gateways.
2. Or shorten the measurement, or lower the sampling rate or the number of signals.
3. Or press `Start anyway`. If the gateway runs out of space, it stops recording at that point, while streaming to your PC continues.

**See also:** [Data processing and storage on the gateway](#data-processing-and-storage-on-the-gateway)

</details>

### Troubleshooting

<details>
<summary><b>Q:</b> The Connectivity Test reports <code>High Latency</code> although I am sitting next to the gateway.</summary>

**Answer:** Latency is dominated by power management, not by distance. A gateway that is fed from a weak power source, or a PC in power saving mode, shows high latency even at one meter distance.

**Steps:**
1. Power the gateway from a 5V source with at least 15W/3A.
2. Plug your laptop in and set Windows to at least the balanced energy mode.
3. Use the external Wi-Fi adapter if your internal adapter aggressively saves power.
4. If you are on battery, apply the [Wi-Fi power fix](#wifi-power-fix).

**See also:** [Connectivity Test](#connectivity-test)

</details>

<details>
<summary><b>Q:</b> The measurement ends with <code>Peripheral(s) [nr] did not respond and may still be running</code>.</summary>

**Answer:** The gateway could not tell those sensors to stop, so the software forced the end of the acquisition and closed the open files. The data recorded up to that point is kept, but the affected sensors may still be sampling and draining their battery.

**Steps:**
1. Check whether the sensors ran out of battery or moved out of range during the run.
2. Power the gateway off and on.
3. Scan and connect to the sensors again before the next measurement.

</details>

<details>
<summary><b>Q:</b> The live plots stutter, or the GUI becomes slow during a long measurement.</summary>

**Answer:** Live plotting has to keep up with the incoming data stream, which becomes demanding at high sampling rates, with many sensors, or with many displayed signals.

**Steps:**
1. Display fewer signals: untick signals in the `Signals to plot` panel, for each plot with the `Plot` buttons above it, or reduce the number of plots.
2. Make sure your PC is plugged in and not in power saving mode.
3. For long measurements in the GUI, untick all signals of all plots. With the BAT files, use `clickRunNOPLOT.bat` to measure without live plotting, or split the measurement into several loops in `measurement_settings.txt`.

The plotting only affects the display — the data is recorded regardless of what is shown.

**See also:** [2. How to run a measurement with BAT files](#2-how-to-run-a-measurement-with-bat-files)

</details>

<details>
<summary><b>Q:</b> Where do I look when something goes wrong?</summary>

**Answer:** The console window (black screen) that opens next to the GUI prints the detailed progress and error messages of the backend, while the status bar of the GUI only shows the short version. Keep that window open during measurements and include its content when you report a problem to us.

In addition, every measurement folder contains a `measurement.log` file, written by the gateway, that lists the lost sample frames, clipping channels and other events of that run. If it lists many lost frames, the link between the sensors and the gateway is the first thing to check: the distance, obstacles and the battery of the sensors.

</details>

<details>
<summary><b>Q:</b> A Thermobit channel shows a constant extreme value, or is reported as clipping in <code>measurement.log</code>.</summary>

**Answer:** A thermocouple input with no thermocouple connected, or with a broken thermocouple, reads the end of its range, and `measurement.log` reports that channel as clipping.

* Check that the thermocouple is plugged into the input with the correct channel order from left-to-right, e.g. `Temp3` is the 3rd channel pair starting from left, and that its wires are intact.
* Untick the inputs that have no thermocouple connected in the `Settings` tab.
* If a connected thermocouple still clips, the temperature may be outside the range of the selected gain. Contact us before changing the gain, because the temperature tables in the sensor file are made for it, see [Thermobit settings](#thermobit-settings).

</details>

<details>
<summary><b>Q:</b> I get a <code>Sensor warning</code> that the temperature tables of my Thermobit are missing.</summary>

**Answer:** The sensor file of that Thermobit has no temperature table for some of the ticked channels. The warning lists them:

* `Temp[n]`: raw ADC codes are shown instead of °C.
* `Tempcold[n]`: the channel is not compensated with the cold-junction temperature.

The measurement still runs. [Contact us](https://www.forcebit.eu/contact) for the sensor file with the tables of your Thermobit, save it to `[installation_path]\SensorAndGatewayFiles` and reconnect the sensor.

**See also:** [Thermobit settings](#thermobit-settings)

</details>

<details>
<summary><b>Q:</b> My settings, filters or ADC values were lost.</summary>

**Answer:** The configuration of each sensor is stored in its sensor file, and the last used measurement settings in the `temp` folder:

| File | Content |
|---|---|
| `SensorAndGatewayFiles\[type][nr].txt`, e.g. `Telbit300002.txt` | Calibration constants and smoothing level, ADC gains and offsets, numerical gains and offsets, filter cut-off frequencies; for a Thermobit the gain and the temperature tables |
| `temp\sensor_settings.txt` | Sampling rate, ranges, selected signals, output settings |

If you replace a sensor file with the original file provided with the sensor, or copy the software to another PC without your sensor files, the sensor has to be calibrated and nulled again.
Keep a copy of your sensor files after calibrating and nulling.
If you delete the `temp` folder, only the measurement settings fall back to their default values.

</details>
