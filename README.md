# Manufacturing Orchestration Studio (MOS)

**A personal engineering workbench for mechatronics and automation: robot cell design, offline programming, PLC code, digital twin and HMI / SCADA in one desktop application.**

*Formerly ManufacturingOS (the repository name). The new name says what it is: a studio that designs, simulates and orchestrates a production system. It is not an embedded operating system.*

I am a mechatronics / automation engineer. MOS is the tool I am building so that one person can work through a whole automation problem in one place, instead of switching between a robot simulator, a PLC IDE, a CAD viewer, an HMI editor and a spreadsheet.

Design a robotic cell, plan the motion, verify it against collisions and the cell's signals, then export a program that runs on the real controller (FANUC / KUKA / Yaskawa / ABB / Universal Robots / Doosan / Hyundai). The same model also produces the PLC code, the cycle time, a cost estimate, the layout drawing and the operator screens for the machine.

> **Status.** Solo project, about 190,000 lines of C++17 plus about 60,000 lines of tests. The source code is private; this page is a technical overview and development log. Output is validated against the vendors' own simulators (see [Validation](#validation)). Tests on physical hardware are the next milestone and are **not done yet**. Everything below that says "validated" means "validated in a simulator or virtual controller".

### Videos

[![MOS: a 62 m body line with 19 robots, simulated and verified](media/mos_loop.gif)](https://youtu.be/tIkrqrH32L0)

Screen recordings of the application, with English captions and no voice-over ([playlist](https://www.youtube.com/playlist?list=PLKw1FTcD--WY)). Sped-up parts are marked on screen;
values typed in as example inputs are labelled as such.

| [![Overview](media/thumb_video0.jpg)](https://youtu.be/tIkrqrH32L0) | [![Robotic welding](media/thumb_video1.jpg)](https://youtu.be/x_7SZ_XZD_4) | [![Body line and HMI / SCADA](media/thumb_video2.jpg)](https://youtu.be/BhIGWgXaBNo) |
|:--:|:--:|:--:|
| **[Overview](https://youtu.be/tIkrqrH32L0)** · 1:37 | **[Robotic welding, end to end](https://youtu.be/x_7SZ_XZD_4)** · 6:48 | **[Body line, live HMI / SCADA](https://youtu.be/BhIGWgXaBNo)** · 2:02 |
| [![Machine tending and PLC](media/thumb_video3.jpg)](https://youtu.be/1NRFLn9z1lw) | [![Analysis, cost and drawing](media/thumb_video4.jpg)](https://youtu.be/KopW4ScypLs) | [![CAD import wizards](media/thumb_video5.jpg)](https://youtu.be/ZX41EwejNbs) |
| **[Machine tending, PLC code](https://youtu.be/1NRFLn9z1lw)** · 2:38 | **[Throughput, cost, BOM, drawing](https://youtu.be/KopW4ScypLs)** · 2:40 | **[Bring your own CAD: import wizards](https://youtu.be/ZX41EwejNbs)** · 3:52 |

### At a glance

- **C++17** desktop application (Qt 5, VTK 9, ROS 2 / MoveIt 2 as libraries), built on Linux and natively on Windows, with a Windows installer.
- **7 robot brands**: program export and read-back for FANUC, KUKA, ABB, Yaskawa, Universal Robots, Doosan and Hyundai.
- **Checked in the vendors' own tools**: FANUC ROBOGUIDE, ABB RobotStudio, Universal Robots URSim, Doosan DRCF, CODESYS.
- **Industrial stack**: IEC 61131-3 Structured Text interpreter and code generator (Siemens SCL, CODESYS / TwinCAT), PLCopen motion, OPC UA, EtherNet/IP, Modbus TCP, an HMI / SCADA designer with its own panel runtime.
- **Simulation and analysis**: in-process motion planning, time-synchronized collision checking, a discrete-event line model with Monte Carlo throughput analysis, cycle times calibrated against the vendor simulators.
- **150+ automated test programs**, all headless, run in parallel (all passing at the last full run).

---

## Scope and design principles

**One model, every output.** The goal is a single environment where an automation engineer can design a production system, simulate it until the result is right, and then take everything the installation needs from the same model: the robot programs, the PLC code, the signal and wiring lists, the safety settings, the layout and the bill of materials.

- **Not only robot arms.** Robot cells are the most mature part. Around them: conveyors and lines, real machines imported from their STEP files (servo, VFD, pneumatic and hydraulic axes, sensors, I/O), operators, PLC logic and operator panels, all in the same model.
- **The hardware brand does not matter.** Robots get their native program through a post-processor. PLC code is generated as Siemens SCL or CODESYS / TwinCAT (PLCopen XML) from one control program, and is checked in the vendor's virtual controller wherever one is available, the same way the robot output is checked in ROBOGUIDE, RobotStudio and URSim.
- **Simulate, then deploy.** No step stays purely visual: what is simulated is compiled to something that can run on the target hardware (robot program, PLC code, I/O mapping, handshakes).
- **No invented numbers.** Friction, efficiencies, safety factors, failure rates, door times and prices come from the user or the datasheet. When a value is missing, the tool lists what is missing instead of guessing. Cycle-time estimates are deliberately kept on the safe side.
- **Built to be driven by an AI, too.** The whole model (layout, programs, signals, PLC code) is structured data with headless verification, so an assistant can operate it the way an engineer does. The assistant cannot send anything to a real robot.
- **Design toward the installation (future work).** Drive sizing, electrical panel design, circuit diagrams and panel layout are designed but parked until the hardware side is proven. The tool is meant to calculate and draw; a licensed engineer signs.

---

## What it does

```
 CAD / robot library ──► Cell layout ──► Weld seams ──► Motion plan ──► Verification ──► Controller program
   STEP · STL · GLB       robots, rails,    auto-detect     MoveIt 2       collisions,       FANUC .LS
   URDF · vendor CAD      gantries,         or pick on      (in-process)   reach, zones,     KUKA .src/.dat
   import wizards         positioners,      the model                      signals, PLC,     Yaskawa .JBI
                          conveyors, fences                                cycle time        ABB .mod/.modx · UR .script
                                                                                             Doosan .drl · Hyundai .job
                                                                                             + setup notes
                                       ◄── Read back from the controller (all 7 brands) ──┘
                                                           │
                                                           └──► HMI / SCADA screens ──► MOS Panel on the shop floor
                                                                (OPC UA · EtherNet/IP · Modbus TCP)
```

### Cell design
- Industrial robot library (FANUC, KUKA, ABB, Yaskawa Motoman, Universal Robots, Doosan, Hyundai and more), tools attached at runtime with their TCP.
- **Import wizards** for vendor CAD, so the user brings the real models ([video](https://youtu.be/ZX41EwejNbs)):
  - **robots** from STEP or RobotStudio GLB: links, joint axes and zero pose are suggested from the geometry and checked against the datasheet reach;
  - **tools** (torches, grippers): units, orientation, nozzle / TCP suggestion;
  - **mechanisms** (gantries, positioners): axes found from the contact geometry, multi-solid STEP files split, fused parts cut with one click;
  - **machines** with their drives, sensors and I/O (see *Real machines* below), and **real conveyor CAD** as a visual skin over the parametric conveyor flow.
- Large assemblies are handled as an **assembly tree** (pick a sub-assembly with one click). A STEP file read once is cached: reading
  an 80 MB cell model again takes 0.2 s instead of about 4 minutes.
- **Robot carriers**: linear track, column, gantry, column-and-boom. Several robots can share one carrier.
- **Positioners**: turntable, tilt-rotate, two-station (H-type), headstock-tailstock, or an imported real model.
  Workpieces mount on the table and move with it.
- **Tools**: arc welding torches, grippers (vacuum, parallel, magnet, vendor models, imported STEP) with **several TCPs on one gripper**
  that grip independently, and **spot welding guns** (parametric C and X guns, or the maker's STEP with its moving arm picked in the wizard).
- Factory elements: parametric conveyors, diverters, stoppers, sensors, operator buttons, safety fences with doors and light curtains,
  torch service stations, weld power sources, process stations (CNC / press / test bench as a black box with a cycle time), part trays
  refilled by an operator, line stations that hold a car body while robots work on it.
- **Colors and transparency** for imported parts, mechanisms, positioners and machines (door glass), color skins for robots and conveyors.

### Welding (offline programming)
*Video: [a turntable weld cell from STEP part to FANUC / KUKA / ABB program, plus track, gantry and column cells](https://youtu.be/x_7SZ_XZD_4).*

- **STEP workpiece import** with body roles (part / fixture / excluded). Fillet seams are found automatically from the geometry:
  plate intersections, plus arcs and circles such as pipe-to-plate and rim welds. Seams can also be picked by hand.
- **Batch programming from CAD**: throat size (a-dimension) suggested from the plate thickness → weld procedure (schedule + passes),
  balanced weld sequence against distortion, tack welds first.
- **Weld process**: numbered weld schedules (current, voltage, wire feed, crater), weaving, stitch welding, multi-pass,
  touch sensing (up to 3 searches per seam), arc seam tracking, torch cleaning cycles. Each is simulated, not only written to the program.
- **Torch-aware planning**: torch body collision with the part, a continuous IK chain with no wrist flips, corner strategies
  (torch lean or trim) where a seam runs into a wall, safe approach and retract points.
- **Positioner per seam**: the table angle that gives the best weld position. **Coordinated motion**: the positioner rotates while
  the robot welds circles, with weaving and tracking.
- **Multi-robot cells**: seams shared between robots, positioner-synchronized work sharing, assembly welding
  (one robot holds the part, the other tacks and welds), interlock zones generated automatically.
- **Recipes**: the operator picks a product on the HMI, the PLC sends the number, the robot runs that job. Product families that differ
  only in size can share one parametric job with register offsets.
- **Cell cycle**: operator ready / busy handshake per station, alternating two-station cycles, a job queue for multiple stations.

### Handling and machine tending
- **Pick and place / palletizing**: from a conveyor stopper or a picked point to a pallet pattern, with approach and grip checks.
- **Machine tending with a dual gripper**: take the raw part, unload the finished part from the machine, load the raw one, put the finished
  part on the output tray, with the machine's start / done signals wired. A single-TCP variant is generated too.
- **Held parts are obstacles**: while the gripper holds a part, the part itself is checked against the cell during planning.
- **Ghost gripper (manual pick and place)**: grips and drop-off points are taught by hand on a ghost of the gripper that shows contact
  live (red: no contact, green: a real grip; yellow while holding, green when the part sits right). Works with multi-TCP grippers, measures
  the finger opening of parallel grippers, and keeps saved points that would pass through a part from being stored.
- **Transfer paths** between pick and place are planned automatically (sampling-based planner, OMPL) or set by hand as waypoints;
  needless wrist turns are removed from the program in every process.

### Spot welding (body-in-white demo)
*Video: [the body line running, with its station panels and SCADA screen](https://youtu.be/BhIGWgXaBNo).*

- A parametric car body (88 sheets and profiles, 6 build stages) and a 62 m body line with 5 stations: framing gate with side-panel loaders,
  roof, respot, doors, hood and decklid, 19 robots, 38 spot welds.
- Spot points are placed like on a real line: the fixed electrode on the inner face of the sheet stack, the gun throat open to the free edge,
  approach and retract in the sheet plane. The moving electrode stops on the first sheet it meets during closing.
- Station handshakes (body ready → robots → done) and the car body at the station is an obstacle for every robot plan.
- **Robot groups**: the spot points of a station are shared among its spot-welding robots by reach, and the user can pin a point to one
  robot. A loader holding a panel releases it only after every spot welder working on it reports done.

### Staged products and production lines
- **Staged products**: a product is imported from a STEP assembly or from separate part files, and split into build stages. A stage is
  reached when its operations are done in the simulation: parts placed, spot welds, arc seams, timed processes.
- **Mates**: face-to-face, coaxial, coaxial with a stop face. The part is placed where the mate puts it, even if the target moves.
- **Spot welding module**: spot points suggested from the sheet contact areas, planned with the same solver as the body line.
- **Station job editor**: one dialog assigns the loaders and spot-weld robots of a line station and writes their programs, wiring and
  handshakes together.
- **Stop points on a conveyor**: a stopper or line station where robots work on the part that stands there (weld, place parts on it).
  The part can change its model when it leaves, and the objects placed on it ride along.

> The large-line workflow (stations, stop points, product stages on a long line like the body-shop demo) works in automated tests. It was reworked in December around the Line flow window (below) and has not yet had extended hands-on use.

### Line analysis (discrete-event simulation)
*Video: [bottleneck, Monte Carlo, cost, BOM and layout drawing on the body line](https://youtu.be/KopW4ScypLs).*

- A separate event-based model is built from the scene's conveyors and stations; the kinematic simulation stays deterministic.
- Per station: working, starved and blocked shares, measured cycle times and the bottleneck, live during the simulation and on the HMI.
- **Monte Carlo** over many shifts with cycle-time variability and failures (MTBF / MTTR from the user, none by default): jobs per hour
  as P5 / P50 / P95 with a 95 % confidence interval, and how often each station is the bottleneck.
- The cost and capacity estimate uses the **lower** of the cell-cycle estimate and the P5 ("at least X parts per hour in 95 % of shifts"), and says which one it used.

### Real machines
A machine is imported from the maker's STEP in a step-by-step wizard and becomes a working object of the simulated factory:
- **Structure**: links picked from the assembly tree, axes from the geometry, from two points or from a 3-point arc; machines with no axis at all are fine.
- **Drives per axis**: servo, VFD (forward / reverse + speed in % of max), pneumatic or hydraulic cylinder (mono / bistable valve, end
  position sensors), proportional hydraulics, and coupled axes such as a press brake's Y1 / Y2 kept in sync by `MC_GearIn`.
- **Sensors and I/O**: limit switches, photo eyes and volume sensors; the I/O is suggested from the drives and can be edited.
- **Integrated belts** become conveying surfaces inside the machine (fixed speed or VFD, photo eyes, stoppers) and hand parts over to the
  conveyors outside.
- **Seats and process**: a robot loads a part into a seat; the machine's process moves the product to its next stage.
- **Try-out page** with simulated I/O before saving; a shared library folder holds imported machines for reuse.
- In the cell, each link is an obstacle with the collision shape chosen per link (box, oriented box, cylinder, capsule, convex hull or mesh),
  in its current pose, for the planner and the cell check. The PLC sees the axes by name.

### Ready-made machines (black box)
*Video: [the black-box machine wizard among the other import wizards](https://youtu.be/ZX41EwejNbs).*

For a machine that has its own controller (CNC, press / brake feeding, generic), one step-by-step wizard places it in the cell without modeling its internals:

- **Machine type and control**: "has its own controller (black box)" or "I design its PLC in MOS" (the full machine wizard above, kept as the advanced path).
- **Short path for a black box**: model with colors and transparency (door glass), door(s) with a drive, the load point clicked on the table (an optional vise or fixture from the library), interface signals suggested from the machine type and editable, and the cycle time as a required input.
- **What goes to the field** is the robot-to-machine handshake (robot program lines, PLC handshake, I/O and cable list). The black box's own sequence is a simulation model only and is never exported as machine code.
- **Axis tree**: each axis says what it is attached to (body / axis X) instead of a chain / branch concept.

### Line flow and process model

Added in December 2026, after comparing the workflow with other factory-simulation tools. The idea is that a flow drawn by the engineer is a design intent, and the real artifacts are generated from it.

- **Line flow window**: one row per station with the incoming model, the jobs, the assigned robot, the outgoing model and the time. The engineer sets which robot does which job first (equal order means parallel). Clickable node labels in the 3D view.
- **Generated from the flow**: pick-and-place programs for transport links, handshakes between the robots of a station, and interlock-zone suggestions for robots working in parallel (shown as a preview, applied as one undo step). With a PLC in the scene the handshake becomes PLC signals plus logic; without one it becomes hardwired DI / DO between the robot controllers.
- **Signal metadata**: every generated signal carries its role (door, clamp lock, part present, cycle start / done, fault, e-stop OK), its medium (hardwired / fieldbus), its counterpart and who produces it, so wiring and electrical documentation can be derived later.
- **Machine frames and process sequences**: an approach frame and a resource position per machine, and a standard step sequence (ready, part arrived, door close / lock, process time, door open / unlock, done) compiled to Structured Text. It runs in the built-in interpreter and the same code exports to a PLC. Process times are required inputs.
- **Carrier slots** (pallets, kits, skids): slot order, type filter, disassembly.
- **Type reader** (RFID / barcode) as a line element, with a generated PLC routing rule for type-based conveyor routing.
- **Kinematic human operator**: a polyline path, with walking speed and pick / place times as required inputs; a path that crosses a fence is reported as an error, and an operator inside a fenced cell makes the robots stop (the same safety stop as a door or light curtain).
- **Batch / Table emitters** (a CSV schedule of what enters the line and when), a state **Gantt chart**, and **glTF 2.0** export of the scene.
- **Virtual commissioning package**: runs the PLC logic against the line model through OPC UA.
- The discrete-event model (below) is built from the same flow.

These parts are covered by headless tests; extended hands-on use is still ahead.

### PLC code and motion
*Video: [a coil winding cell run by its PLC program (Structured Text, PLCopen motion), and the PLC code export](https://youtu.be/1NRFLn9z1lw).*

- **PLC post-processor**: the user's Structured Text program is generated as Siemens SCL (TIA Portal) or CODESYS / TwinCAT
  (PLCopen XML + ST), with the I/O mapped to addresses, setup notes and an I/O list.
- **Motion layer**: simulated servo axes with PLCopen states and trapezoidal profiles, software limits and electronic gearing,
  driven by MC_Power, MC_Home, MC_MoveAbsolute, MC_MoveVelocity, MC_GearIn, MC_Halt and other blocks in the PLC program. Exported
  for CODESYS SoftMotion, TwinCAT (Tc2_MC2) and S7-1500 technology objects.
- **Coil winding cell**: a parametric coil winder (spindle, wire guide, tailstock) with its cell PLC. The robot loads an empty bobbin,
  the machine winds it layer by layer, and the robot puts the full coil on a conveyor.

### HMI / SCADA
*Video: [the body line running, with its generated station panels and line SCADA screen](https://youtu.be/BhIGWgXaBNo).*

Operator screens are designed in MOS and run on the shop floor in **MOS Panel**, a small separate application (no 3D, no ROS, about 2 MB)
for industrial touch panel PCs in kiosk mode. The panel talks directly to the PLC; the engineering PC does not have to be on.
- **Screen designer**: screens, pop-ups, templates and faceplates; drag, resize, grid, align, copy, undo. 28 element types: lamps,
  multi-state indicators, numbers, bars, gauges, symbols, buttons (also momentary), switches, numeric / text input with an on-screen
  keyboard, lists, sliders, alarm banner and window, trends, recipe view, connection status, diagnostics page.
- **Everything a PLC HMI editor has**: animations (visibility, color, text, blink, position, size), actions (set / reset / toggle /
  write / step, screen change, pop-up, login, language, recipe to / from PLC, script), alarms with delay, acknowledge and history,
  data logging and trends, users with levels and an audit log, recipes, a JavaScript layer, scheduled tasks, screensaver, several
  languages (Turkish by default).
- **Connections**: OPC UA, **EtherNet/IP** (Rockwell ControlLogix / CompactLogix / Micro800, Omron NJ/NX) and Modbus TCP.
- **HMI panels in the factory model** (the way a virtual factory is driven from a PLC HMI): a touch panel is an object in the scene
  with its own screens. During the simulation the user clicks it, its screen opens, and the screen reads and drives the simulation:
  device I/O, the variables of the PLC program in the scene, the state of every robot and station. The panel's screen is also drawn
  live on the 3D model, only when it changes and is in view, so it does not cost frame rate.
- **Screens generated from the model**: for a cell (a line station and its robots) or for a whole line. The cell panel shows the
  station state, handshakes, counters and a card per robot (process, state, program line and step, cycle times, tool, hold / resume).
  The SCADA screen shows the line overview with KPIs, every station and robot, a robot table, alarms, trends and line control.
  Both are ordinary screens the user can edit.
- **Panel device settings**: network (DHCP / static IP), clock (manual / NTP) and screen brightness are changed on the panel itself, from a
  page open only to the engineer level. The operating system commands are templates in the panel's settings file, so other hardware works too.

### Walk through the cell
- A **parametric human model** (stature, posture, vest color; body proportions from biomechanics tables) for checking operator access,
  optionally an obstacle for the robots.
- **First-person walk mode** in the 3D scene, also while the simulation runs: eye height from the stature, WASD and mouse look, no walking
  through machines, fences or walls, steps and ramps up to 0.35 m, gravity, no flying. *Walk from here* starts at a human model's position.

### AI assistant
- Talk to the application by voice or text: *"put a FANUC robot in front of the table"*, *"find the seams and generate the weld path"*,
  *"run the simulation for 60 seconds"*.
- **It can look at the scene**: with a vision model it gets labeled views of the cell, and numbered part images in the import wizards.
- An agent with tools for the scene, the weld, handling and assembly processes, signals and PLC, layout and reports.
- Runs with a local model (Ollama) or a cloud provider chosen by the user. Speech recognition is embedded and runs on the computer.
- The user has the last word: risky changes are always confirmed in the application, not by the model. The assistant cannot send
  anything to a real robot.

### Verification
- Motion planning with MoveIt 2 (Pilz PTP / LIN / CIRC), running inside the application with no `move_group` process.
- Collision check of every robot against the cell along a time-synchronized trace; automatic interference zones.
  The torch may touch the part only while the arc is on; any other contact, such as on the approach, is reported.
- **Cell check fix suggestions**: when the check finds a collision, MOS works out which program lines and which side moved into it,
  then searches for fixes: program changes first, then moving the robot, positioner or part, or the robot's position on its track. Each
  candidate is re-planned and re-checked over the full cycle before it is offered; the chosen fix is applied as one undo step.
- Signal-based simulation: deterministic clock, robot I/O, a user PLC in IEC 61131-3 Structured Text, safety stops.
- **OPC UA** server and client: the virtual cell can be driven by, or drive, a real PLC.
- **Program assistant**: singularities, joint limits, cable twist, long joint moves, with one-click fixes. When a plan fails it also
  finds the cause the planner did not report, such as a straight line that passes through the wrist singularity.
- **Weld assistant**: when a seam cannot be welded, it searches for a robot or part move that fixes it, and draws a floor reach map.
- **Simulator trace comparison**: load a joint recording from the vendor simulator and compare it line by line with the plan
  (point, path and time differences).
- **Live collision monitoring** during the simulation, adaptive to how far the robots moved since the last check.
- **Robot-to-robot interlock zones** without a PLC (master / slave handshake over wired I/O), or through a PLC.
- **Cycle time** is calibrated against the vendor simulators and kept on the safe side: the estimate may be slightly longer than the
  controller, never shorter.
- **Safety distances (ISO 13855)**: light curtains, doors and fences checked against each robot's hazard zone, with the stopping
  times from the user → report.
- **Safety configuration proposals**: FANUC DCS joint / Cartesian limits from the program, and Universal Robots safety planes,
  tool limits and reduced-mode speed / force values from ISO/TS 15066.

### Export to the real controller
- **Post-processors**: FANUC `.LS` (ArcTool, GP2 positioner group, Touch Sensing, TAST, crater schedules), KUKA `.src` / `.dat`, Yaskawa `.JBI`, ABB RAPID
  (`.modx` for OmniCore, `.mod` for IRC5; RobotWare Arc / ArcWare data, independent-axis reset), URScript `.script`, Doosan DRL `.drl`, Hyundai Hi6 `.job`.
- **Controller generations**: the controller is picked per robot, and the output follows it: older FANUC arc syntax (R-30iA / R-J3iB),
  KUKA KRC2 / KRC1 (external declarations, long programs split into sub-programs under the 2500-line limit), ABB IRC5, UR CB3.
- **Setup notes for the field**: tool and user frame values with their teach points, external axis mapping, weld schedules,
  recipe registers, and warnings for each brand's menu.
- **User frame calibration**: define a 3-point frame on the part and teach the same 3 points on site; *Align from site* moves the digital
  part to its measured position.
- **Reverse post**: read a touched-up program back from the controller (all 7 brands) and verify it in the digital twin.
- **Simulator cell model**: fixtures and tool exported as STL, placed for the robot simulator.

### Commissioning
A step-by-step commissioning window for each robot, for the day the cell is installed:
- **Speed calibration**: the application writes a short test program with timer registers; the user runs it on the controller (or in the
  vendor simulator), types the register values back, and the cycle-time model is fitted to that controller. No line of the fitted model is
  faster than the measurement. Input checks catch a skipped register or the wrong kind of value.
- **Touch-up comparison**: the program read back from the controller is matched line by line with the digital twin; a common shift of
  many points is recognized as a moved part or frame, and the twin can follow it.
- **Tool payload** (mass, center of gravity, inertia) computed from the tool CAD, written in each brand's units.
- **External axis guide**: positioner and track axes with limits, directions and speeds, and the controller menu steps for each brand.
- **External axis measurement**: the robot touches one fixed point with the axes in different positions; direction, scale, tilt and pivot
  errors of tracks and positioners are found and applied to the twin.
- **Controller axis limits** entered per robot, so the planner never uses a range the real controller refuses.
- **Universal Robots live link**: RTDE connection that mirrors the robot's joints and I/O in the twin, and *Send to robot* for the script.

### Cost, BOM and drawings
*Video: [throughput, cost estimate, bill of materials and the layout sheet set](https://youtu.be/KopW4ScypLs).*

- **Cost estimate**: cycle time, arc time, wire, gas and energy per part, yearly capacity and payback, from the user's own price table → PDF.
  With a line analysis, the capacity is the lower of the cell-cycle estimate and the Monte Carlo P5.
- **Bill of materials**: robots, positioners, fences, power sources, with the user's own part codes and prices.
- **Layout drawing**: ISO technical drawing with hidden-line views, dimensions, title block and parts list → PDF / DXF. A large line
  becomes a sheet set: an overview sheet plus one detail sheet per fenced cell, each at its own scale.


---

## Validation

| Test | Result |
|---|---|
| FANUC ROBOGUIDE (R-30iB Plus, M-10iA, ArcTool): program export | Joint values and TCP match the simulation within **0.1 mm / 0.01°** |
| FANUC ROBOGUIDE: user frame taught from 3 points, part shifted on site | Program follows the re-taught frame. A reach-limit case led to the reach margin check |
| FANUC ROBOGUIDE: 1-axis and 2-axis servo positioners (GP2) | All welds on the seam. Cycle time on the 2-axis cell: robot moves **+0.9 %**, total **+5 %** (safe side) |
| ABB RobotStudio (RobotWare 7, OmniCore, IRB 1600) | Fine points within **0.001° / 0.02 mm**, path within **0.03 mm** of the plan |
| ABB RobotStudio: IRBP positioner, coordinated circle, weaving, ArcWare data | Runs as planned; cycle time slightly longer than RobotStudio by design |
| FANUC ROBOGUIDE: headstock-tailstock cell (1-axis servo positioner + follower) | Weaving, crater fill, TAST seam tracking, multi-station job queue and recipe selection run. Timing findings fed back into the model |
| FANUC ROBOGUIDE: speed calibration on R-2000iC/165F (38 test moves) | Library model **+2.8 %**, fitted model **+1.9 %**, no line shorter than measured |
| FANUC ROBOGUIDE: Touch Sensing, 3 searches, part shifted by (3, −2, 1) mm | Offset found within the simulator's contact resolution (~1 mm); TAST follows the shifted seam |
| FANUC ROBOGUIDE: Touch Sensing on a part rotated about all three axes | Search direction recorded by the controller is **identical** to the planned one (touch frame from the search directions) |
| FANUC ROBOGUIDE: integrated linear rail (M-10iA + 3 m rail) | Joint values within **0.01°**, rail axis correct, four seams on the part |
| FANUC ROBOGUIDE: two robots on two controllers, interlock zone without a PLC | The generated wired DO / DI handshake runs on both controllers as planned |
| Universal Robots URSim: cycle time on 13 models (e-Series, CB3, UR15–UR30) | e-Series plan **+0.6…0.8 %**, CB3 **+2.5…2.8 %** longer than URSim (safe side); points within **0.01 mm** |
| URSim: weld cell (UR5e, MIG torch, weaving) and pick and place (UR5e, Robotiq 2F-85) | Total **+0.1 %**; joint points within **0.001°** |
| Two URSims: assembly cell (one UR10e holds the tube, the other tacks and welds) | Lines within **±0.05 s**, the four weld arcs on the circle within **0.00 mm**; interlock zone with simultaneous requests, no conflict |
| URSim: programs written in PolyScope read back | Taught joints, frames, loops and the Script node come back as the original program |
| ABB RobotStudio: two-station job queue, torch service every 3rd cycle, product recipes (300 / 400 / 500 mm from one parametric job) | Runs as planned; a station whose "ready" signal stays on is not welded twice |
| ABB RobotStudio: touch search (SearchL), part shifted by (2, −1.5, 1) mm | Offset found within **0.43 mm**; the weld follows the shifted seam |
| ABB RobotStudio: two robots on two controllers, interlock zone without a PLC | No collision, no deadlock; cycle time **222.7 s** planned vs **221.8 s** in RobotStudio |
| ABB RobotStudio: robot on an IRBT track | Track axis correct; the controller's world frame rule found (carriage zero) |
| ABB RobotStudio: program written by hand, read back | Joint values identical within **0.01°** |
| ABB RobotStudio: speed calibration, 36 test moves | Timing model rebuilt from the recording: total **+5.3 %** (was +12.5 %), no line shorter than measured |
| CODESYS V3.5 SP22 (Control Win, simulation): generated PLC programs | Compile with **0 errors**; watch values **identical** to the built-in interpreter over 1052 scans |
| CODESYS SoftMotion: coil winding cycle (spindle + geared wire guide) | Runs as in the twin: 720° spindle, wire guide within ±2 mm, 3 layers |
| Doosan DRCF emulator (M1013): user frame, relative and circular moves, read-back | Stops within **0.034° / 0.16 mm**; cycle time **+0.1 %** |
| Discrete-event line model vs the full kinematic simulation (test line) | **90.0** vs **88.0** jobs per hour, same bottleneck station (the event model is 2.3 % optimistic: the hand-over time at the end of a conveyor is not modeled yet) |
| Automated test suite | **150+ test programs**, run in parallel: kinematics, planning, weld planning, post-processor read-back (exported points re-checked with FK), reverse post round trips, calibration, factory flow, spot welding line, staged products, machine import and machine runtime (×1 and ×100 runs bit-identical), line flow and generated programs, line analysis, cell check fixes, PLC, motion, OPC UA, HMI runtime and drivers (EtherNet/IP and Modbus against simulators), walk mode, AI assistant tools; all passing at the last full run |

FANUC, Universal Robots and ABB outputs are closed on the simulator side; the next round of changes has to come from tests on physical hardware.

**Not yet validated:**

- on a physical robot (no real robot hardware has been used so far);
- KUKA / Yaskawa output in their own simulators;
- older controller generations (the outputs exist, written from published differences, but have not run on those controllers);
- Hyundai output (the simulator needs a company license);
- PLC output in TIA Portal and TwinCAT (only CODESYS was available);
- Robotiq URCap mode and a real fieldbus PLC on site;
- MOS Panel against a real Rockwell / Omron PLC (checked against libplctag's simulators; Logix bit writes not yet checked), and its device settings on real panel hardware;
- the machine wizards (full and black box) on a wider set of real machine models (a CNC cabinet, a machine and a conveyor so far);
- the line-flow workflow, the generated robot programs, the human operator and the virtual commissioning package: covered by headless tests, not yet by extended hands-on use; virtual commissioning ran only against MOS's own OPC UA server, and the glTF export was only checked as JSON;
- the Windows installer on a second, clean Windows machine.


---

## Architecture

- **C++17 · Qt 5 · VTK 9** desktop application, built on Linux and natively on Windows; Inno Setup installer for Windows.
- **ROS 2 Humble · MoveIt 2** used as libraries: an in-process `RobotModel`, Pilz industrial planner, KDL / TRAC-IK kinematics.
- **Pure modules with no UI dependency**, each covered by headless tests:

  | Module | Role |
  |---|---|
  | `weld/` | seam detection, torch model, weld planner, procedures, touch sensing, seam tracking |
  | `post/` | controller code generation and read-back |
  | `planning/` | cell model, collision trace, program assistant |
  | `recipe/` | product recipes and parametric jobs |
  | `factory/` | flow simulation, cell equipment, machine runtime (drives, sensors, seats, conveying surfaces), human operator |
  | `flow/` | line flow model: stations, links, routing |
  | `des/` | discrete-event line model, bottleneck analysis, Monte Carlo |
  | `product/` · `spot/` · `cell/` | staged products, spot welding, multi-robot station jobs, robot programs generated from the flow |
  | `plc/` | Structured Text interpreter, PLC code generation, virtual commissioning |
  | `motion/` | simulated servo axes (PLCopen) and cylinders |
  | `ai/` | assistant: LLM protocols, tools, speech, vision |
  | `hmi/` | HMI / SCADA: project model, tag engine and drivers, runtime, panel view (shared with MOS Panel) |
  | `verify/` | simulator trace comparison |
  | `cost/` · `bom/` · `drawing/` | cost estimate, bill of materials, layout drawing |
- **OpenCASCADE** for STEP, **OMPL** for transfer paths, **open62541** for OPC UA, **libplctag** for EtherNet/IP and Modbus, **Assimp** for meshes,
  **whisper.cpp** for speech recognition.
- A fixed-step simulation clock drives motion, signals, the factory and the PLC, so a run is reproducible at any speed; long work runs off the
  UI thread, and a watchdog records where the interface stalled if it ever stops responding.
- Z-up (REP-103) everywhere. Tools, carriers and positioners are added to an in-memory URDF, and the vendor files are never modified.
- Project files are versioned, with migration, atomic save, autosave and crash recovery.
- Work modes: Engineering (full editing), Operation (run and monitor), SCADA (view only).

---

## Skills this project exercises

- **Software**: modern C++17, Qt 5 Widgets, VTK, CMake / colcon, cross-platform builds (Linux and native Windows), installer packaging, profiling and performance work, undo / redo, versioned file formats, headless testing at scale.
- **Robotics**: forward / inverse kinematics, motion planning (MoveIt 2, Pilz, OMPL), collision checking, offline programming, robot post-processing and reverse post for seven controller families, calibration and commissioning workflows.
- **Industrial automation**: IEC 61131-3 Structured Text, PLCopen motion, Siemens SCL, CODESYS / TwinCAT, OPC UA, EtherNet/IP, Modbus TCP, HMI / SCADA design, I/O and handshake design, interlock zones, safety distance calculation (ISO 13855, ISO/TS 15066).
- **Simulation and analysis**: deterministic fixed-step simulation, discrete-event simulation, Monte Carlo throughput analysis, comparison against vendor simulator recordings.
- **Working method**: every claim is checked against a vendor tool or a headless test, results that do not hold are written down, and values that are not known stay inputs instead of defaults.

---

## Roadmap

**Next: validation on hardware and wider coverage**
- Tests on a physical robot cell (the main open validation item)
- PLC output checked in TIA Portal and TwinCAT; KUKA and Yaskawa output in their simulators; older controller generations on real or virtual controllers
- Hands-on trials of the line-flow workflow and the machine wizards on a wider set of real machine models
- Weld planner: check the torch outside the seam (approach, retract) in the planner itself, not only in the cell check
- Commissioning report (PDF); Windows installer tried on a clean second machine

**Later**
- Controller connection: upload, start and monitor over the network, leading to a live digital twin
- Sensor hooks: point clouds and laser line scans (scan → mesh → seams), seam tracking providers
- Design toward the installation: drive sizing (screw, belt, rack, rotary, vertical, cylinder load models; RMS / peak torque; inertia ratio; motor, gearbox and drive selection from a user catalog), electrical panel (motor protection, contactors, fuses, 24 V budget, cable sizing to IEC 60364-5-52, heat balance to IEC/TR 60890), circuit diagrams (IEC 60617 symbols, IEC 81346 tags, terminal and cable lists, PDF / DXF / CSV / AutomationML) and panel layout
- Demo factory: press brake tended by a robot, merging conveyors, cobot assembly table (the coil winder cell is done)

---

## Devlog

### 2026-12-19: Demo videos
- Six screen recordings of the application ([playlist](https://www.youtube.com/playlist?list=PLKw1FTcD--WY), see [Videos](#videos)): an overview, a weld cell end to end, the body line with live HMI / SCADA, a machine tending cell with its PLC code, line analysis with cost and drawings, and the CAD import wizards.
- Recording the weld cell found two gaps, both fixed before the final take: transit moves between seams are now checked against the cell in the weld planner itself, and the turntable is checked with its real disk mesh instead of a box.
- The CAD files in the import video are simple models generated with MOS's own CAD tools; the wizards were also tried on vendor STEP files of a CNC cabinet, a machine and a conveyor.

### 2026-12-14: Gizmo at the tool TCP, "Add" records the current pose
- **TCP-Move / TCP-Rotate** now work from the tool's TCP. With a tool attached, the gizmo sits at the TCP (the common center for a multi-TCP gripper) instead of the flange, and drives or rotates the robot from there. The first Windows run caught a gimbal-lock case in the rotation, fixed the same day.
- **Add / Add After** used to copy the previous point's target, so a robot moved with the gizmo kept creating points in the same place. It now always records the robot's (and positioner's) current pose, and inherits speed, zone, blend and TCP from the previous line.
- Dragging with the mouse in the real window is not yet tried by hand; the drag path and the control points are covered by headless tests.

### 2026-12-12: Ready-made machines, part colors, Windows installer
- **Black-box machine wizard** (see *Ready-made machines* above), prompted by a first trial on Windows with a CNC cabinet STEP (AP203, no colors, the spindle magazine as one solid). The trial also fixed a blank asset thumbnail and a button row that clipped on Windows, and led to **colors and transparency** for imported mechanisms, positioners and machines, and color skins for robots and conveyors.
- **Windows installer** (Inno Setup 6): a 750 MB bundle with its ROS runtime, 324 DLLs, packed into a 192 MB installer, with the application running without a console and writing a log. Clean-environment and silent install / uninstall passed on the development machine. The first real install found that the TRAC-IK plugin library was missing from the bundle, so the packaging step now collects the pluginlib libraries from their XML files, and the installed bundle is smoke-tested by running a weld planning test from it. Not yet tried on a second Windows machine; code signing is open.
- Full test run at this point: 163 of 163 test programs passed.

### 2026-12-10 / 11: Process model: line flow, machine sequences, operators
- A set of changes (Phase 3, see *Line flow and process model* above): machine frames and process sequences compiled to Structured Text, carrier slots, the Line flow window with signal metadata (project file format v4), wave handshakes and a type reader with a generated routing rule, robot programs and the discrete-event model generated from the flow, a kinematic human operator, Batch / Table emitters, a state Gantt chart, a virtual commissioning package and glTF export.
- One of the design decisions: a flow drawn by the engineer is a *design intent*, and the robot programs, handshakes, wiring and DES model are generated from it; the simulation itself still runs from the physical models (conveyor, gripper, PLC), never from the logical routing.
- A flaky test taught the usual TRAC-IK lesson again: the IK solver is time-limited, so a point at the edge of reach can be missed under load. Generation now retries three times.
- Full test run at the end: 153 of 153 passed. Not yet done: the final acceptance case (a station with a machine on the body line, programs generated from the flow, cell check at zero collisions); the generation was only tried on a synthetic cell.

### 2026-12-08: Walking through the cell, belts inside machines
- **Trials with two real models** (a machine and a conveyor) reshaped the machine wizard: an integrated belt is now a conveying surface inside the machine
  (fixed speed or VFD, photo eyes, stoppers) instead of a moving axis, machines without axes are supported, axes can be set from two points
  or a 3-point arc, large assemblies show as a tree, parts of a CAD model can become a product model, and each link gets its own collision shape.
- **Human model and first-person walk mode**: walk through the cell at eye height, with collisions, steps and gravity, also while the line runs.
  Profiling it during a running simulation showed two timers drawing the scene separately, so half of the frames repeated the same view;
  with one draw per frame the walk went from 7 to 13–14 frames per second on the 19-robot line, and the simulation back to real time.
- **Capacity estimate** is now the lower of the cell-cycle estimate and the line analysis P5, never the optimistic one.

### 2026-12-07: Cell check that proposes fixes
- When the full-cell collision check finds a hit, MOS finds which program lines and which side moved into it, searches program changes,
  then robot / positioner / part moves and the track position, re-plans and re-checks every candidate over the full cycle, and applies the
  chosen fix as one undo step. On a test cell: 9 → 6 collisions, 28 → 18 near misses; the remaining ones may need a different torch angle.
- The cell check now reports torch contact with the part outside the arc. It found approach moves that the weld planner did not check;
  fixing the planner is next.
- Windows trials: reopening an 80 MB cell model took about 4 minutes (now 0.2 s with a STEP cache), and the interface
  could freeze while a plan ran in the background (fixed: the planner lock no longer blocks the UI; a watchdog logs any stall).
- Tool wizard: a preview of the tool on the robot flange catches a model that points into the arm; imported tools can be edited again.

### 2026-12-04: Real machines in the factory
- **Machine import wizard**: a machine from the maker's STEP with servo, VFD, pneumatic and hydraulic axes, coupled axes, sensors, I/O,
  seats and its process, tried out with simulated I/O before saving. In the cell its links are obstacles in their current pose, and the
  PLC program drives it by axis name.
- **Real conveyor CAD** as a visual skin on the parametric conveyor; a shared library folder for imported equipment.

### 2026-12-03: Line analysis
- **Discrete-event line model** built from the scene: working / starved / blocked shares per station, bottleneck, and a Monte Carlo over
  shifts with P5 / P50 / P95 jobs per hour. On a test line it reads 90.0 jobs per hour where the full simulation measures 88.0.
- **Engineering package plan** (design notes only, parked for now): from design to a physical installation in one project: machines, drive sizing, electrical panel,
  circuit diagrams and panel layout. Unknown engineering values are required inputs, never silent defaults.
- **Spot welding robot groups** with manual point assignment; a loader waits for every spot welder before it releases the panel.

### 2026-11-30: Ghost gripper and manual pick and place
Grips and drop-off points are taught on a ghost of the gripper that shows contact live; transfer paths are planned with a sampling-based
planner or set by hand; needless wrist turns are removed from programs in every process. Camera zoom no longer stops near a surface.

### 2026-11-29: HMI / SCADA, and panels inside the virtual factory
- **MOS Panel**: operator screens designed in MOS run on a touch panel PC as a separate small application, connected to the PLC over
  OPC UA, EtherNet/IP or Modbus TCP. The designer covers what PLC HMI editors offer: animations, actions, alarms, trends, recipes,
  users, audit log, scripts, several languages.
- **Panels in the scene**: an HMI panel is now a factory object with its own screens. Click it during the simulation and drive the virtual
  plant from it: a button writes the PLC variable, the PLC starts the conveyor, the counter rises on the panel and on the 3D screen.
- **Screens from the model**: the body-in-white demo got a panel at each of its five stations and a SCADA screen for the whole line,
  generated from the scene: station states, every robot's state, program step and cycle time, hold / resume per robot, cell and line,
  alarms and trends. A robot belongs to the station inside its safety fence.

### 2026-11-27: New name, two new robot brands, older controllers
- **Manufacturing Orchestration Studio (MOS)**: new name, icon and splash screen. "OS" made people think of an embedded operating system.
- **Doosan and Hyundai**: robot libraries, post-processors and reading programs back. Doosan was checked in the DRCF emulator.
- **Older controllers**: the controller is chosen per robot and the output follows it (KUKA KRC2 / KRC1 with the 2500-line split, FANUC
  R-30iA, ABB IRC5, UR CB3).
- **Layout sheet sets**: a 62 m line no longer fits on one readable sheet, so it is drawn as an overview plus one sheet per cell.

### 2026-11-26: Native Windows build, an assistant that can see
The application builds and runs natively on Windows; the test suite runs there too. The AI assistant can now look at the scene through
a vision model, and the import wizards show it numbered part images, so it can suggest roles for the parts of a fixture.

### 2026-11-22: ABB validated in RobotStudio
Seven tests in RobotStudio closed the ABB output at the same level as FANUC and Universal Robots: job queue with torch service, recipes,
an integrated track, two robots sharing an interlock zone over wired I/O, touch search, a speed calibration run and reading back a program
written by hand. The tests found six problems. Five are fixed:
- RAPID gives `NOT` the lowest priority, so `… AND NOT flag` is a syntax error;
- modules that are loaded together cannot share global data names;
- the speed calibration path could cross the shoulder singularity;
- the planner gave every axis the speed of the slowest one, so the wrist moved at less than half its real speed;
- linear moves were planned with too low an acceleration.

The sixth goes into the post-processor next: on a track system the controller's world frame sits at the carriage zero position,
not at the start of the rail.

The ABB timing model is now built from the RobotStudio recording: one acceleration per axis, the TCP and orientation speed limits
of the speed data, and a settling time at fine points. The cycle time stays on the safe side, 5 % longer than RobotStudio, and no
move is shorter than measured.

### 2026-11-21: Staged products and work on a moving line
- **Staged products**: a product is built in stages, and a stage is reached only when its operations are really done in the
  simulation: parts placed by a gripper, spot welds closed on the sheet, seams welded. Parts are joined with mates.
- **Spot welding module** and a **station job editor** that writes the programs, wiring and handshakes of all robots at a line station.
- **Stop points**: robots weld on, or place parts onto, the part that stops on a conveyor. The part can change state when it leaves, and
  what was placed on it rides along. This is a first version: the large-line workflow will be reworked after hands-on trials.
- **Tests**: the suite now runs in parallel, 17.5 → 8.4 minutes. One calibration test went from 194 s to 7.5 s with a faster IK step.

### 2026-11-18: AI assistant, motion layer, coil winding cell
- **AI assistant**: voice or text, Turkish by default, a local or cloud model. It works through the application's own tools; every risky
  change is confirmed by the user, and it cannot send programs to a real robot.
- **Motion layer**: simulated servo axes with PLCopen motion blocks in the PLC program, exported for CODESYS, TwinCAT and Siemens.
  A CODESYS SoftMotion test drove the rules: the motion block must be called on every scan while the axis moves, and an out-of-range
  target is not refused but stops the axis on its error ramp. The twin now behaves the same way.
- **Coil winding cell**, the first cell of the demo factory: the robot loads the bobbin, the cell PLC winds it, the robot unloads it to a conveyor.
- **ABB at the FANUC level**: job queue, recipes, track, touch search and seam tracking patterns in RAPID (not yet run in RobotStudio).

### 2026-11-17: PLC code generation, checked in CODESYS
The user's Structured Text program is now exported as Siemens SCL and as CODESYS / TwinCAT PLCopen XML. Two test programs compile
with 0 errors in CODESYS V3.5 and give the same watch values as our interpreter scan by scan. The CODESYS test found rules such as
reserved input names, missing ROUND / CEIL / FLOOR functions and narrowing conversions, all handled by the generator now.

### 2026-11-16: Spot welding line, machine tending, faster simulation
- **Spot welding**: parametric C and X guns, or the gun maker's STEP. A parametric car body and a 62 m body-in-white line with 19 robots
  and 38 spot welds run end to end with zero collisions in the cell check. The car body waiting at a station, the gantry posts and the
  part a robot is holding are all obstacles for the planner.
- **Machine tending**: a dual gripper (two TCPs) unloads and loads a process station in one visit; the program and the signal wiring are
  generated together.
- **Simulation speed**: profiling the body line showed that drawing cost depends on the number of scene objects, not triangles, and that
  every robot step updated every tool in the scene. After the fixes the 19-robot line runs at 0.9–1.0× real time (before: 0.6–0.9×), at 5× the
  frame rate went from 1–3 to 8–12 fps, and the toolbar shows the achieved speed whenever the computer cannot keep up with the selected one.

### 2026-11-15: Universal Robots validated in URSim
The UR output was checked in URSim on 13 robot models: a timing model fitted to the UR controller (cycle times now slightly longer than
URSim, never shorter), weld and pick-and-place cells, an assembly cell on two URSims connected through their I/O, weaving, PLC register mode,
safety proposals from ISO/TS 15066, payload charts, a live RTDE link and reading back programs written by hand in PolyScope.

### 2026-11-14: Integrated rail and robot-to-robot interlock in ROBOGUIDE
A robot on an integrated 3 m rail welds its four seams in ROBOGUIDE with the joint values of the plan. Two robots on two separate
controllers share an interlock zone with a wired handshake and no PLC. External axes can be measured on site with one fixed point.

### 2026-11-14: Touch sensing validated in ROBOGUIDE
Weld seams can now be found by touching the part with the wire before welding, using the FANUC Touch Sensing instructions.
The application writes the searches, the shifted weld lines, the touch frames and schedules, and the mastering steps.
A test cell with a T-joint (one side touch sensing, the other TAST) was checked in ROBOGUIDE in three steps: aligned part, part rotated
30°, and part rotated about all three axes. The search directions computed by the application match the controller exactly. The
measured offsets agree within the simulator's contact resolution.

### 2026-11-13: Commissioning window and speed calibration
A new window guides the installation of a cell: tool payload, frames, speed calibration, comparison with the program on the
controller. The speed calibration fits the cycle-time model to the real controller from one short test program. On a FANUC
R-2000iC/165F in ROBOGUIDE the fitted model is within +1.9 %, and still never faster than the controller.

### 2026-11-12: Weld package on a headstock-tailstock cell, ISO 13855
The full weld package (weaving, crater, TAST, job queue, recipes) was run in ROBOGUIDE on a 1-axis positioner with a tailstock.
The test found the FANUC crater schedule rule, the weave dwell type, and the arc end time. All are now in the post-processor and
the cycle-time model. Safety distances of light curtains and doors are calculated to ISO 13855.

### 2026-11-11: Headstock-tailstock positioner
A new positioner type: a driven faceplate on the headstock and an idle tailstock that supports the far end of a long part.
The tailstock turns with the part but is not a controller axis. Long parts are laid along the axis automatically, and a flanged
pipe on the faceplate is welded with a coordinated circle plus positioned rib seams. This cell will host the next ROBOGUIDE test.

### 2026-11-01: Positioner timing checked in two simulators, read-back for all brands
- **FANUC ROBOGUIDE, 2-axis servo positioner**: all welds on the seam. A line-by-line timing comparison with register time stamps
  showed that FANUC scales the positioner with the joint move speed, and that weld start / end take a fixed time. Both are now in the
  cycle-time model: robot moves within +0.9 %, total cycle +5 %.
- **ABB RobotStudio, IRBP positioner**: coordinated welds as split moves with per-step external axis speed, independent-axis
  revolution reset, the positioner returns to zero at the end of the cycle.
- **Reverse post** now reads KUKA, Yaskawa, ABB and URScript programs, not only FANUC.

### 2026-10-29: ABB RobotStudio and simulator trace comparison
The ABB RAPID output runs in RobotStudio. A new tool loads the joint recording from the simulator and compares it with the plan
line by line. The first comparisons found three timing differences in our motion model (slow-speed scaling, acceleration scaling,
ABB's MoveJ speed meaning). All three are fixed.

### 2026-10-25: Reading programs back from the controller
FANUC `.LS` programs can be imported: Cartesian points are solved to the same arm configuration, weld instructions and our own
counter / job-queue patterns come back as editable lines. A program touched up on site can be checked in the digital twin.

### 2026-10-24: Real equipment in the cell
- Import wizards for real robots (STEP / GLB) and real positioners, including two-station positioners.
- Cell cycle: operator buttons, station handshake, job queue, home position for every process.
- ABB RAPID and URScript post-processors.

### 2026-10-22: Cost estimate, BOM and drawings
Cost estimate with payback, bill of materials, ISO layout drawing, weld power source object. The numbers come from the planned
program, the prices from the user.

### 2026-10-21: Recipes and batch programming from CAD
Weld procedure from the throat size, balanced sequence and tack welds. Product recipes selected by the PLC, with one parametric
job for a family of sizes. A program assistant and a weld assistant that suggests where to move the robot or the part.

### 2026-10-20: Weld process package
Numbered weld schedules, weaving, stitch welding, multi-pass, touch sensing, arc seam tracking and a torch service station.
Each feature is simulated, written to the controller program where the brand has an instruction for it, and listed in the setup notes.

### 2026-10-19: Positioners in ROBOGUIDE, multi-robot cells
A positioner (GP2) program runs in ROBOGUIDE. Several robots can share the seams of one part, also while the positioner turns,
with interlock zones and handshake signals generated automatically. First pick-and-place process (palletizing).

### 2026-10-15: Validated in FANUC ROBOGUIDE
The first end-to-end loop is closed: a cell is designed in ManufacturingOS, the weld path is planned,
the FANUC program is exported and runs in the R-30iB Plus virtual controller.
- Joint values match. FANUC's J2/J3 interaction convention is handled.
- The weld instructions use the R-30iB ArcTool syntax.
- User frames work.
- The setup notes and cell CAD export make the transfer a few minutes of work.

---

**Göktuğ Nuhoğlu**, Mechatronics / Automation Engineer
