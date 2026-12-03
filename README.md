# priyankajoshi-portfolio.github.io
# Priyanka Joshi

**I design medical devices and build the tests that prove they work.**

Biomedical engineer in Ann Arbor, Michigan. I work on nasal light-delivery devices, heart valve delivery prototypes, and the lab setups that test them.

[Email me](mailto:priyanka.joshi2499@gmail.com?subject=Hello%20from%20your%20portfolio) | [LinkedIn](https://www.linkedin.com/in/priyajo) | [Download my resume](resume/Priyanka_Joshi_Resume.pdf)

---

## Selected work

### Medical devices

<table>
<tr>
<td width="33%" align="center"><a href="#nasal-light-delivery-device"><img src="assets/thumbs/nasal.jpg" alt="Nasal light-delivery device"><br><b>Nasal light-delivery device</b></a><br>Laser light, real anatomy</td>
<td width="33%" align="center"><a href="#heart-valve-delivery-prototypes"><img src="assets/thumbs/tavr.jpg" alt="Heart valve delivery prototypes"><br><b>Heart valve delivery prototypes</b></a><br>20+ prototypes</td>
<td width="33%" align="center"><a href="#anatomy-you-can-hold"><img src="assets/thumbs/models.jpg" alt="Anatomy you can hold"><br><b>Anatomy you can hold</b></a><br>Models from cadaver scans</td>
</tr>
</table>

### Design and build

<table>
<tr>
<td width="25%" align="center"><a href="#smart-coffee-machine"><img src="assets/thumbs/coffee.jpg" alt="Smart coffee machine"><br><b>Smart coffee machine</b></a></td>
<td width="25%" align="center"><a href="#algae-photobioreactor"><img src="assets/thumbs/pbr.jpg" alt="Algae photobioreactor"><br><b>Algae photobioreactor</b></a></td>
<td width="25%" align="center"><a href="#egg-grabbing-robot"><img src="assets/thumbs/robot.jpg" alt="Egg-grabbing robot"><br><b>Egg-grabbing robot</b></a></td>
<td width="25%" align="center"><a href="#making-the-parts-myself"><img src="assets/thumbs/fab.jpg" alt="Waterjet, laser-cut, and thermoformed parts"><br><b>Making the parts myself</b></a></td>
</tr>
</table>

---

## Nasal light-delivery device

*A stent and holder cap that carry laser light deep into the nose, shaped to fit real anatomy.*

Can a small stent guide laser light deep into the nasal cavity and still fit a real human nose? I started with what the clinical team needed and the limits of the anatomy, and turned both into specifications for the stent and a cap that holds the laser and probe.

I designed in SolidWorks around cadaver scans and printed every version into a nasal model to check its fit. Clinician feedback went into each revision.

<img src="assets/images/nasal-fit-tests.jpg" alt="Blurred collage of stents inside printed nasal models" width="100%">

*Stent fit checks in printed nasal models. The design is confidential, so these images are blurred.*

Once the fit worked, I moved to the bench. I built and calibrated a laser setup and measured optical power through porcine brain, human cadaver, and rat brain tissue, following Class 3–4 laser safety practice. Monte Carlo simulations helped predict how the photons would travel.

<img src="assets/images/laser-setup.jpg" alt="Laser experiment setup with an optical fiber, adjustable mounts, and a sample" width="50%">

*Laser experiment setup.*

I documented every test and wrote the procedures so each round could be repeated and compared with the last.

> **Result:** The stent length and height fit the anatomy, testing showed where the tube wall needed to be stronger, and the light distributor reached its target.

**Worked with:** SolidWorks, 3D printing, laser safety, optical power measurement, Monte Carlo simulation, SOP writing

---

## Heart valve delivery prototypes

*More than 20 prototypes of valve and catheter-based delivery systems, designed at Cornell's Butcher Lab.*

Transcatheter aortic valve systems are small and unforgiving, and they are hard to judge from a drawing. I modeled each part in SolidWorks and printed it in SLA or FDM so the idea could be held and tested.

<table>
<tr>
<td width="50%"><img src="assets/images/valve-model.jpg" alt="3D printed aortic valve model"><br><i>3D printed aortic valve model</i></td>
<td width="50%"><img src="assets/images/valve-bench.jpg" alt="Heart model on a bench beside wire loops, pliers, and tubing"><br><i>Valve prototyping at the bench</i></td>
</tr>
</table>

I used mechanical testing to tune stent geometry, materials, and tolerances, and ran failure mode analysis under ISO 14971. I also kept the design history file, tracking design inputs, outputs, and verification so every change could be traced.

<table>
<tr>
<td width="50%"><img src="assets/images/stent-cad-1.jpg" alt="CAD view of a hexagonal lattice stent"><br><i>Stent lattice design in CAD</i></td>
<td width="50%"><img src="assets/images/stent-cad-2.jpg" alt="CAD cross-section of a lattice stent"><br><i>Stent sections and dimensions in CAD</i></td>
</tr>
</table>

> **Result:** More than 20 prototypes built, and a 15% improvement in stent radial strength.

**Worked with:** SolidWorks, SLA and FDM printing, mechanical testing, tolerancing, FMEA

---

## Anatomy you can hold

*Skull and nasal cavity models built from cadaver scans.*

Before a device goes near a patient, you need to see how it fits. I turned CT and MRI scans of cadaver anatomy into 3D models, separating bone from the nasal structures.

<img src="assets/images/ct-segmentation.jpg" alt="CT segmentation of the skull and nasal cavity in 3D Slicer" width="70%">

*CT segmentation in 3D Slicer.*

From that anatomy I designed nasal stents in SolidWorks, printed models in clear and gray resin, and tested the stents on cadaver heads to check fit. After each round I made changes.

<img src="assets/images/skull-models.jpg" alt="Clear resin skull model next to a gray nasal cavity model" width="50%">

*Printed skull (clear) and nasal cavity (gray) models.*

> **Result:** The models now support device fit checks and preclinical cadaver evaluation.

**Worked with:** Materialise Mimics, 3D Slicer, SolidWorks, resin 3D printing

---

## Smart coffee machine

*A coffee machine paired with a smart cup that senses saliva and recommends how much caffeine to have in a day.*

The idea: a cup with built-in circuits that analyze your saliva, and a machine that uses the result to tell you your daily caffeine amount. I worked on the machine side.

I designed the machine in CAD, including the internal layout, the brew area, and a removable water tank with a lid. I also managed the bill of materials so the design could move toward being built.

<img src="assets/images/coffee-cad.jpg" alt="Transparent CAD view of a coffee machine with a cup under the brew head" width="70%">

*Machine layout in CAD.*

<img src="assets/images/water-tank.gif" alt="Animation of the water tank and lid" width="60%">

*Water tank and lid.*

> **Result:** A complete machine model and bill of materials.

**Worked with:** Fusion 360, CAD assembly design, bill of materials management

---

## Algae photobioreactor

*A reactor designed around surface area, light, and liquid flow.*

Algae output depends on how much surface area and light the culture gets. I designed vertical columns to increase both, then set up tubing to move culture liquid between a flask and the columns, managing flow and pressure. LED lighting runs alongside.

<img src="assets/images/photobioreactor.gif" alt="The working photobioreactor" width="25%">

*The working reactor.*

> **Result:** A working reactor that circulates and lights the culture.

**Worked with:** Fluid handling, pressure management, prototyping

---

## Egg-grabbing robot

*A gripper arm on a mecanum-wheel robot, built for a competition.*

The competition scored robots on collecting eggs from straw. I designed and modeled the grabbing arm, mounted it on the robot, wired the servo motors to an Arduino, and soldered the connections so everything worked together.

<img src="assets/images/robot.jpg" alt="Robot with mecanum wheels and a gripper arm" width="40%">

> **Result:** The robot ran in the competition arena.

**Worked with:** Mechanical design, CAD, Arduino, servo motors, soldering

---

## Making the parts myself

*Waterjet, laser cutting, and thermoforming.*

I like to build what I design, because the machine teaches you things CAD doesn't. I cut a wrench on the WAZER waterjet, laser-cut a BME ruler and hole gauge, and thermoformed a plastic part over a molded form.

<img src="assets/images/fabrication.jpg" alt="Thermoformed model, laser-cut ruler and gauge, and a waterjet-cut wrench" width="70%">

> **Result:** Working with these processes taught me to design for how a part will actually be made.

**Worked with:** WAZER waterjet, Glowforge laser cutter, thermoforming, CNC mill and lathe, injection molding

---

## About me

I like to work out what a device has to do before I draw it, build it quickly, and test it until I know where it fails. Most of my projects sit between anatomy, CAD, 3D printing, and the lab bench, and I'm comfortable at every step, from soldering the wires to writing the procedure so someone else can repeat the test.

I start with the people who will use a device. I've spent more than 60 hours observing surgeries and device use at Guthrie Hospital, and clinician feedback shapes every revision I make.

I'm looking for my next role on a medical device team where I can work across design, testing, and the processes that make a product dependable, from first requirements through verification.

**Education**
- M.Eng., Biomedical Engineering, Cornell University
- B.E., Biotechnology, Amity University, India

**Publication**
- Shaikh E, Talati V, Garg D, Baruah A, Joshi P, Bastikar V. [Conformational Transitions in EGFR Protein Tyrosine Kinase Domain and Their Modulation by Mutants](https://link.springer.com/article/10.1007/s40011-024-01605-4). *Proceedings of the National Academy of Sciences, India Section B: Biological Sciences*, 2025.

---

## Get in touch

I'm open to roles on medical device teams. Email is the quickest way to reach me.

- **Email:** [priyanka.joshi2499@gmail.com](mailto:priyanka.joshi2499@gmail.com?subject=Hello%20from%20your%20portfolio)
- **LinkedIn:** [linkedin.com/in/priyajo](https://www.linkedin.com/in/priyajo)
- **Resume:** [Download (PDF)](resume/Priyanka_Joshi_Resume.pdf)
