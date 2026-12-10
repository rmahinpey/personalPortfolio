---
title: "Motor Control Circuit"
excerpt: "I built a motor-speed feedback circuit using optical sensing and PI control."
order: 4
summary: >-
  I built a feedback circuit intended to regulate motor speed using an optical measurement of rotation. The prototype combined analog PI control with digital circuitry and PWM motor drive.
tags: ["Oscilloscope","Waveform Generator","Digital Circuits","Circuit Debugging and Analysis"]
header:
  teaser: /assets/images/projects/feedback.jpg
---

## Measuring speed and closing the loop

The motor rotated a slotted disk between an LED and a photodiode. As the slits passed the light path, the photodiode produced a varying signal tied to the motor’s rotation. Motor speed was the controlled variable; the optical signal supplied feedback.

The control path used that feedback to adjust the PWM motor drive through a PI controller. The project combined a DAC, 8-bit counters, flip-flops, and D latches with analog circuitry.

{% include project-media.html src="/assets/images/projects/feedback.jpg" alt="Breadboard prototype of the motor feedback circuit" caption="The breadboard prototype combined analog and digital circuitry for optical motor-speed feedback." fit="motor" %}

## Prototype and validation

My aim was a stable motor-speed response. The breadboard documents the prototype; a measured response would show how closely it achieved that aim.

{% comment %}
Ryan: provide a scope trace showing the speed reference, measured speed, and
response to a step or load change. Confirm how the photodiode signal was
converted into the PI feedback quantity and how the reference was set.
{% endcomment %}
