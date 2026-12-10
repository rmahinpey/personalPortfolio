---
title: "Variable Boost Converter"
excerpt: "I designed a 555-timer boost-converter schematic in KiCad to study power electronics."
order: 7
summary: >-
  I designed a variable DC–DC boost converter in KiCad to learn PCB design and power electronics. The documented work is a circuit schematic using a 555 timer to drive the MOSFET gate with PWM.
tags: ["Power Electronics","KiCad","Circuit Design","PCB Design"]
header:
  teaser: /assets/images/projects/dc-schematic.png
card_contain: true
---

## Choosing a timer-driven circuit

I used a 555 timer to control switching at the MOSFET gate. The schematic brings the timer, MOSFET, inductor, diode, and output capacitor together in a boost-converter design.

{% include project-media.html src="/assets/images/projects/dc-schematic.png" alt="KiCad boost-converter schematic with a 555 timer driving a MOSFET" caption="The 555-timer output drives the MOSFET gate; the schematic is the documented design stage of this project." %}

{% comment %}
Ryan: has this design been laid out, fabricated, assembled, or bench-tested?
If tested, provide input/output voltage and current, load conditions, and an
efficiency measurement before using an efficiency claim.
{% endcomment %}
