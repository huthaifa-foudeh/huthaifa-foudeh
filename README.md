# Huthaifa Foudeh

Final-year Mechanical Engineering student at Jordan University of Science and Technology, working on autonomous mobile robots across the full stack — mechanical design, drivetrain and power electronics, embedded control, and ROS 2.

I build hardware and I debug it. Most of what is here is documented from real machines, not tutorials.

**Graduating February 2027.** Looking for hands-on robotics / autonomous systems / R&D work.

---

### Experience

- **Operations developer (contract)**, Madarat United for Logistics Services, Jeddah · May–Jun 2026
  Order and transport management system in Google Apps Script for daily logistics operations; each run cut from about 7 s to under 0.5 s.
- **Mechanical project engineer (HVAC)**, Hawakom for HVAC Systems, Amman · Feb–Sep 2025
  HVAC proposals from client requirements, mechanical layouts in CAD, and on-site installation.
- **Robotics developer & mechanical designer**, Autonomous Platforms Lab (APL), JUST · Jul 2023–Aug 2024
  The tracked platform below.

---

### What I've built

**[Tracked Robotic Platform — designed for a 350 kg payload](https://github.com/huthaifa-foudeh/apl-tracked-platform)**
A four-corner tracked ground platform at the Autonomous Platforms Lab, JUST. I designed the chassis around standard steel tube stock, paired salvaged hoverboard hub motors back-to-back to double drive torque, CNC-machined the sprockets that carry the tracks, built the wiring harness by hand, and validated joystick differential mixing on a low-power LED rig before energising the drivetrain. Halted when funding ended — the built work and the unbuilt plan are documented separately.

**[Autonomous Four-Wheeled Vehicle](https://github.com/huthaifa-foudeh/rover-ws)** — graduation project
ROS 2 Jazzy and Gazebo Harmonic simulation workspace. Environment bring-up and a YAML-configured `ros_gz_bridge` translating `/cmd_vel` between ROS 2 and Gazebo, verified by teleoperation. Reinforcement learning control in PyTorch is next.

**[Gazebo Harmonic — gz-transport discovery fix](https://github.com/huthaifa-foudeh/gazebo-gz-transport-fix)**
Gazebo froze on startup with every symptom pointing at the GPU. It was UDP multicast discovery failing on the loopback interface. Root-caused from the transport log, fixed, and automated as a systemd unit. Written up because the problem is common and the documentation is not.

**[Servo bracket — dual-support mount](https://github.com/huthaifa-foudeh/servo-bracket-dual-support)**
A printed bracket that adds a second pivot opposite a servo's output shaft, taking the bending moment off the gearbox. Four parts, no fasteners: a slide-in arc retains the shaft and a wedge locks it.

**[Toyota Cressida parts](https://github.com/huthaifa-foudeh/toyota-cressida-headlamp-bearing)** — design jobs
Replacement parts for a customer's 1985 Cressida, rebuilt from caliper measurements of broken originals in parametric OpenSCAD. The headlamp adjuster bearing (the ball socket of the aiming screw) prints in PETG without supports, takes standard M6 hardware fitted after printing, and was printed, tested and delivered; it is also on [Printables](https://www.printables.com/model/1912847) and [Thingiverse](https://www.thingiverse.com/thing:7434673). The front seat headrest plate comes as an exact copy, a reinforced version and a fit-check frame; the first fit check confirmed every hole and slot.

**[ODROID-M1 NAS case](https://github.com/huthaifa-foudeh/odroid-m1-nas-case)**
An enclosure for the ODROID-M1 that also holds a 2.5" drive and a 60 mm fan. The board sits on posts under its stock heatsink with no screws through it, and every part prints without supports. Checked in CAD, not printed yet. Also on [Thingiverse](https://www.thingiverse.com/thing:7431704).

**[Cookie vending machine controller](https://github.com/huthaifa-foudeh/digital-logic-cost-optimization)**
K-map minimisation, then five realisation strategies costed against real IC prices. Three of them need the same package count — only per-family costing finds the cheapest build.

**[attlog-to-excel](https://github.com/huthaifa-foudeh/attlog-to-excel)**
Turns a fingerprint attendance reader's raw log into one payroll-ready Excel sheet: in, out and hours per day for every employee, with weekly totals. Python, pandas, openpyxl.

---

### Tools

`ROS 2 Jazzy` · `Gazebo Harmonic` · `Python` · `C++` · `PyTorch` · `SolidWorks` · `OpenSCAD` · `ESP32` · `Arduino` · `Raspberry Pi` · `Google Apps Script` · `Ubuntu` · `Git` · `FDM printing`

### Currently learning

Reinforcement learning for continuous control — PPO, reward shaping, and the gap between a policy that works in simulation and one that survives contact with hardware.

---

📍Jeddah, Saudi Arabia · [Website](https://huthaifa-foudeh.github.io) · [LinkedIn](https://www.linkedin.com/in/huthaifa-foudeh/) · huthaifa.foudeh@gmail.com
