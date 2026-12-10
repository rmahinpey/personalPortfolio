---
title: "Pet Rescue Robot"
excerpt: "I designed a custom skid wheel for a six-week autonomous rescue-robot build."
order: 1
summary: >-
  In six weeks, three teammates and I designed, prototyped, and manufactured an autonomous robot for UBC’s Engineering Physics competition. I designed its custom skid wheel to cross the course’s wooden debris, using obstacle measurements to guide the geometry.
tags: ["Machining","ESP32","Computer Vision","Sensors","KiCad","Raspberry Pi","SolidWorks","Systems Design","Controls"]
header:
  teaser: /assets/images/projects/robot-summer.jpg
---

## Designing for the course

The robot had two minutes to collect plush “pets.” We built it from scratch using laser-cut, 3D-printed, and machined parts. The short schedule made ease of prototyping a central part of our team’s design decisions.

We chose a camera and trained neural network for pet detection. In our sensor testing, magnetometers were prone to noise and needed to be close to the magnets inside the pets. The camera offered a broader field of view and detection range.

## A skid wheel shaped by the debris

We used PID-controlled line following on the course’s black line, but a cluster of wooden blocks interrupted the route. I measured the obstacle geometry and used those dimensions to design a custom front skid wheel in SolidWorks. Its geometry addressed the debris crossing as part of the mechanical design.

{% include project-media.html src="/assets/images/projects/robot-summer.jpg" alt="The assembled pet rescue robot" caption="Our six-week build combined a custom chassis, pet detection, and a front skid wheel designed around the measured debris." %}

<figure class="project-media">
  <video controls playsinline preload="metadata" poster="{{ '/assets/images/projects/robot-summer.jpg' | relative_url }}" aria-label="Pet rescue robot demonstration" aria-describedby="rescue-video-caption">
    <source src="{{ '/assets/images/projects/giphy.mp4' | relative_url }}" type="video/mp4">
    <a href="{{ '/assets/images/projects/giphy.mp4' | relative_url }}">Download the robot demonstration video</a>.
  </video>
  <figcaption id="rescue-video-caption">A demonstration clip of our robot. The skid-wheel design addressed the wooden debris that interrupted the line-following route.</figcaption>
</figure>

{% comment %}
Ryan: how many debris crossings succeeded in testing, out of how many attempts?
What happened in the official competition, and how many pets did we collect?
Confirm whether the existing clip shows a representative debris crossing.
{% endcomment %}
