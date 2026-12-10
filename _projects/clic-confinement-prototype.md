---
title: "Microfluidic Pressure Control – ScopeSys"
excerpt: "I developed a pressure-control prototype and logged its response to syringe displacement."
order: 2
summary: >-
  During my co-op at ScopeSys, I developed a pressure-control prototype for a microfluidic cell. I integrated sensors and actuators, built a syringe-based test setup, and logged the response in Python to characterize convergence.
tags: ["Microcontrollers","Electronics","Sensors","SolidWorks","3D Printing","Prototyping","Python","C++","Instrumentation"]
header:
  teaser: /assets/images/projects/testRig.jpg
---

## Creating a controlled pressure disturbance

The prototype let us evaluate hardware and the functionality of the company’s technology. To pressurize the cell, I calculated the total tubing volume and selected suitable connectors.

I connected a second syringe so I could manually impose a displacement and observe the system’s response. I modeled the expected pressure as a function of syringe position, using assumptions about the system, and used that relationship to evaluate the recorded data.

{% include project-media.html src="/assets/images/projects/testRig.jpg" alt="The microfluidic pressure-control test rig" caption="The prototype test rig supported syringe-displacement tests and measurements of the pressure-control response." %}

## Instrumentation and response logging

I worked on microcontroller firmware and prototype electronics to integrate the sensors and actuators. I then used Python with pySerial and Matplotlib to collect serial data and examine how quickly the response converged.

## Mechanical integration with the microscope

I designed alignment and manufacturing fixtures in SolidWorks and 3D-printed them to help interface the technology with the microscope and simplify assembly.

{% comment %}
Ryan: provide one shareable pressure trace or convergence result, including the
imposed syringe displacement, model assumptions, and test conditions.
Can you share an image of the microscope alignment or manufacturing fixtures?
{% endcomment %}
