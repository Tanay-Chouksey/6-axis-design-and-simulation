# 6-axis-design-and-simulation
Designed and simulated a full 3D parametric CAD model of a 6-axis articulated industrial robotic arm using CATIA v5 (Part Design &amp; Assembly Design workbenches). 


![6-Axis Robot Kinematic Simulation](motion.gif)

---

##  Project Overview

This project focuses on the parametric design and dynamic motion simulation of a 6-axis articulated industrial robotic arm. Beyond manual kinematics driving, this project integrates custom **VBScript automation (CATIA V5 Macros)** to control joint values programmatically, mimicking real-world industrial robot controllers (e.g., KUKA, ABB, FANUC).

### Key Highlights:
* **CAD Design & Assembly:** Parametric 3D modeling of structural links, base, wrist assembly, and end-effector components in CATIA V5.
* **DMU Kinematics Workbench:** Configured revolute/cylindrical joints, defined angular constraints, and established degrees of freedom (DOF).
* **VBScript Motion Automation:** Wrote custom macro automation scripts (`.catvbs`) to execute multi-axis sequential and simultaneous joint trajectories.
* **Workspace & Clearance Analysis:** Conducted joint limit checks and kinematic sweep analyses to verify collision-free motion profiles.

---

##  Tools & Technologies Used

* **CAD Software:** CATIA V5 (Part Design, Assembly Design, DMU Kinematics)
* **Scripting Language:** VBScript / CATIA V5 Automation API
* **Simulation:** DMU Kinematics Mechanism & Multi-step Command Arrays

---

## Joint Motion Specifications

The robotic arm parameters and script motion sequence executed in `motion.gif`:

| Joint Index | Command Name | Motion Profile / Angle | Motion Type |
| :--- | :--- | :--- | :--- |
| **Joint 1** | `Command.1` | $0^\circ \rightarrow 90^\circ$ | Base Rotation (Sequential) |
| **Joint 2** | `Command.2` | $0^\circ \rightarrow -40^\circ$ | Shoulder Pitch (Sequential) |
| **Joint 3** | `Command.3` | $0^\circ \rightarrow -9^\circ$ | Elbow Pitch (Sequential) |
| **Joint 4** | `Command.4` | $0^\circ \rightarrow 90^\circ$ | Wrist Roll (Sequential) |
| **Joint 5** | `Command.5` | $0^\circ \rightarrow 60^\circ$ | Wrist Pitch (Sequential) |
| **Joint 6** | `Command.6` | $0^\circ \rightarrow 180^\circ$ | Wrist Yaw (Sequential) |
| **Joint 7 & 8** | `Command.7` & `Command.8` | $0^\circ \rightarrow 30^\circ$ | End-Effector / Gripper (**Simultaneous**) |

---



