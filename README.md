# Design, Build, and Testing of an Axial Flux Motor Using the V-Model Systems Engineering Process
 
**Avery Tidlund**  
Mechanical Engineering  
Independent Study, Fall 2026  
Advisor: Dr. Wilfredo Moreno
 
---
 
## Contents
 
- [Abstract](#abstract)
- [1. Introduction](#1-introduction)
  - [1.1 Systems Engineering and the V-Model](#11-systems-engineering-and-the-v-model)
  - [1.2 Axial Flux Motors](#12-axial-flux-motors)
  - [1.3 Project Goal](#13-project-goal)
- [2. Methodology](#2-methodology)
  - [2.1 Requirements Definition](#21-requirements-definition)
  - [2.2 System Specifications](#22-system-specifications)
  - [2.3 System Architecture](#23-system-architecture)
  - [2.4 Component Design](#24-component-design)
    - [2.4.1 Rotor and Stator Configuration](#241-rotor-and-stator-configuration)
    - [2.4.2 Magnet Selection](#242-magnet-selection)
    - [2.4.3 Slot and Pole Layout](#243-slot-and-pole-layout)
    - [2.4.4 Stator Iron](#244-stator-iron)
    - [2.4.5 Stator Carrier and Potting](#245-stator-carrier-and-potting)
    - [2.4.6 Rotor and Back Iron](#246-rotor-and-back-iron)
    - [2.4.7 Shaft and Bearings](#247-shaft-and-bearings)
    - [2.4.8 Air Gap](#248-air-gap)
    - [2.4.9 Housing Material](#249-housing-material)
    - [2.4.10 Magnetic Circuit](#2410-magnetic-circuit)
    - [2.4.11 Electric Circuit](#2411-electric-circuit)
    - [2.4.12 Thermal Management](#2412-thermal-management)
    - [2.4.13 Motor Controller, Power Source, Position Sensing, and Command Input](#2413-motor-controller-power-source-position-sensing-and-command-input)
  - [2.5 Implementation](#25-implementation)
- [3. Testing Up the V-Model](#3-testing-up-the-v-model)
  - [3.1 Component Test](#31-component-test)
  - [3.2 Integration Test](#32-integration-test)
  - [3.3 System Test](#33-system-test)
  - [3.4 Acceptance](#34-acceptance)
- [4. Results](#4-results)
  - [4.1 Measured Values](#41-measured-values)
  - [4.2 Calculated Values](#42-calculated-values)
  - [4.3 Verification Summary](#43-verification-summary)
- [5. Discussion](#5-discussion)
- [6. Conclusion](#6-conclusion)
- [Acknowledgments](#acknowledgments)
- [References](#references)
 
---
 
## Abstract
 
The purpose of this paper is to document the systems engineering process of taking a product through its full design and build life cycle, and then testing it to check its specifications. The V-model was used to design and build an axial flux motor. A single rotor, single stator design with no stator iron was chosen to keep cost and manufacturing simple. The motor uses a 9 slot, 8 pole layout with a winding factor of 0.945. Each of the 8 rotor poles is made of two stacked N35 neodymium disc magnets (25.4 mm diameter, 6.35 mm total thickness) with a steel back iron behind them. The stator has nine coils of 24 turns of 18 AWG magnet wire wired in a three-phase wye, held in a 3D printed PETG housing with a 1 mm air gap. The motor was run on a 24 V DC power supply with a VESC field oriented control (FOC) motor controller. The controller measured a phase resistance of 180.8 mΩ, a phase inductance of 80.72 µH, and a flux linkage of 7.509 mWb. A separate four-wire resistance test measured 175 mΩ per phase, which is within 3.3 % of the controller value. From these values the torque constant is 0.045 N·m/A and the theoretical no-load speed at 24 V is about 4,400 rpm. The motor reached 2,500 rpm at 24 V. The final motor is 7 in in diameter, weighs 9 lb (4.1 kg), and cost \$331 in total. The axial flux, DC power, diameter, speed, and cost requirements were met. Smooth speed control was not measured and still needs to be tested.
 
## 1. Introduction
 
### 1.1 Systems Engineering and the V-Model
 
Systems engineering is a method of organizing and specifying a project through its entire life cycle. The V-model, shown in Figure 1, is one way of doing this [1]. Each design step on the left side of the V has a matching test step on the right side. Requirements are checked by acceptance testing, the system specification is checked by system testing, the system architecture is checked by integration testing, and each component design is checked by component testing. The use of the V-Model in this project was modified to adapt to this project and application.
 
The main advantage of this method is that each design step also plans how it will be tested at the same time. When the requirements are written, it is already decided how they will be checked. When a component is designed, it is already decided how it will be tested to make sure it meets its specs. On a large project with many parts, this makes it less likely that the project drifts away from its original goal, because each step is checked along the way.
 
<p align="center"><img src="figure-1.png" width="576" alt="V-model structure. Design steps go down the left side and each one is checked by the matching test step on the right side. Adapted from [1]."></p>
 
<p align="center"><b>Figure 1.</b> V-model structure. Design steps go down the left side and each one is checked by the matching test step on the right side. Adapted from [1].</p>
 
### 1.2 Axial Flux Motors
 
To practice product design and systems engineering, the V-model was applied to the design of an axial flux motor. Axial flux motors are a type of electric motor that has some advantages over radial flux motors in certain applications. The main difference is the geometry. An axial flux motor is shaped like a pancake, with a flat rotor disc and a flat stator disc stacked on the shaft, and it can be made very thin. The magnetic flux crosses the air gap parallel to the shaft. In a radial flux motor the rotor sits inside a round stator and the flux crosses the air gap in the radial direction.
 
This change in geometry changes how torque grows with size. The torque of a radial flux motor is roughly proportional to the air gap diameter squared times the stack length:
 
$$
T_{\text{radial}} \approx D^{2}\,L \qquad \text{(1)}
$$
 
The torque of an axial flux motor is roughly proportional to the mean diameter of the magnets cubed [2]:
 
$$
T_{\text{axial}} \approx D_{\text{mean}}^{3} \qquad \text{(2)}
$$
 
This means an axial flux motor can make a lot of torque in a wide and flat shape. A radial flux motor loses torque when its length is shortened to fit in a thin space. Since torque is force times distance from the axis, the magnets and coils near the outer edge make the most torque. The middle of an axial flux motor does not need to be filled with magnets and copper, so it can be left mostly empty without losing much torque. This gives axial flux motors a high torque to weight ratio, which is useful in areas like electric vehicles where space and weight are limited.
 
Radial flux motors are by far the most common motor type today. Market research on electric vehicle motors reports that almost the entire market uses radial flux motors, and that axial flux motors are still at an early stage of adoption [4]. This leaves a lot of room for axial flux motors to grow and improve.
 
### 1.3 Project Goal
 
The goal of this project is to design and build an axial flux motor using the V-model. After the motor is built, tests are done and data is collected to find the motor's electrical properties and check it against its specifications. The project is also an exercise in the full life cycle of designing a prototype and in understanding the many connected variables that affect motor design.
 
## 2. Methodology
 
### 2.1 Requirements Definition
 
The first step of the V-model is to define the requirements of the project and how each one will be checked when the final product is accepted. Four requirements were identified. They are listed in Table 1.
 
**Table 1.** Project requirements and acceptance criteria.
 
| **Requirement**          | **Description**                                                                                    | **Acceptance criterion**                                                               |
|--------------------------|----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| R1. Axial flux motor     | The rotor and stator are flat plates stacked on top of each other with a shaft through the middle. | The rotor and stator in the final motor are parallel to each other and not concentric. |
| R2. Runs on DC power     | The motor runs from a DC power supply or battery.                                                  | The motor runs on a 24 V DC power source.                                              |
| R3. Smooth speed control | The speed of the motor can be controlled smoothly.                                                 | Speed stays within ±5 % of the set speed, shown in graphs of logged speed data.        |
| R4. Cost limit           | Total project cost stays under budget. Changed from \$1,000 to \$500 during the project.           | Total cost of all materials and test equipment is under \$500.                         |
 
The cost limit is a hard requirement, so the other requirements are secondary to it. Anything that would take the project over budget had to be cut or replaced with a cheaper option.
 
### 2.2 System Specifications
 
The system specifications turn the requirements into numbers that can be measured. The specifications and how they will be checked are shown in Table 2.
 
**Table 2.** System specifications and verification methods.
 
| **Parameter**  | **Specification**                | **How it is checked**                                  |
|----------------|----------------------------------|--------------------------------------------------------|
| Outer diameter | 7 in (177.8 mm) or less          | Measure the assembled motor.                           |
| Weight         | As low as possible; no set limit | Weigh the assembled motor.                             |
| Speed          | At least 2,500 rpm               | Run the motor on 24 V and read the speed in VESC Tool. |
 
**Diameter.** The first versions of the motor were 3D printed, and the plan for the final motor was a housing machined out of aluminum. The limit here is the CNC milling machine that is available. The Tormach 770 has a Y-axis travel of 7.5 in, which is the limiting factor. To stay inside this and leave some room for tolerance, the largest motor diameter was set at 7 in.
 
**Weight.** There is no set number the weight has to be under, because many variables affect it. For example, a lighter motor with less material can make the same torque at the same speed as a heavier one by running more current through it, as long as the extra heat can be handled. This needs more thermally conductive materials and a more complex design. Weight was kept as low as possible during design, but it does not have a specific goal.
 
**Speed.** A minimum speed of 2,500 rpm was chosen as the target for this motor.
 
### 2.3 System Architecture
 
The system architecture is the heart of the design process in this project. All of the parts affect each other and the outcome of the final motor, and most choices came down to a cost and benefit trade-off. The subsystems that had to be decided are listed in Table 3 along with the choice made for each one. Each is explained in Section 2.4.
 
**Table 3.** System architecture: subsystems and the choice made for each.
 
| **Subsystem**                  | **Choice**                                                                                 |
|--------------------------------|--------------------------------------------------------------------------------------------|
| Rotor and stator configuration | Single rotor, single stator, no stator iron                                                |
| Magnets                        | N35 neodymium discs, 25.4 mm diameter, two stacked per pole (6.35 mm), 8 poles             |
| Slot and pole layout           | 9 slots, 8 poles, winding factor 0.945                                                     |
| Stator winding                 | 9 coils, 24 turns of 18 AWG magnet wire, 3 coils in series per phase, wye connection       |
| Stator carrier                 | Coils held in the stator housing; thermally conductive potting epoxy chosen                |
| Rotor and back iron            | 160 mm rotor with a steel back iron behind the magnets; magnet inner diameter 88 mm        |
| Shaft and bearings             | Rotor and shaft as one part; 40 mm bore radial bearing (52 mm OD) and 51108 thrust bearing |
| Air gap                        | 1 mm, set by the rotor sitting on the thrust bearings                                      |
| Housing                        | 3D printed PETG prototype; machined aluminum planned                                       |
| Thermal management             | Not included because of cost                                                               |
| Motor controller               | Flipsky VESC FOC motor controller                                                          |
| Power source                   | 24 V DC bench power supply                                                                 |
| Rotor position sensing         | Sensorless (back-EMF); open-loop start below 1,000 rpm                                     |
| Command input                  | Current, voltage, and speed set in VESC Tool                                               |
 
### 2.4 Component Design
 
#### 2.4.1 Rotor and Stator Configuration
 
The first choice that needed to be made was the rotor and stator configuration. There are many options and each has its own pros and cons. The simplest option is a single stator and single rotor. It is the easiest to design and build: a stator fixed to the housing sits parallel to a rotor attached to the shaft. The main problem with this layout, which does not affect radial flux motors, is the strong axial force. The magnets on the rotor are strongly pulled toward the stator, and depending on the magnet strength this force can be hundreds or thousands of newtons. A small air gap is needed in an electric motor, and if the rotor is even slightly out of balance, one side is pulled closer to the stator than the other. This makes the pull on that side even stronger and closes the gap further. Without something to stop it, this can keep going until the rotor touches the stator and grinds, which destroys the motor.
 
One way to fix this is a double stator, single rotor design. A second stator on the other side of the rotor pulls with the same force in the opposite direction, so the net axial force on the rotor is zero. The downside is a more complex design and twice the copper, since every coil has to be made twice. Another option is a double rotor, single stator design with the stator in the middle. This also cancels the axial force, but it doubles the number of magnets and the rotor weight and makes it harder to build.
 
A single stator, single rotor design was chosen for this project. Axial thrust bearings, which let the rotor spin smoothly under large axial forces, were cheap and can handle much more axial force than a motor of this size makes. Magnets are expensive and the project had a cost limit, so keeping this part of the design simple greatly reduced the overall cost.
 
#### 2.4.2 Magnet Selection
 
Neodymium magnets are the strongest for their size and weight, which makes them the preferred magnet type. For a round rotor disc, the ideal magnet shape is a pie shape, but these are very hard and expensive to order, so they were ruled out. Rectangle magnets are much easier to get, but on a round rotor they crowd together near the middle and are far apart at the outer edge, where most of the torque is made. Rectangles only work well with a high pole count. Disc magnets put more magnet area near the outer edge than rectangles do. They are also cheap and easy to find, and round coils are easy to make and line up with them.
 
Stronger magnets give more motor output. Ideally the magnets would be a high temperature grade, such as SH grade (rated to about 150 °C), to handle the heat inside the motor, but these could not be obtained for this project. N35 grade magnets were chosen instead, in 25.4 mm (1 in) diameter and 3.175 mm (1/8 in) thickness. N35 magnets have a maximum operating temperature of about 80 °C. Since these magnets are fairly cheap, the motor could be upgraded later to a stronger grade such as N42 or N52 to increase its torque.
 
#### 2.4.3 Slot and Pole Layout
 
Next, the number of stator slots and rotor magnet poles was decided. There is a lot of data available on different slot and pole combinations and how to wind them. An online winding calculator [5] was used to compare the options. Two things were compared. The first is the number of cogging steps per turn, which is the least common multiple (LCM) of the slot and pole numbers. Cogging steps are the positions where the magnets want to settle. More cogging steps means each one is weaker and the motor turns more smoothly at low speed. The second is the winding factor *k*<sub>w</sub>, a number between 0 and 1 that shows what percentage of the ideal voltage the winding actually produces. The slot and pole numbers cannot be the same or the motor would not turn, so some magnets are always only partly lined up with the coils. Because of this, the voltages of the coils in a phase do not peak at exactly the same time and their total is less than the ideal [6], [7, Sec. 3.8]. The winding factor is the pitch factor *k*<sub>p</sub> times the distribution factor *k*<sub>d</sub>:
 
$$
k_w = k_p\,k_d \qquad \text{(3)}
$$
 
The two best options are compared in Table 4 and shown in Figures 2 and 3.
 
**Table 4.** Comparison of the two slot and pole options [5].
 
| **Parameter**                | **12 slots, 14 poles** | **9 slots, 8 poles**           |
|------------------------------|------------------------|--------------------------------|
| Cogging steps per turn (LCM) | 84                     | 72                             |
| Winding factor               | 0.933                  | 0.945                          |
| Magnets needed               | 14                     | 8                              |
| Coils to wind                | 12                     | 9                              |
| Phase coil layout            | Phases skip slots      | Phase coils next to each other |
 
<p align="center"><img src="figure-2.png" width="346" alt="Winding layout for 12 slots and 14 poles, from [5]."></p>
 
<p align="center"><b>Figure 2.</b> Winding layout for 12 slots and 14 poles, from [5].</p>
 
<p align="center"><img src="figure-3.png" width="346" alt="Winding layout for 9 slots and 8 poles, the layout used in this motor, from [5]."></p>
 
<p align="center"><b>Figure 3.</b> Winding layout for 9 slots and 8 poles, the layout used in this motor, from [5].</p>
 
The 12 slot, 14 pole option has more cogging steps and a high winding factor of 0.933. The problem is the cost. It needs 14 magnets and 12 coils, which means more magnets to buy and more hand winding, which takes more time and leaves more room for error. The 9 slot, 8 pole option has slightly fewer cogging steps, but this is still high compared to other options, and it has a better winding factor of 0.945. It needs fewer magnets and coils, so it costs less and is quicker to build. The wiring is also simpler, since the coils of each phase are next to each other with no skipped slots. The small difference in cogging steps was not enough to outweigh these benefits, so 9 slots and 8 poles was chosen. Also, since this motor has no stator iron (Section 2.4.4), cogging is already very small.
 
#### 2.4.4 Stator Iron
 
Most motors have iron stator teeth, which help in two ways. First, they give a rigid structure that holds the coils in place against the magnetic forces during operation, which also helps keep the air gap accurate. Second, they give the magnetic flux an easy, low reluctance path through the coils. This reduces flux leakage and helps protect the magnets from demagnetizing. Magnets create their own demagnetizing field, and how strong it is depends on the permeance coefficient of the path the flux travels through. A low reluctance path raises the permeance coefficient, so the magnet operates high on its B-H curve, far from the knee. This gives more flux and more margin against demagnetization [7, Secs. 4.2 and 4.3].
 
The problem with stator teeth is that iron conducts electricity, and while it sits in the coils it sees a magnetic field that keeps changing. This creates electric currents that swirl around inside the iron, called eddy currents. Eddy currents do no useful work and create unwanted heat. To reduce them, stator teeth are made from very thin insulated layers so each eddy current is much smaller. This is expensive and takes a long time to make. Iron is also heavy, and adding it to all 9 slots would add a lot of weight. For these reasons stator teeth were not used.
 
#### 2.4.5 Stator Carrier and Potting
 
The coils still need to be held in place inside the motor. Removing the stator iron avoided eddy currents in the stator and reduced weight. However, flux travels through the coils and back around to the other magnet pole. If the coils sat directly on aluminum, which conducts electricity, eddy currents would be created in the aluminum housing. Thermally conductive potting epoxy was chosen to solve this. It is a strong two part epoxy that locks the coils in place so small vibrations cannot wear down the wire insulation. It does not conduct electricity, so no eddy currents form in it, and it conducts heat away from the coils. In the design, the coils are placed in a mold and the epoxy goes 6.35 mm (1/4 in) past the bottom of the coils. This gives the returning flux room to get back to the magnet poles while mostly staying out of the planned aluminum housing. Potting epoxy is very expensive, so the best one available for the price was chosen. Since the final housing is made out of PETG and not aluminum due to cost the additional 6.35mm space at the bottom of the coils was not made.
 
#### 2.4.6 Rotor and Back Iron
 
In an axial flux motor, torque comes from the magnets being a distance away from the axis. The farther out they are, the more torque they make. Magnets and coils near the axis make almost no torque but still add heat, weight, and cost. Studies of axial flux motors put the best ratio of inner to outer magnet radius at about 0.58 [2]. With the 7 in outer diameter and the space needed between the rotor and the housing, a rotor diameter of 160 mm was chosen with the magnet inner diameter at 88 mm. This gives a ratio of 88/160 = 0.55, which is close to the best value and lets the magnets sit neatly over the coils.
 
The spacing of the coils and magnets took many design changes, since the thickness and height of the coils can be changed. Two 3.175 mm thick disc magnets were stacked for each pole, for a total height of 6.35 mm. A general recommendation is that the coils should be about the same thickness as the magnets, so the coils were designed at 6 mm, with the extra 0.35 mm left for the coil tape that holds them in shape. A 1 mm gap was also added in the stator housing to allow for any expansion in the coils or tape and to keep them from rubbing the rotor.
 
A steel back iron was added behind the magnets during the build (Section 2.5). The back iron gives the flux an easy path between neighboring magnets on the rotor side, which increases the flux in the air gap. Since the back iron spins with the magnets, the field inside it barely changes, so it has almost no eddy current loss. The final rotor is shown in Figure 4.
 
<p align="center"><img src="figure-4.jpg" width="528" alt="(a) Final rotor with the magnets in place. (b) The two rotor and shaft halves fastened together before installation."></p>
 
<p align="center"><b>Figure 4.</b> (a) Final rotor with the magnets in place. (b) The two rotor and shaft halves fastened together before installation.</p>
 
#### 2.4.7 Shaft and Bearings
 
The main limit on the shaft was the low cost manufacturing available, which was 3D printing. To keep things simple, the rotor and shaft were designed as one part. The housing holds two identical rotor and shaft halves joined by three bolts through the middle. Since the center of the motor has no magnets or coils, the shaft was made extra wide for strength and to keep the rotor from tipping and closing the air gap under the axial magnetic force. All bearings have a 40 mm bore. A radial ball bearing with a 52 mm outer diameter and a 51108 thrust bearing (60 mm outer diameter) were used. The radial bearings keep the shaft centered so it does not wobble, and the thrust bearings carry the axial force. Each type of bearing is weak in the direction the other one is strong, so using both covers both loads. The printed parts and bearings before assembly are shown in Figure 5.
 
<p align="center"><img src="figure-5.jpg" width="326" alt="Final printed stator housing with the radial bearing installed (back), and the rotor with the shaft and thrust bearing (front), before assembly."></p>
 
<p align="center"><b>Figure 5.</b> Final printed stator housing with the radial bearing installed (back), and the rotor with the shaft and thrust bearing (front), before assembly.</p>
 
#### 2.4.8 Air Gap
 
A common air gap for small electric motors is about 1 mm. A small air gap helps in two ways. First, the flux in the gap gets weaker as the gap gets bigger compared to the magnet thickness, so a smaller gap gives more torque. For a magnet of thickness *l*<sub>m</sub> with a steel return path, ignoring leakage, the flux density in the gap is about [7, Sec. 4.3]:
 
$$
B_g \approx \frac{B_r\,l_m}{l_m + \mu_{rec}\,g} \qquad \text{(4)}
$$
 
where *B*<sub>r</sub> is the magnet's remanence, *μ*<sub>rec</sub> is the recoil permeability (about 1.05 for N35), and *g* is the gap length. Second, a bigger gap lowers the permeance coefficient and moves the magnet's operating point closer to the knee of its B-H curve. The knee moves as the magnet gets hotter, so a bigger gap lowers the temperature the magnets can reach before they are permanently demagnetized [7, Sec. 4.2].
 
The target was 1 mm, but because 3D printing is less precise, the first design used a 2 mm gap. Being too close would damage the motor right away, while a larger gap only lowers the torque, so safety was chosen over torque. The air gap is easy to set in this design because it is set by the size of the rotor and shaft, which sit directly on the thrust bearings. This also means it can be adjusted with spacers (Section 2.5).
 
#### 2.4.9 Housing Material
 
Since the motor was 3D printed, several filaments were considered. PETG was chosen for its stiffness and higher heat tolerance. The N35 magnets have a maximum operating temperature of 80 °C, so the filament only needed to handle a higher temperature than the magnets. As long as it does, the housing material does not limit the motor.
 
#### 2.4.10 Magnetic Circuit
 
The magnetic circuit can be designed in a similar way to an electric circuit. The magnets act like the source and the air gap, coils, and return paths act like resistances (reluctances). In this motor the main design choices were the slot and pole layout and its winding factor, the number of coils, the magnet thickness, the air gap, the back iron, and the housing material. Stacking two magnets per pole doubles the magnet thickness, which raises the permeance coefficient and the flux in the air gap. Since there is no stator iron, the flux has to cross the whole coil area as well as the air gap, so the effective magnetic gap is much larger than the 1 mm physical gap. The rotor back iron is the only low reluctance part of the circuit.
 
#### 2.4.11 Electric Circuit
 
The stator has nine coils of 24 turns of 18 AWG magnet wire. The three coils in each phase are connected in series, and the three phases are wired in a wye. The motor runs on a 24 V DC supply through the motor controller. Since the motor has four pole pairs, the electrical frequency is four times the mechanical rotation speed.
 
#### 2.4.12 Thermal Management
 
Thermal management is very important if a motor will be run hard or for long periods of time. This motor only needed to run for testing, so thermal management was left out of this design. The thermally conductive potting epoxy was chosen to help pull heat away from the coils, and an aluminum housing would also help remove heat if the budget allowed. Any further cooling was well outside the budget.
 
#### 2.4.13 Motor Controller, Power Source, Position Sensing, and Command Input
 
Motor control theory is a very large topic and was not part of the design work. A Flipsky VESC motor controller was bought to run this motor. It was chosen because it can handle well above the maximum power expected from this motor, and because it has established software and resources for detecting and running motors [8], [9]. This allowed the motor to be controlled without needing to get into control theory and programming. Power came from a 24 V DC bench power supply, which removed the extra variables a battery would add.
 
There are several options for finding rotor position, such as Hall sensors and magnetic encoders. Above about 1,000 rpm, the controller can estimate rotor position from the back-EMF of the motor, which works well for this application, so no extra sensors were needed. The switch to sensorless control was set at 4,000 electrical rpm (ERPM), which is 1,000 rpm for a motor with four pole pairs. Limits such as current and voltage and the desired speed were set in VESC Tool.
 
### 2.5 Implementation
 
Building the motor took a few tries to get right. This included printing the housing several times with small design changes, changing the depth of the bearing pockets, and changing the size, turn count, and placement of the coils. At first a single 3.175 mm magnet was used for each pole with no back iron. With this setup the flux linkage was too low for the VESC to detect the motor in its setup wizard. When a steel back iron was placed behind the magnets, it guided the flux path much better and the flux linkage became high enough to be detected. The magnets were then doubled up to 6.35 mm per pole to increase the flux even more.
 
The second prototype is shown in Figure 6, and the second version of the rotor and stator is shown in Figure 7. In the second version the magnets were glued into pockets in the rotor with alternating polarity, and each coil was labeled with its phase (A, B, or C) on the stator to keep the wiring correct.
 
<p align="center"><img src="figure-6.jpg" width="326" alt="First prototype of the motor, with the coil leads joined by wire connectors."></p>
 
<p align="center"><b>Figure 6.</b> Second prototype of the motor, with the coil leads joined by wire connectors.</p>
 
<p align="center"><img src="figure-7.jpg" width="528" alt="Second version of the motor. (a) Rotor with the magnets glued in place and the north poles marked. (b) Stator housing with the coils labeled by phase."></p>
 
<p align="center"><b>Figure 7.</b> Second version of the motor. (a) Rotor with the magnets glued in place and the north poles marked. (b) Stator housing with the coils labeled by phase.</p>
 
It was also found that the air gap could be reduced to 1 mm by printing spacers of different thicknesses. If the print tolerances made the air gap too small, a spacer could be added to increase it without changing the design. In the end the spacers were not needed, because the printer was accurate enough to reach the revised 1 mm air gap from the previous 2mm chosen for safety tolerance.
 
## 3. Testing Up the V-Model
 
Once all of the components were built or bought, testing began, moving up the right side of the V-model from component tests to acceptance.
 
### 3.1 Component Test
 
The number of turns on each coil was counted twice to make sure every coil had the same number of turns. Each coil was wound in the same mold so they all had the same height and diameter, and then they were taped with coil tape on three sides to hold their shape. The resistance of each coil was measured with a multimeter to make sure they would all behave the same in the motor. This also helps catch damage to the wire insulation. If the insulation was cut, it could short some of the turns together and the coil would read a lower resistance. Checking the turn count and resistance of every coil made sure the coils were good before the motor was run.
 
Next the coils were placed in the stator housing, all facing the same way. The wire ends were stripped and the coils were connected in a wye. To check the wiring, the resistance of each phase was measured to make sure they were all equal and had no shorts. The resistance line to line was also checked to make sure those were equal too. Based on the phase resistance of 180.8 mΩ found later (Section 4), each coil is about 60 mΩ, since there are three coils in series per phase. The final stator with all nine coils taped and installed is shown in Figure 8.
 
<p align="center"><img src="figure-8.jpg" width="326" alt="Final stator housing with all nine coils taped, installed, and wired in a wye, with the three phase leads coming out."></p>
 
<p align="center"><b>Figure 8.</b> Final stator housing with all nine coils taped, installed, and wired in a wye, with the three phase leads coming out.</p>
 
### 3.2 Integration Test
 
This step comes after putting the whole motor together and checking that the tolerances and dimensions are correct. Spinning the motor by hand showed that nothing was scraping or touching. On the first assembly, the shaft was much harder to turn than expected. After looking at the possible causes, it was found that the rotor had been made 1 mm too thick. This pushed axial force onto the radial bearings when the housing was bolted together, so they could not spin smoothly. After the rotor was made thinner and the motor was put back together, the extra friction went away and the motor spun as expected.
 
Next the phase leads were connected to an oscilloscope and the motor was spun by hand at a steady speed. The AC voltage made in the coils showed up as a smooth sine wave. This was done for every pair of leads, and the sine wave was continuous for all of them. This confirmed that the magnets and coils were working together correctly and that no magnets or coils had been installed backwards.
 
### 3.3 System Test
 
For the system test, the motor was connected to a 24 V bench power supply through the VESC, and the FOC motor setup wizard was run to detect the motor's parameters. The wizard finds the coil inductance, flux linkage, and resistance. During the first tries the motor would twitch but would not spin. The detected values did not make sense (Figure 9). The resistance read 1205.60 mΩ, more than six times the final value, and the flux linkage read 1000.00 mWb, which is the value the VESC shows when the flux linkage measurement fails.
 
<p align="center"><img src="figure-9.png" width="346" alt="First FOC detection result in VESC Tool, with wrong values caused by a dead phase and high connector resistance."></p>
 
<p align="center"><b>Figure 9.</b> First FOC detection result in VESC Tool, with wrong values caused by a dead phase and high connector resistance.</p>
 
Other motors that were known to work were connected to the same controller and ran fine. This showed that the software and the controller were not the problem, and that the problem was somewhere in the motor or its connections. The test setup with a known working motor is shown in Figure 10. Testing with a multimeter and a four-wire resistance test found three problems.
 
<p align="center"><img src="figure-10.jpg" width="326" alt="Test setup used to confirm that the VESC and VESC Tool worked correctly with a known working motor."></p>
 
<p align="center"><b>Figure 10.</b> Test setup used to confirm that the VESC and VESC Tool worked correctly with a known working motor.</p>
 
In the four-wire test, the bench power supply was set to constant current and pushed 2 A through two motor leads, while a multimeter measured the voltage directly at the motor terminals. The resistance is the voltage divided by the current. Because the multimeter probes carry almost no current, this method leaves out the resistance of the test leads and clips.
 
The first problem was that the insulation had not been fully removed from the motor lead ends, so they did not make good contact with the controller phase wires. The second problem was that on one phase, the lever-style push-in wire connector had clamped onto the wire insulation instead of the wire, so that phase had no connection at all. This made one whole phase dead. The third problem was that the push-in connectors were adding a lot of resistance. With 2 A flowing, the voltage measured line to line across the connectors was about 1.0 V, but only 0.76 V directly at the motor terminals. This means the connectors added about 0.12 Ω to each line to line path, which is about 32 % more than the actual value. This had not shown up in the component tests because the connectors were outside the coils.
 
After the connectors were removed, the leads were properly stripped, and all the wires were soldered directly, the four-wire test read 0.70 V line to line at 2 A. The setup wizard then worked, and the motor ran right away. The final detected values are shown in Figure 11 and discussed in Section 4.
 
<p align="center"><img src="figure-11.png" width="384" alt="Final FOC values detected by VESC Tool after the connection problems were fixed."></p>
 
<p align="center"><b>Figure 11.</b> Final FOC values detected by VESC Tool after the connection problems were fixed.</p>
 
### 3.4 Acceptance
 
The final step is to compare the finished motor to the original requirements in Table 1. The motor is an axial flux motor (R1), it runs on a 24 V DC source (R2), and the total cost of \$331 is under the \$500 limit (R4). The motor speed responded to the commands from VESC Tool, but the speed was not logged and compared to the ±5 % limit, so smooth speed control (R3) still needs to be tested. The full results are given in Table 7.
 
## 4. Results
 
### 4.1 Measured Values
 
The measured values of the finished motor are listed in Table 5. The VESC reports values per phase. The four-wire test gives the line to line resistance *R*<sub>LL</sub>. In a wye connection the line to line path goes through two phases, so the phase resistance is half of it:
 
$$
R_{ph} = \frac{R_{LL}}{2} = \frac{V_{LL}}{2I} \qquad \text{(5)}
$$
 
**Table 5.** Measured values of the finished motor.
 
| **Parameter**                                               | **Value**              | **Source**                       |
|-------------------------------------------------------------|------------------------|----------------------------------|
| Outer diameter                                              | 7 in (177.8 mm)        | Measured                         |
| Weight                                                      | 9 lb (4.1 kg)          | Measured                         |
| Rotor diameter / magnet inner diameter                      | 160 mm / 88 mm         | Design                           |
| Air gap                                                     | 1 mm                   | Design and assembly              |
| Pole pairs, *p*                                             | 4                      | Design                           |
| Line to line voltage at 2 A, four-wire test                 | 0.70 V                 | Measured                         |
| Line to line resistance, *R*<sub>LL</sub>                   | 0.350 Ω                | Four-wire test                   |
| Phase resistance, *R*<sub>ph</sub>                          | 175 mΩ                 | Four-wire test                   |
| Phase resistance, *R*                                       | 180.8 mΩ               | VESC detection                   |
| Phase inductance, *L*                                       | 80.72 µH               | VESC detection                   |
| Inductance difference, *L*<sub>q</sub> − *L*<sub>d</sub>    | 2.18 µH                | VESC detection                   |
| Flux linkage, *λ*                                           | 7.509 mWb              | VESC detection                   |
| Current controller gains, *K*<sub>P</sub> / *K*<sub>I</sub> | 0.0807 / 180.83        | VESC detection                   |
| Observer gain                                               | 17.74 × 10<sup>6</sup> | VESC detection                   |
| Sensorless switch speed                                     | 4,000 ERPM (1,000 rpm) | VESC setting                     |
| Top speed reached                                           | 2,500 rpm at 24 V      | VESC Tool (current not recorded) |
| Total project cost                                          | \$331                  | Purchase records                 |
 
### 4.2 Calculated Values
 
More values were calculated from the measured ones. The electrical speed *ω*<sub>e</sub> is the mechanical speed *ω*<sub>m</sub> times the number of pole pairs:
 
$$
\omega_e = p\,\omega_m, \qquad f_e = \frac{p\,n}{60} \qquad \text{(6)}
$$
 
where *n* is the speed in rpm. The highest phase voltage the controller can make from a DC supply *V*<sub>dc</sub> is about *V*<sub>dc</sub>/√3, and the back-EMF of each phase is *ω*<sub>e</sub>*λ*. Setting these equal gives the theoretical no-load speed:
 
$$
n_0 = \frac{60\,V_{dc}}{2\pi\sqrt{3}\,p\,\lambda} \qquad \text{(7)}
$$
 
The torque constant (per amp of peak phase current) and the electrical time constant are:
 
$$
K_t = \frac{3}{2}\,p\,\lambda, \qquad \tau_e = \frac{L}{R} \qquad \text{(8)}
$$
 
The calculated values are listed in Table 6.
 
**Table 6.** Values calculated from the measured data.
 
| **Parameter**                                                                 | **Value**            | **Equation** |
|-------------------------------------------------------------------------------|----------------------|--------------|
| Theoretical no-load speed at 24 V, *n*<sub>0</sub>                            | ≈ 4,400 rpm          | (7)        |
| Speed constant, *K*<sub>v</sub> = *n*<sub>0</sub> / *V*<sub>dc</sub>          | ≈ 184 rpm/V          | (7)        |
| Torque constant, *K*<sub>t</sub>                                              | 0.045 N·m/A          | (8)        |
| Electrical time constant, *τ*<sub>e</sub>                                     | 0.45 ms              | (8)        |
| Electrical frequency at 2,500 rpm, *f*<sub>e</sub>                            | 167 Hz (10,000 ERPM) | (6)        |
| Top speed reached / theoretical no-load speed                                 | 57 %                 | (7)        |
| Inductance difference / inductance, (*L*<sub>q</sub> − *L*<sub>d</sub>) / *L* | 2.7 %                | Table 5      |
| Difference between four-wire and VESC phase resistance                        | 3.3 %                | Table 5      |
| Estimated resistance per coil (3 coils per phase)                             | ≈ 60 mΩ              | Table 5      |
 
### 4.3 Verification Summary
 
Table 7 shows the result for each requirement and specification.
 
**Table 7.** Results for each requirement and specification.
 
| **Item**                 | **Target**                                | **Result**                                        | **Status** |
|--------------------------|-------------------------------------------|---------------------------------------------------|------------|
| R1. Axial flux motor     | Rotor and stator parallel, not concentric | Single rotor and single stator discs on one shaft | Met        |
| R2. Runs on DC power     | Runs on a 24 V DC source                  | Ran on a 24 V DC bench supply                     | Met        |
| R3. Smooth speed control | Within ±5 % of set speed                  | Speed responded to commands; not logged           | Not tested |
| R4. Cost limit           | Under \$500                               | \$331                                             | Met        |
| Outer diameter           | 7 in or less                              | 7 in                                              | Met        |
| Weight                   | As low as possible                        | 9 lb (4.1 kg)                                     | Recorded   |
| Speed                    | At least 2,500 rpm                        | 2,500 rpm at 24 V                                 | Met        |
 
## 5. Discussion
 
**Resistance.** The four-wire phase resistance of 175 mΩ and the VESC value of 180.8 mΩ are within 3.3 % of each other. The small difference likely comes from the extra wire and connections in the VESC measurement and from small changes in coil temperature between tests. This shows that the VESC detection is accurate once the connection problems are fixed. The system test also showed that connector resistance of about 0.1 Ω matters a lot in a motor where each phase is under 0.2 Ω, and that this kind of problem cannot be found in component testing. For low resistance motors, the leads should be soldered or use connectors rated for high current, and resistance should be measured with a four-wire test at the motor terminals.
 
**Flux linkage.** The flux linkage of 7.509 mWb. The flux has to cross the whole coil area and the air gap with only the rotor back iron to help it, so the effective gap is much bigger than the 1 mm physical gap, and a lot of the flux leaks between neighboring magnets [7, Sec. 4.3]. This matches what happened during the build, since the motor could not be detected at all until the back iron was added. The flux linkage could be raised by adding a second rotor with back iron on the other side of the stator, which would also cancel the axial force, by making the coils and air gap thinner, or by using stronger magnets. The flux linkage should also be checked by measuring the back-EMF at a known speed.
 
**Inductance.** The phase inductance of 80.72 µH is low, and the inductance difference of 2.18 µH is only 2.7 % of it, so the inductance is almost the same in every rotor position. Both of these are expected for a motor with no stator iron, since there is no iron to guide the coil's flux.
 
**Speed and torque.** The flux linkage gives a speed constant of about 184 rpm/V and a theoretical no-load speed of about 4,400 rpm at 24 V. The highest speed reached was 2,500 rpm, which is 57 % of this. Since the current was not recorded, it is not known whether the speed was limited by the speed command, the current limit, friction, or the controller. The torque constant of 0.045 N·m/A means that 20 A of peak phase current would make about 0.9 N·m of torque.
 
**Weight.** The motor weighs 9 lb (4.1 kg). The PETG housing, steel back iron, large bearings, and wide shaft all add to this, and they were chosen to make the motor easy to build and stiff rather than light. There was no set weight limit, but a machined aluminum housing, a thinner back iron, and a lighter shaft would make the motor much lighter.
 
**Systems engineering process.** The V-model worked well for finding problems. The component tests checked that the coils were all the same, the integration test found the rotor that was too thick and confirmed the magnets and coils were installed correctly, and the system test found the connection problems outside the components. Since each problem was found at the first level that could catch it, there were only a few possible causes to look at each time. The process also made the trade-offs clear, such as cutting thermal management to stay under the cost limit.
 
## 6. Conclusion
 
An axial flux motor with a single rotor, a single stator, no stator iron, and a 9 slot, 8 pole layout was designed, built, and tested using the V-model. The finished motor is 7 in in diameter, weighs 9 lb, and cost \$331 in total. The VESC measured a phase resistance of 180.8 mΩ, which matched a separate four-wire test within 3.3 %, a phase inductance of 80.72 µH, and a flux linkage of 7.509 mWb. From these, the torque constant is 0.045 N·m/A and the theoretical no-load speed is about 4,400 rpm at 24 V. The motor ran sensorless on a 24 V DC supply and reached 2,500 rpm. The axial flux, DC power, diameter, speed, and cost requirements were met. Smooth speed control still needs to be tested. Future work includes logging speed to test speed control, measuring back-EMF at a known speed to check the flux linkage, measuring inductance with an LCR meter, and building a double rotor version to raise the flux linkage and cancel the axial force.
 
## Acknowledgments
 
The author thanks Dr. Wilfredo Moreno for advising this independent study.
 
Thanks to Dr. Keith Klontz for advising this independent study thru recommendations of best practices and magnet and design considerations as well as reading recommendations on the subject.
 
## References
 
[1] K. Forsberg and H. Mooz, "The relationship of system engineering to the project cycle," in *Proc. 1st Annu. Symp. National Council on Systems Engineering (NCOSE)*, Chattanooga, TN, USA, 1991.
 
[2] J. F. Gieras, R.-J. Wang, and M. J. Kamper, *Axial Flux Permanent Magnet Brushless Machines*, 2nd ed. Dordrecht, The Netherlands: Springer, 2008.
 
[3] IDTechEx, "IDTechEx reveals emerging electric motor technologies for the EV market," PR Newswire, 2021. [Online]. Available: https://prnewswire.com/news-releases/idtechex-reveals-emerging-electric-motor-technologies-for-the-ev-market-301386482.html
 
[4] IDTechEx, "Electric motors for electric vehicles 2026-2036: Technologies, materials, markets, and forecasts." [Online]. Available: https://www.idtechex.com/eMotor
 
[5] Lambertus, "Bewicklungsrechner (winding calculator)." [Online]. Available: http://www.lambertus.info/bewicklungsrechner.html
 
[6] D. Ouamara, F. Dubas, S. A. Randi, M. N. Benallal, and C. Espanet, "General calculation of winding factor for multi-phase/-layer electrical machines irrespective of poles number," *Acta Polytechnica*, vol. 59, no. 2, pp. 153-161, 2019, doi: 10.14311/AP.2019.59.0153.
 
[7] J. R. Hendershot Jr. and T. J. E. Miller, *Design of Brushless Permanent-Magnet Motors*. Hillsboro, OH, USA, and Oxford, U.K.: Magna Physics Publishing and Clarendon Press, 1994.
 
[8] Trampa Boards, "VESC Tool motor setup wizard." [Online]. Available: https://cdn.shopify.com/s/files/1/0011/4039/1996/files/Motor_Setup_Wizard.pdf
 
[9] B. Vedder, "VESC firmware (bldc)." GitHub repository. [Online]. Available: https://github.com/vedderb/bldc
 
