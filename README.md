# 🤖 FRC Test Code (2023 Charged Up)

Java test and prototype repository for a **2023 Charged Up** FIRST Robotics Competition (FRC) robot using WPILib command-based code, **YAGSL** swerve configs, **PathPlanner** (`SwerveAutoBuilder`), and **PhotonVision**.

![Java](https://img.shields.io/badge/Java-11-orange?logo=openjdk)
![WPILib](https://img.shields.io/badge/FRC-2023%20Charged%20Up-blue)
![License](https://img.shields.io/badge/License-GPL--3.0-green)

---

## 📌 What's Inside

- **Swerve & Auton (2023):** YAGSL JSON configs (`swervedrive.json`, module JSONs), Pigeon 2 IMU (`ID: 6`), and PathPlanner `.path` routines (`Score 1 Mobility`, `Score 1 Mid Balance`, `Score 2 No-Cable Mobility`, `Score 2 No-Cable Balance`, `Score 3 No-Cable Mobility`, `Score 2 Cable Mobility`).
- **Vision:** `PhotonCamera` (`OV5647`) and `PhotonPoseEstimator` with AprilTag field layout.
- **Mechanisms:** `Arm` and `Elevator` (`CANSparkMax` + `ProfiledPIDController`), `Intake`, `LEDs`, and `Superstructure` command wiring (`RobotYK.java`).
- **Legacy / Scratch Code:** `Robot.java` also contains experimental/legacy snippets (Phoenix v5 `TalonSRX`/`VictorSPX`, PWM `Spark`, `Compressor`/`DoubleSolenoid` hooks) alongside command-based classes; `DriveTrain.java` is currently an empty placeholder.

---

## 📂 Project Structure

| Path | Notes |
| :--- | :--- |
| `src/main/java/frc/robot/` | `Robot.java`, `RobotYK.java`, `RobotContainer.java`, `Constants.java`, `Main.java` |
| `.../auton/Autos.java` | PathPlanner `SwerveAutoBuilder`, event markers, and `SendableChooser` |
| `.../commands/` | `AutoDrop.java`, `DriveToPose.java`, `Autos.java`, `ExampleCommand.java` |
| `.../subsystems/` | `Arm`, `Elevator`, `Intake`, `Swerve`, `Vision`, `LEDs`, `Superstructure`, `DriveTrain` |
| `src/main/deploy/swerve/` | YAGSL drive, controller, and module JSON files |
| `src/main/deploy/pathplanner/` | 2023 Charged Up autonomous `.path` files |
| `examples/` | `mk3-minibot` and `mk3-testchassis` reference folders |
| `vendordeps/` | 2023-era vendor dependency JSONs |

---

## ⚙️ Configured Constants & Hardware Notes

| Component | Configured Details |
| :--- | :--- |
| **IMU** | Pigeon 2 (`CAN ID: 6`, `invertedIMU: false`) |
| **Swerve Sample (`backleft.json`)** | Spark MAX drive (`16`) & angle (`15`), CANCoder (`3`), `maxSpeed: 14.5` |
| **Elevator** | 2× `CANSparkMax` (`CAN 17, 18`), quadrature encoder (`DIO 0, 1`), bottom limit switch |
| **Arm** | 2× `CANSparkMax` (`CAN 19, 20`), duty-cycle absolute encoder |
| **Intake** | Motor `CAN ID: 21` (controller type not explicitly specified in `Constants.java`) |
| **Vision** | `OV5647` camera via PhotonVision |

---

## 📦 Vendor Dependencies

- NavX, PathplannerLib, Phoenix (v5), REVLib, SdsSwerveLib, WPILibNewCommands, PhotonLib, PlayingWithFusion (2023), YAGSL

---

## 🚀 Getting Started

1. Clone the repository and open it in VS Code with the **2023 WPILib** toolchain (**OpenJDK 11**, per `jitpack.yml`).
2. Confirm deploy assets in `src/main/deploy/` (`swerve/`, `pathplanner/`) match your robot.
3. Build or deploy via GradleRIO / WPILib commands:
   ```bash
   ./gradlew build
