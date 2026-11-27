# Affordable End-to-End Robotics Learning Platform

**Build. Understand. Simulate. Learn.**

From mechanical design and fabrication to tactile perception, physics simulation, robot learning, and real-world deployment.

An independent student-led project at the Georgia Institute of Technology.

---

## Overview

Robotics combines mechanical engineering, electronics, computer science, physics simulation, and artificial intelligence. However, the high cost and technical complexity of robotic systems create significant barriers for students interested in hands-on robotics education and research.

Our goal is to develop an affordable, modular, and reproducible robotics learning platform that enables students to experience the entire robotics development pipeline.

Rather than relying on expensive commercial robotic systems, we aim to combine accessible manufacturing methods, established open-source research designs, and student-developed hardware and software.

We want students to have the opportunity not only to use robots, but also to understand how robots are designed, manufactured, controlled, simulated, and trained.

## Core Objectives

- Reduce the financial and technical barriers to robotics education.
- Develop an affordable robotic arm and dexterous robotic hand.
- Make contact-rich robotic experimentation accessible through low-cost tactile sensing.
- Extend the platform toward affordable visual and visual-tactile perception.
- Connect physical robotic systems with physics simulation and machine learning.
- Enable students to collect data, train their own models, and evaluate them on physical robots.
- Share reproducible hardware designs, software, fabrication guides, and educational resources.

## End-to-End Learning Pipeline

```mermaid
flowchart TD
    A[Mechanical Design] --> B[Hardware Fabrication]
    B --> C[Electronics and Sensor Integration]
    C --> D[Robot Control and ROS 2]
    D --> E[Data Collection]
    D --> F[Physics Simulation]
    E --> G[Machine Learning]
    F --> G
    G --> H[Real-World Deployment]
    H --> I[Experimental Evaluation]
    I --> E
    I --> F
```

Our primary contribution is not an individual hardware component, but an integrated and accessible learning environment covering the complete robotics development process.

## Proposed System

### 1. Custom Robotic Arm

We plan to independently design and manufacture a modular six-degree-of-freedom robotic arm using accessible manufacturing facilities and integrated robotic actuators.

The mechanical structure will be developed using SolidWorks, CNC machining, waterjet cutting, and 3D printing.

Proposed design targets:

| Specification | Target |
|---|---|
| Degrees of freedom | 6 |
| Reach | Approximately 500–600 mm |
| Payload | 1.5–2 kg, including the robotic hand |
| Actuator control | Position, velocity, and torque |
| Mechanical structure | Aluminum and 3D-printed components |
| Communication | CAN Bus |

These specifications are preliminary design targets and will be evaluated through actuator selection, structural analysis, thermal analysis, and physical testing.

### 2. Dexterous Robotic Hand

The robotic hand will be based on the LEAP Hand V1 Lite design.

- 16 independently actuated joints.
- Affordable and accessible fabrication.
- Custom wrist integration.
- Support for grasping and dexterous manipulation.
- Integration with distributed tactile sensors.

Reference: https://v1.leaphand.com/

### 3. Distributed Tactile Sensing

We plan to reproduce and adapt the eFlesh magnetic tactile sensing system.

The sensing system uses deformable 3D-printed TPU structures with embedded magnets and magnetometer-based measurements.

Our initial development will focus on:

- Reproducing the original eFlesh sensor.
- Manufacturing and assembling the 5X ReSkin magnetometer PCB.
- Developing sensor data acquisition software.
- Calibrating magnetic measurements against physical contact.
- Evaluating sensing accuracy and repeatability.
- Integrating tactile sensors across finger segments and the palm.

The initial PCB batch is planned to contain 20 assembled sensor boards.

Each board contains five three-axis MLX90393 magnetic sensors, providing 15 magnetic measurement channels.

Final sensor placement and sensor geometry will depend on mechanical compatibility, magnetic interference, and experimental validation.

References:

- eFlesh: https://e-flesh.com/
- ReSkin: https://github.com/raunaqbhirangi/reskin_sensor

### 4. Visual Perception — Future Extension

In later development stages, we plan to incorporate affordable RGB or RGB-D cameras.

Potential research and educational applications include:

- Object recognition and localization.
- Spatial perception.
- Vision-based robotic manipulation.
- Visual-tactile sensor fusion.
- Multimodal robot learning.

Vision integration is a future extension rather than a requirement for the initial tactile-enabled prototype.

### 5. Robot Control and Data Acquisition

We plan to develop a modular ROS 2-based software framework for communication, control, and synchronized data collection.

Planned functionalities include:

- Robotic arm and hand control.
- Joint-state monitoring.
- Actuator command interfaces.
- Tactile sensor integration.
- Synchronized interaction data collection.
- Future visual sensor integration.
- Experimental data recording and visualization.

### 6. Physics Simulation

We aim to develop simulation models corresponding to the physical robotic system.

Our initial simulation environment will be based on MuJoCo, with future extensions to other simulation frameworks where appropriate.

Research and educational objectives include:

- Robot kinematics and dynamics.
- Contact and friction modeling.
- Rigid and deformable object interactions.
- Comparison between simulated and real-world behavior.
- Neural physics simulation.
- Physical world models.
- Simulation-to-reality validation.

### 7. Robot Learning

The platform will provide an environment for students to develop and evaluate their own learning-based robotic systems.

Potential learning tasks include:

- Joint control.
- Contact detection.
- Tactile force estimation.
- Object grasping.
- Dexterous manipulation.
- Physical dynamics prediction.
- Learning-based control.
- Sim-to-real learning.
- Visual-tactile learning.

The platform is intended to support different learning algorithms rather than depend on a single machine learning architecture.

## System Architecture

```mermaid
flowchart TB
    subgraph Hardware
        A[Custom 6-DOF Robotic Arm]
        B[16-DOF Dexterous Hand]
        C[Distributed Tactile Sensors]
        D[Vision Sensors - Future]
    end

    A <--> E[ROS 2 Control and Communication]
    B <--> E
    C --> E
    D --> E

    E --> F[Data Acquisition]
    E <--> G[Physics Simulation]
    F --> H[Robot Learning]
    G <--> H
    H --> I[Learned Controller or Policy]
    I --> E
```

## Development Roadmap

### Phase 1 — Tactile Sensor Development

- [ ] Manufacture the 5X ReSkin PCBs.
- [ ] Assemble the magnetic tactile sensors.
- [ ] Fabricate TPU sensor structures.
- [ ] Develop sensor data acquisition software.
- [ ] Perform force calibration and sensing validation.

### Phase 2 — Robotic Arm and Hand Development

- [ ] Finalize robotic actuator selection.
- [ ] Develop robotic arm CAD models.
- [ ] Perform torque and structural analysis.
- [ ] Manufacture mechanical components.
- [ ] Assemble the robotic arm.
- [ ] Fabricate and assemble the dexterous hand.

### Phase 3 — Hardware and Software Integration

- [ ] Develop actuator communication interfaces.
- [ ] Establish ROS 2 robot control.
- [ ] Integrate the robotic arm and hand.
- [ ] Integrate distributed tactile sensors.
- [ ] Develop synchronized data collection.
- [ ] Validate mechanical and electrical safety.

### Phase 4 — Physics Simulation and Robot Learning

- [ ] Develop URDF and simulation models.
- [ ] Establish robot dynamics and contact simulation.
- [ ] Compare simulated and physical behavior.
- [ ] Develop initial grasping experiments.
- [ ] Develop tactile-assisted learning examples.
- [ ] Conduct initial sim-to-real experiments.

### Phase 5 — Visual-Tactile Learning

- [ ] Integrate affordable vision sensors.
- [ ] Develop multimodal data collection.
- [ ] Explore visual-tactile perception.
- [ ] Investigate contact-rich manipulation.
- [ ] Extend experiments toward deformable object interactions.

### Phase 6 — Educational Resources

- [ ] Publish mechanical designs.
- [ ] Publish component lists and cost analysis.
- [ ] Document fabrication and assembly.
- [ ] Develop sensor calibration tutorials.
- [ ] Publish robot control and simulation examples.
- [ ] Develop robot learning tutorials.
- [ ] Share experimental results and technical limitations.

## Planned Repository Structure

The repository will be organized as development progresses.

```text
affordable-robotics-learning-platform/
│
├── hardware/
│   ├── robotic_arm/
│   ├── dexterous_hand/
│   ├── tactile_sensors/
│   ├── electronics/
│   └── vision/
│
├── firmware/
│   ├── tactile_sensing/
│   └── actuator_interfaces/
│
├── ros2/
│   ├── robot_description/
│   ├── robot_control/
│   └── sensor_drivers/
│
├── simulation/
│   ├── mujoco/
│   └── physics_models/
│
├── learning/
│   ├── perception/
│   ├── dynamics/
│   └── manipulation/
│
├── datasets/
├── experiments/
├── tutorials/
├── documentation/
├── media/
└── README.md
```

## Team

### Minseo Kim — Computer Science

Georgia Institute of Technology  
B.S. in Computer Science / Incoming M.S. in Computer Science

Research interests and experience:

- Neural physics simulation.
- Robot simulation.
- Physical world models.
- Diffusion and flow matching.
- Optimal transport.
- Computer graphics and 3D reconstruction.
- Machine learning.

Project responsibilities:

- Robot control software.
- Sensor data acquisition and processing.
- Physics simulation.
- Machine learning and robot learning.
- Sim-to-real experimentation.
- Educational software development.

LinkedIn: https://www.linkedin.com/in/minseo-kim-space/

### Sihyun Kim — Mechanical Engineering

Georgia Institute of Technology  
B.S./M.S. in Mechanical Engineering

Research and engineering experience:

- Robotic manipulator design.
- Structural analysis and finite element analysis.
- UAV structural design.
- Suspension engineering.
- Mechatronics and mechanical fabrication.
- Certified SOLIDWORKS Professional (CSWP).

Project responsibilities:

- Mechanical CAD design.
- Actuator selection and integration.
- Structural analysis and optimization.
- Manufacturing and assembly.
- Mechanical and hardware testing.
- Experimental validation.

LinkedIn: https://www.linkedin.com/in/sihyun-kim715/

## Educational Impact

We aim to make robotics and physical AI experimentation accessible to students who may not have access to expensive research-grade robotic systems.

Students will be able to use the platform to learn how to:

- Design and manufacture robotic hardware.
- Integrate electronics and perception systems.
- Develop robotic control software.
- Collect and process physical interaction data.
- Model physical systems in simulation.
- Train machine learning models.
- Evaluate learned behaviors on physical robots.

Our long-term vision is to create an accessible and extensible educational platform that students can reproduce, modify, and improve for their own learning and research objectives.

## Cost and Accessibility

Affordability is a central design objective of this project.

We intend to document:

- Actual component costs.
- Manufacturing and assembly costs.
- Required fabrication tools.
- Alternative hardware configurations.
- Maintenance and replacement costs.
- Technical challenges and limitations.

We also intend to distinguish the cost of the robotic platform itself from optional equipment and future research extensions.

Final cost estimates will be published following hardware procurement and prototype validation.

## Current Project Status

**Design and component procurement stage.**

Current activities include:

- System architecture development.
- Robotic actuator research and selection.
- Tactile sensor PCB procurement.
- Mechanical design preparation.
- Software and simulation environment preparation.
- Exploration of academic and industry sponsorship opportunities.

The integrated robotic platform has not yet been completed. All proposed capabilities remain subject to fabrication and experimental validation.

## Sponsorship and Collaboration

We welcome collaboration with academic institutions, hardware manufacturers, electronic component suppliers, and the robotics research community.

Potential areas of collaboration include:

- Robotic actuators and control hardware.
- PCB manufacturing and assembly.
- Electronic component procurement.
- Tactile and visual sensing.
- Edge AI hardware.
- Mechanical fabrication.
- Robotics education.
- Physics simulation and physical AI research.

Confirmed contributions will be acknowledged according to their actual scope and agreed sponsorship conditions.

## References and Acknowledgments

This project builds upon existing research, hardware designs, and software frameworks.

- [LEAP Hand](https://v1.leaphand.com/)
- [eFlesh Magnetic Tactile Sensing](https://e-flesh.com/)
- [ReSkin](https://github.com/raunaqbhirangi/reskin_sensor)
- [Seeed reBot DevArm](https://github.com/Seeed-Projects/reBot-DevArm)
- [ROS 2](https://www.ros.org/)
- [MuJoCo](https://mujoco.org/)
- [PyTorch](https://pytorch.org/)
- [Georgia Tech Invention Studio](https://inventionstudio.gatech.edu/)

All third-party designs and software remain subject to their respective licenses.

## License

The licensing terms for our original hardware designs, software, and educational materials will be established as development progresses.

Third-party materials will retain their original licenses.

---

**Build. Understand. Simulate. Learn.**

Making robotics education and physical AI research more accessible to students.
