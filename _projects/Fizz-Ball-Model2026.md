---
title: "Fizz Ball Model"
excerpt: "We won first place out of 14 teams with a robotic cat that used PID face tracking."
order: 10
summary: >-
  We built a Schrödinger’s cat-inspired robot that won first place out of 14 teams in the engineering Ball Model Competition. My contributions were **systems-level design, mechanical design, and project management**.
tags: ["SolidWorks","Systems Design","Mechanical Design","Project Management","Circuit Design","Computer Vision","ESP32","PID Control"]
header:
  teaser: /assets/images/projects/cat.jpg
---

## Detecting and tracking an observer

The competition called for a model related to our engineering discipline that could also dispense beverages to the judges. We chose Schrödinger’s cat as the concept and used computer vision to detect an observer.

We placed the camera in the cat’s eye and used PID control to track a person’s face while the cat was alive. A laptop handled the high-level vision work, while an ESP32 circuit board controlled the hardware. We powered the system with a benchtop power supply.

{% include project-media.html src="/assets/images/projects/Cat_hi.jpg" alt="Our assembled robotic cat with its raised arm" caption="Our cat waved and used PID face tracking in the Alive state, which persisted until the box door closed." %}

## Door-triggered state transitions

We used three states: **Idle**, **Dead**, and **Alive**. The machine started in Idle. When the box door opened, we selected one random outcome: a 50% chance of entering Dead and a 50% chance of entering Alive. The transition went directly from Idle to the selected state.

In Dead, the LEDs turned red, the cat stayed still, and no drink was given. In Alive, the cat waved, the user received a drink, and PID face tracking continued while the door remained open.

The outcome stayed fixed for that opening. Closing the door returned either state to Idle; opening it again triggered a new 50/50 choice.

{% include project-media.html src="/assets/images/projects/fizz-ball-state-machine.svg" alt="Initial state: Idle. Door opens with a dead outcome: transition to Dead, with 50% probability. Door opens with an alive outcome: transition to Alive, with 50% probability. Door closes: return from either Dead or Alive to Idle. Both states persist while the door remains open." caption="Transition labels show the door event and selected outcome. Each door opening selects the outcome once; closing the door returns the machine to Idle." %}

## Supporting the moving cat

The mechanism did not need to move a significant load, so we chose hobby servos. A thrust bearing supported the rotating cat assembly while a servo controlled its yaw; a second servo moved the arm.

{% include project-media.html src="/assets/images/projects/CatCad.png" alt="SolidWorks model of our robotic cat with its base and raised arm" caption="Our cat assembly uses a thrust bearing for support, leaving the servos to control yaw and the waving arm. Mechanical design was one of my contributions." %}
