---
title: "Redesign and Development of a Precision Nanofabrication Machine"
permalink: /experience/abcellera/
author_profile: true
---

**Ryan Mahinpey | Mechatronics Design Intern | AbCellera | 2026**

*The specific application, proprietary process details, imagery and quantitative performance specifications have been omitted.*

## Project overview

During my eight-month internship at AbCellera, my primary project was to redesign a nanofabrication machine used in an in-house manufacturing process. The existing machine was functional, but its build quality, mechanical precision and limited documentation presented opportunities for improvement. My objective was to develop a more mechanically robust, intuitive and maintainable system supported by formal engineering requirements and experimental validation.

My responsibilities spanned requirements development, mechanical design, instrumentation, prototyping, manufacturing, electrical system development, embedded firmware, system integration and testing. The project culminated in an assembled and tested machine comprising more than 100 mechanical parts, a custom electrical assembly and embedded control software. I also developed a fabrication-ready printed circuit board (PCB) to consolidate the electrical system.

## Requirements definition and baseline characterization

I began by consulting stakeholders, collecting feedback about the existing machine and spending time operating it myself. This allowed me to understand both the mechanical shortcomings and the practical difficulties encountered by users. I translated these observations into a formal requirements document that addressed mechanical performance, usability, cost, manufacturability and assembly.

An important part of this process was establishing measurable baselines rather than relying exclusively on qualitative observations. I used a dial test indicator to investigate deflection at different locations and developed an accelerometer-based instrumentation setup to characterize structural vibration.

The instrumentation consisted of an accelerometer connected to an ESP32 development board. Wireless communication allowed acceleration data to be streamed to a laptop without requiring a tethered acquisition setup. I developed Python scripts to process the measurements and calculate frequency spectra using the fast Fourier transform (FFT). The acquisition rate was selected to be substantially higher than the frequencies of interest, reducing the risk of aliasing from the targeted vibration modes.

The original machine exhibited pronounced low-frequency vibrations, primarily in the sub-20 Hz range. By comparing the spectral measurements with physical inspection and observed structural motion, I identified likely contributors including play in bolted connections and deflection of supporting brackets. These observations informed the mechanical redesign and established a basis for subsequent comparative testing.

For mechanisms requiring substantial redesign, including a manually adjustable stage and a motorized drive mechanism, I developed alternative concepts and evaluated them using weighted decision matrices. The criteria included performance, cost, manufacturability and assembly constraints. This provided a structured basis for selecting concepts to prototype.

## Precision mechanical design

### Structural architecture and tolerance management

A significant source of mechanical play in the original system was the accumulation of clearances and alignment errors across multiple interconnected brackets. Each additional interface introduced another opportunity for relative movement and tolerance accumulation.

To address this, I developed a custom chassis that served as a common mechanical reference for the surrounding assemblies. Custom brackets were introduced where necessary to improve structural performance or alignment, while commercially available components were retained where they met the requirements. The objective was to reduce unnecessary interfaces without introducing excessive manufacturing complexity.

I used geometric dimensioning and tolerancing (GD&T) to communicate critical alignment requirements, including perpendicularity between mounting surfaces and relative positioning of components in the timing belt assembly. Precision machining tolerances were concentrated on functional interfaces, such as bearing seats, rather than applied indiscriminately across the entire assembly.

I also used SolidWorks finite element analysis to evaluate the response of brackets and the chassis under estimated worst-case loading conditions. These simulations informed decisions about material selection and component thickness. The purpose was to identify potentially excessive deformation and develop sufficiently rigid components without unnecessary material or manufacturing cost.

### Bearing arrangement and mechanical constraint

The motorized drive mechanism required careful control of unwanted axial motion. I developed a two-bearing arrangement in which one bearing established the axial reference, while an adjustable mounting arrangement for the second bearing allowed axial clearance to be taken up during assembly. The intent was to minimize end play while avoiding unnecessary assembly constraints arising from manufacturing tolerances.

The bearing arrangement was integrated into a custom-machined chassis using a specified bearing-seat tolerance. This required consideration of both the commercially available bearing geometry and the manufacturability of its mating interface.

### Motor and transmission selection

The machine required electrically driven motion at relatively low rotational speeds. I selected a stepper motor because it provided a practical means of implementing open-loop motion control without a separate closed-loop speed-control system. The selected architecture also supported controlled motion profiles and driver-based stall detection capabilities.

I selected a timing belt transmission to transfer motion between the motor and the driven shaft. In addition to simplifying assembly, the belt introduced compliance between the motor and driven mechanism, which was intended to mitigate the transmission of step-induced vibration. The transmission was designed around commercially available components to simplify procurement and in-house assembly.

To reduce abrupt mechanical excitation during startup and stopping, I implemented an S-curve motion profile in firmware. Gradually changing acceleration was intended to reduce jerk and avoid unnecessarily exciting structural vibration modes.

## Design for manufacturing and assembly

Because the project involved manufacturing a single machine, tooling-intensive production methods such as injection molding were not appropriate. I instead developed a manufacturing strategy combining CNC-machined components, commercially available hardware and additive manufacturing.

The mechanical assembly contained more than 100 parts, with custom components used selectively where commercially available hardware could not adequately satisfy the requirements. I sourced components through suppliers including McMaster-Carr and Digi-Key.

I selected 6061 aluminum for several custom mechanical components because of its combination of low density, useful structural properties, machinability and thermal conductivity. Where appropriate, the thermal mass of these components also helped moderate transient temperature changes.

When designing CNC-machined parts, I considered tool accessibility, internal corner radii, hole depths and the cost associated with unnecessarily restrictive tolerances. Tight tolerances were reserved for functional interfaces requiring controlled fits or alignment. Black anodizing was specified for relevant components to reduce unwanted optical reflections.

Additive manufacturing played a substantial role in prototyping. I produced and fit-tested prototype components before committing to machined aluminum, allowing assembly clearances and component interfaces to be evaluated early. Most printed prototypes were replaced by machined components in the final assembly, with additive manufacturing retained selectively for applications such as the electronics enclosure.

Maintainability was another important consideration. I standardized fasteners around M6 hardware where practical, provided clearance for hex-key access and considered the sequence in which components would be installed or removed. The goal was to make routine assembly and servicing possible using a conventional hex-key set wherever practical.

Parallel prototyping and repeated fit checks helped reduce manufacturing risk. The machined components did not require a wholesale redesign following delivery, allowing the project to progress into final assembly and integration.

## Experimental mechanical validation

Following mechanical prototyping, I repeated the accelerometer-based vibration measurements to assess the redesigned structure. The resulting frequency spectra exhibited reduced vibration amplitudes and a shift toward higher-frequency content compared with the original machine. Physical inspection also indicated reduced unwanted movement.

For a simplified mechanical mode, natural frequency scales with the square root of the ratio of effective stiffness to effective mass. Consequently, the observed frequency shift was consistent with improved structural rigidity, although frequency changes alone cannot isolate stiffness from changes in mass or boundary conditions. Taken together with the reduced vibration amplitudes and observed reduction in mechanical play, the measurements supported the effectiveness of the redesign.

This iterative approach connected mechanical design decisions to experimental observations rather than relying exclusively on CAD models or simulation.

## Thermal management and optical validation

The existing optical architecture was retained. My responsibilities in this area focused on characterization, component replacement where appropriate, thermal management and validation rather than the original optical design.

Thermal management was important because elevated operating temperatures could damage optical components or degrade their performance. I used component datasheets to establish acceptable operating temperatures and incorporated both passive and active cooling into the mechanical design. Conductive aluminum components and heat sinks provided heat-spreading paths, while fans increased convective heat transfer to the surrounding environment.

I instrumented the system using thermistors and thermocouples. Thermistor measurements were obtained through voltage-divider circuits, and independent thermocouple measurements provided a means of validating the temperature readings. I used National Instruments data acquisition hardware, NI MAX and Python scripts to support testing and integrate measurements with the broader instrumentation workflow.

Testing focused primarily on steady-state operating temperatures. The results were used to assess whether the cooling arrangement maintained components within their specified operating limits. The resulting mechanical and thermal design satisfied the temperature requirements evaluated during testing.

I also performed optical characterization using optical power meters and photodiodes to evaluate the retained optical subsystem and determine whether component replacement was necessary. This allowed me to validate the subsystem without unnecessarily redesigning an existing architecture.

## Electrical system development

### Power distribution and mixed-signal electronics

Following mechanical development, I designed an electrical system that consolidated power distribution, actuator control, sensor acquisition and communication. The machine required power for motors, optical components and low-voltage logic, with different electrical requirements across these subsystems.

The design incorporated DC-DC buck converters, dedicated driver electronics, an ESP32 controller, analog-to-digital and digital-to-analog conversion, and supporting passive components. Thermistor measurements and other analog signals were integrated alongside digital communication and motor-control signals.

I developed and tested the circuitry through breadboard prototyping before constructing a hand-soldered perfboard assembly containing more than 60 components. This provided a functional electrical system for integration while allowing circuit behavior and component interfaces to be evaluated before committing to a PCB layout.

### Signal integrity and electrical robustness

Integrating multiple power and signal domains introduced practical grounding and protection considerations. During prototyping, I observed a small voltage difference between the ground references of interconnected electronics. I addressed this through a common-reference, star-grounding arrangement intended to reduce shared return-path voltage drops.

The electrical design also incorporated decoupling capacitors, current-limiting resistors, transient voltage suppression and reverse-polarity protection where appropriate. These measures were intended to improve electrical robustness and protect sensitive controller interfaces.

### PCB development and design for testability

After establishing functionality through prototyping, I translated the circuitry into a custom PCB using KiCad. The primary objectives were to consolidate wiring, simplify assembly, reduce the potential for connection errors and improve serviceability.

I considered connector placement, internal and external wiring interfaces, component accessibility and manufacturing cost during layout. Test points and a hardware-selectable test mode were included to facilitate debugging and subsystem verification.

The PCB was handed off as a fabrication-ready design. The functional hand-soldered perfboard assembly was used in the completed machine; the PCB itself was not validated as an assembled production board during my internship.

## Embedded firmware and system control

I developed the embedded firmware responsible for machine operation, sensor acquisition, actuator control and user interaction. The software integrated multiple communication interfaces, including I2C, analog acquisition and SPI in the accelerometer instrumentation.

I used FreeRTOS to organize concurrent tasks, separating system-critical operations from user-interface and communication responsibilities. This architecture allowed the controller to manage multiple functions without relying on a single sequential execution loop.

A state-machine architecture was used to organize menu navigation and machine operating logic. This provided explicit operating states and transitions, helping separate user interaction from the underlying hardware-control routines.

Motor-control firmware incorporated S-curve motion profiles to reduce abrupt acceleration changes. The electrical and control architecture also incorporated closed-loop current regulation where required. Application-specific control details are outside the scope of this write-up.

Python served as a complementary tool during development, providing a flexible environment for instrumentation, data acquisition and analysis alongside the embedded firmware.

## System integration and handover

Throughout the project, I used parallel prototyping and regular fit checks to identify mechanical and electrical interface issues before final integration. Rather than waiting for every subsystem to be complete, I tested individual components and assemblies as they became available.

The final machine was assembled, tested and validated against the engineering objectives evaluated during development. The mechanical redesign reduced observable play and vibration, thermal testing demonstrated acceptable operating temperatures, and the electrical assembly and firmware supported integrated machine operation.

The project also produced a formal requirements document, mechanical CAD and manufacturing drawings, electrical designs and embedded firmware. These engineering artifacts provided a more structured foundation for future maintenance and development than the limited documentation available at the beginning of the project.

## Engineering reflections

The most valuable aspect of this project was the opportunity to develop a complete mechatronic system rather than optimize an isolated component. Mechanical precision depended not only on individual part tolerances, but also on the arrangement of interfaces, structural constraints, assembly procedures and actuator behavior. Similarly, thermal and electrical considerations influenced mechanical packaging and system integration.

The project reinforced the importance of establishing measurable requirements before committing to a design. Baseline instrumentation, structured concept selection, rapid prototyping and repeated experimental validation provided a practical framework for making engineering decisions under cost and manufacturing constraints.

It also demonstrated the value of designing for the entire lifecycle of a machine. A technically functional design must also be manufacturable, straightforward to assemble, accessible for troubleshooting and sufficiently documented for subsequent engineers to maintain or improve it.

[Back to work experience]({{ '/experience/' | relative_url }})
