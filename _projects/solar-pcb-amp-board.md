---
title: "Solar PCB Amp Board – UBC Orbit"
excerpt: "I designed an Altium board for comparing sun-sensor amplifier configurations."
order: 9
summary: >-
  I designed a custom PCB in Altium for testing UBC Orbit’s satellite sun sensor. The board let us compare amplifier configurations as part of evaluating the sensor interface.
tags: ["PCB Design","Altium","Analog Design","Firmware"]
header:
  teaser: /assets/images/projects/solar-ss.png
card_contain: true
---

## Making the sensor signals available for comparison

The schematic provides two amplifier channels with separate signal outputs. One connects to the external solar-sensor input; the other connects to the on-board photodiode. Both include feedback components around the op-amp.

{% include project-media.html src="/assets/images/projects/solar-ss.png" alt="Sun-sensor amplifier schematic with two op-amp channels and separate outputs" caption="Separate amplifier outputs provide access to the external sensor channel and the on-board photodiode channel for testing." %}

{% include project-media.html src="/assets/images/projects/SolarPCBSolder.jpg" alt="Soldering the solar-sensor amplifier PCB" caption="Assembly of the custom test board that I designed to compare sun-sensor amplifier configurations." %}

{% comment %}
Ryan: which amplifier configurations or component values did you compare, under
what lighting conditions, and what did the tests show?
{% endcomment %}
