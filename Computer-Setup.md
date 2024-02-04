There are basically three levels of computer setup, each building on the previous:

1. Coding stations (student/personal laptops)
2. Robot Bringup stations (club laptops that get used for robot coding as well as to program robot controllers' firmware)
3. Driver Stations (club laptop(s) used to operate the robot).

# Robot Software

Items marked with a ~~strikethrough~~ are tools not used in this year's robot.

| Software | Direct Download Link | Use |
| -------- | -------------------- | --- |
| [WPILib 2024](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html) | [WPILib Windows 64-bit 2024.1.1](https://packages.wpilib.workers.dev/installer/v2024.1.1/Win64/WPILib_Windows-2024.1.1.iso) | Coding station |
| [Git for Windows](https://git-scm.com/download/win) | [Git Windows 64-bit 2.43.0](https://github.com/git-for-windows/git/releases/download/v2.43.0.windows.1/Git-2.43.0-64-bit.exe) | Coding station |
| [FRC Radio Configuration Utility](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/offline-installation-preparations.html) | [FRC Radio Configuration Utility 64-bit 24.0.1](https://firstfrc.blob.core.windows.net/frc2024/Radio/FRC_Radio_Configuration_24_0_1.zip) | Robot bringup station |
| [Java Runtime Environment 8](https://java.com/en/download) | | Robot Bringup Station |  | 
| [Balena Etcher](https://github.com/balena-io/etcher/releases) | [Balena Etcher 1.19.4 64-bit](https://github.com/balena-io/etcher/releases/download/v1.19.4/balenaEtcher-1.19.4.Setup.exe) | Robot Bringup Station (esp RoboRIO v2, limelight) |
| ~~[Phoenix Tuner](https://store.ctr-electronics.com/software/)~~ | ~~[Phoenix Tuner X in Microsoft App Store](https://apps.microsoft.com/detail/9NVV4PWDW27Z)~~ | ~~Robot bringup station~~ |
| ~~[Phoenix FRC Installer](https://docs.ctr-electronics.com/)~~ | ~~[Phoenix FRC Installer 64-bit 2024](https://github.com/CrossTheRoadElec/Phoenix-Releases/releases/download/v24.1.0/Phoenix-Offline_v24.1.0.exe)~~ | ~~Robot bringup station~~ |
| [REV Hardware Client](https://docs.revrobotics.com/rev-hardware-client/gs/install) | [REV Hardware Client 64-bit 1.6.2](https://github.com/REVrobotics/REV-Software-Binaries/releases/download/rhc-1.6.2/REV-Hardware-Client-Setup-1.6.2.exe) | Robot bringup station |
| [Limelight Finder](https://limelightvision.io/pages/downloads) | [Limelight Finder Tool 64-bit 1.0.1](https://downloads.limelightvision.io/software/LimelightFinderSetup1_0_1.exe) | Robot bringup station |
| rpi-boot limelight usb driver | [rpi-boot usb driver for Windows](https://github.com/raspberrypi/usbboot/raw/master/win32/rpiboot_setup.exe) | Robot bringup station |
| [GrappleHook Configuration Tool](https://github.com/GrappleRobotics/GrappleHook) | [GrappleHook 64-bit v24.1.0](https://github.com/GrappleRobotics/GrappleHook/releases/download/v24.1.0/GrappleHook_24.1.0_x64-setup.exe) | Robot bringup station |
| Bonjour | [Apple Bonjour Print Services Installer](https://support.apple.com/downloads/DL999/en_US/BonjourPSSetup.exe) | Robot bringup station (required by limelight, uninstall Bonjour Print Services and reboot) |
| [FRC Game Tools](https://www.ni.com/en/support/downloads/drivers/download.frc-game-tools.html#500107) | [FRC Game Tools 64-bit 2024](https://packages.wpilib.workers.dev/game-tools/ni-frc-2024-game-tools_24.0.0_offline.iso) | Driver station |

See the [WPILib documentation on Installing the Software](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/index.html) for additional support.

See the [Robot Bringup](Robot-Bringup) wiki page for more information on using these tools to configure your robot.

# Third Party Libraries

These are added to your robot project in vscode via the WPILib command `Manage Vendor Libraries`.  Choose `Install new library (online)`, and copy/paste the URL for the required library, then build your project to make it download the necessary libraries.

The current set of vendor library URLs can be found on the [WPILib Third Party Libraries page](https://docs.wpilib.org/en/stable/docs/software/vscode-overview/3rd-party-libraries.html#wpilib-libraries), but the list (as of 2024-01-13) is being reproduced here for convenience.

* [WPILib Command Library](https://raw.githubusercontent.com/wpilibsuite/allwpilib/main/wpilibNewCommands/WPILibNewCommands.json)
* [WPILib Romi Library](https://raw.githubusercontent.com/wpilibsuite/allwpilib/main/romiVendordep/RomiVendordep.json)
* [WPILib XRP Library](https://raw.githubusercontent.com/wpilibsuite/allwpilib/main/xrpVendordep/XRPVendordep.json)
* [CTRE Phoenix v6](https://maven.ctr-electronics.com/release/com/ctre/phoenix6/latest/Phoenix6-frc2024-latest.json)
* [CTRE Phoenix v5](https://maven.ctr-electronics.com/release/com/ctre/phoenix/Phoenix5-frc2024-latest.json)
* [Redux Robotics ReduxLib](https://frcsdk.reduxrobotics.com/ReduxLib_2024.json)
* [Playing with Fusion](https://www.playingwithfusion.com/frc/playingwithfusion2024.json)
* [Kuai Labs](https://dev.studica.com/releases/2024/NavX.json)
* [RevRobotics REVLib](https://software-metadata.revrobotics.com/REVLib-2024.json)
* [PhotonVision Library](https://maven.photonvision.org/repository/internal/org/photonvision/photonlib-json/1.0/photonlib-json-1.0.json)
* [PathPlanner Library](https://3015rangerrobotics.github.io/pathplannerlib/PathplannerLib.json)
* [ChoreoLib](https://sleipnirgroup.github.io/ChoreoLib/dep/ChoreoLib.json)
* [Grapple](https://storage.googleapis.com/grapple-frc-maven/libgrapplefrc2024.json)

# Experimental Options

Save the script contents as a `.ps1` file, e.g. `DisableWindowsNCISProbe.ps1`, and then put it where you can easily double-click on it.

1. Disable Windows NCIS Probing to speed up connecting to wifi networks that don't have internet connections (like the robot)
  ```
  # Disables Windows NCSI network connectivity check to speed up connecting to
  # Wifi networks that don't provide internet access
  # Needs a powershell security exception by running this command in an admin shell
  # set-executionpolicy remotesigned
  Set-ItemProperty -Path "Registry::HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\services\NlaSvc\Parameters\Internet" -Name "EnableActiveProbing" -Value 0
  ```
2. Create a script for connecting to your robot's wifi network
  ```
  # Run `netsh show wlan profile` to get the name that should be used here
  # it might match the network ssid, but it's not guaranteed
  netsh wlan connect name=<NAME> ssid=<SSID>
  ```
3. Create a windows shortcut to the wifi network script on your desktop, change the Target of the shortcut to
  ```
  C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -ExecutionPolicy Bypass -File "C:\Users\team9\Documents\ConnectTo9567Network.ps1"
  ```