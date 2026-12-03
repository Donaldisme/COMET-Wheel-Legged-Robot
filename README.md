# COMET — Coupled Operation and Mobility with Embodied Tail

![DOF](https://img.shields.io/badge/Actuated%20DOF-13%20(2x4%20Wheel--Leg%20%2B%205--DOF%20Arm)-1f6feb)
![Simulation](https://img.shields.io/badge/Physics-MuJoCo%20Whole--Body%20Dynamics-orange)
![Control](https://img.shields.io/badge/Controller-LQR%20Baseline%20%2F%20WBC-2ea44f)
![Hardware](https://img.shields.io/badge/Prototype-3D--Printed%20%2B%20Hub%20Motors-blueviolet)
![License](https://img.shields.io/badge/license-MIT-blue)

**COMET** (*Coupled Operation and Mobility with Embodied Tail*) is a 13-DOF wheeled-legged mobile manipulation robot designed around a unified **arm-as-tail** paradigm. Rather than treating manipulation and dynamic balance as separate subsystems — or adding deadweight dedicated balancing tails — COMET repurposes its 5-DOF upper-body robotic manipulator as an active inertial appendage for angular-momentum compensation during agile locomotion and external disturbances.

> **Full 65-Page Technical Report (Kinematics, Velocity Jacobians, Whole-Body Dynamics & LQR Formulation):**
> [docs/COMET_Technical_Report.pdf](docs/COMET_Technical_Report.pdf)

---

<p align="center">
  <img src="docs/assets/comet-hero-render.jpg" alt="COMET Wheel-Legged Mobile Manipulator 3D Concept Render" width="760">
</p>

## Core Innovation: Functional Redundancy ("Arm-Tail Unification")

Conventional wheeled-biped mobile manipulators suffer from pitch instability under payload changes or aggressive accelerations, while dedicated robotic tails consume mass and power budgets without contributing to task execution. COMET resolves this trade-off through **active functional redundancy**:

- **Lower Body (2 × 4-DOF Wheel-Legged Chassis)**: Combines high flat-ground efficiency of direct-drive hub wheels with articulated hip-yaw, hip-pitch, hip-roll, and knee joints for terrain compliance, variable ride height, and center-of-mass regulation.
- **Upper Body (5-DOF Dual-Purpose Arm-Tail)**: Acts as an articulated grasping manipulator during stationary/quasi-static tasks and transitions smoothly into a bio-inspired inertial tail that generates counter-torques to reject external pitch/roll perturbations.
- **Whole-Body Dynamics & LQR Baseline**: Formulates coupled multi-body kinematics, velocity Jacobians, and linearized state-space dynamics in **MuJoCo**, validated with an interpretable **Linear Quadratic Regulator (LQR)** baseline engineered for future hybrid and reinforcement-learning (RL) policy transfer.

---

## Mechanical & Kinematic Architecture

| Subsystem | Configuration | Key Roles |
| :--- | :--- | :--- |
| **Lower Body (Left & Right Legs)** | 4-DOF per leg (`Hip-Yaw`, `Hip-Pitch`, `Hip-Roll`, `Knee` + `Hub Wheel`) | Dynamic ride-height control, non-holonomic wheel propulsion, posture recovery |
| **Upper Body Manipulator** | 5-DOF articulated arm + parallel gripper | Object manipulation + active inertial tail for angular momentum compensation |
| **Total Active Degrees of Freedom** | **13 Active DOF** | Strongly coupled whole-body loco-manipulation |
| **Simulation & Control Stack** | MuJoCo physics + LQR state-feedback baseline | High-fidelity contact modeling, disturbance rejection, sim-to-real testbed |

<p align="center">
  <img src="docs/assets/leg-biomechanical-architecture.jpg" alt="Biomechanical Leg Joint Architecture" width="48%">
  <img src="docs/assets/cad-orthographic-views.jpg" alt="COMET Multi-View CAD Blueprint" width="48%">
</p>

<p align="center">
  <img src="docs/assets/kinematic-joint-coordinates.jpg" alt="Generalized Coordinate Definitions on Physical Prototype" width="44%">
  <img src="docs/assets/mujoco-simulation.jpg" alt="MuJoCo Articulated Dynamics Simulation" width="52%">
</p>

---

## Physical Prototype Gallery

The physical experimental platform integrates custom 3D-printed structural links, high-torque hub wheel motors, articulated knee/hip actuators, and the rear-mounted 5-DOF orange manipulator arm:

<table>
  <tr>
    <td width="50%"><img src="docs/assets/prototype-front-chassis.jpg" alt="Front Wheel-Legged Chassis"></td>
    <td width="50%"><img src="docs/assets/prototype-side-profile.jpg" alt="Side Profile with Articulated Leg and Arm"></td>
  </tr>
  <tr>
    <td align="center"><em>Front chassis & dual hub-motor assembly</em></td>
    <td align="center"><em>Side profile showing leg linkage & rear arm-tail</em></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/prototype-5dof-arm-tail.jpg" alt="5-DOF Dual-Purpose Manipulator Arm"></td>
    <td width="50%"><img src="docs/assets/prototype-standing-stance.jpg" alt="Full Standing Stance Assembly"></td>
  </tr>
  <tr>
    <td align="center"><em>5-DOF manipulator / inertial tail detail</em></td>
    <td align="center"><em>Full standing stance with extended lower-body legs</em></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/prototype-hub-motors.jpg" alt="Direct-Drive Hub Motors"></td>
    <td width="50%"><img src="docs/assets/prototype-bench-integration.jpg" alt="Benchtop Electronics and Assembly"></td>
  </tr>
  <tr>
    <td align="center"><em>Hub motor mounting & compliant leg brackets</em></td>
    <td align="center"><em>Benchtop mechanical & electrical integration</em></td>
  </tr>
</table>

---

## Technical Report Highlights

The accompanying [65-page technical report](docs/COMET_Technical_Report.pdf) covers:

1. **System Overview & Mechanical Design** — Geometric dimensions, joint axis conventions, structural trade-offs, and embedded compute integration.
2. **Position & Velocity Kinematics** — Whole-body kinematic coupling, wheel-base non-holonomic constraints, and manipulator Jacobian interpretation for inertial tail compensation.
3. **Whole-Body Dynamic Modeling & LQR Control** — Reduced-order coupled dynamics derivation, LQR gain synthesis, and disturbance-recovery validation in MuJoCo.
4. **Roadmap to Hybrid & RL Control** — Designing the physical and simulated state spaces for sim-to-real reinforcement learning transfer.

---

## Author

**Don Lou (Lou Sio Tong)** — Electromechanical Engineering, Macau.
