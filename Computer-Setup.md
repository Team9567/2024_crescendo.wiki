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
| ~~[Phoenix Tuner](https://store.ctr-electronics.com/software/)~~ | ~~[Phoenix Tuner X in Microsoft App Store](https://apps.microsoft.com/detail/9NVV4PWDW27Z)~~ | ~~Robot bringup station~~ |
| ~~[Phoenix FRC Installer](https://docs.ctr-electronics.com/)~~ | ~~[Phoenix FRC Installer 64-bit 2024](https://github.com/CrossTheRoadElec/Phoenix-Releases/releases/download/v24.1.0/Phoenix-Offline_v24.1.0.exe)~~ | ~~Robot bringup station~~ |
| [REV Hardware Client](https://docs.revrobotics.com/rev-hardware-client/gs/install) | [REV Hardware Client 64-bit 1.6.2](https://github.com/REVrobotics/REV-Software-Binaries/releases/download/rhc-1.6.2/REV-Hardware-Client-Setup-1.6.2.exe) | Robot bringup station |
| [Limelight Finder](https://limelightvision.io/pages/downloads) | [Limelight Finder Tool 64-bit 1.0.1](https://downloads.limelightvision.io/software/LimelightFinderSetup1_0_1.exe) | Robot bringup station |
| [FRC Game Tools](https://www.ni.com/en/support/downloads/drivers/download.frc-game-tools.html#500107) | [FRC Game Tools 64-bit 2024](https://packages.wpilib.workers.dev/game-tools/ni-frc-2024-game-tools_24.0.0_offline.iso) | Driver station |

See the [WPILib documentation on Installing the Software](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/index.html) for additional support.

Installing notes: To flash a Roborio 2 point O you need to follow different steps. Remove the SD card from the Roborio and flash it using balena etcher then use the Roborio imaging tool to update the team number.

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

