---
title: "Detective Robot Simulation"
excerpt: "I built clue-recognition and debugging tools for our autonomous robot simulation."
order: 3
summary: >-
  My teammate and I built an autonomous robot simulation for UBC’s ENPH 353 competition. I owned the clue-recognition perception work and debugging tools. In pre-competition testing, our integrated robot repeatedly collected all eight signs in about 2 minutes 20 seconds at 0.8 m/s; the official run collected three clues before a collision.
tags: ["Python","Gazebo","Machine Learning","Simulation","ROS","Controls","OpenCV"]
header:
  teaser: /assets/images/projects/image_processing.png
card_contain: true
---

## Reading clues from a moving robot

The robot had to navigate an urban environment, obey traffic rules, avoid moving obstacles, and read eight alphanumeric clue boards. Small, low-resolution text made recognition difficult.

I developed a YOLOv5 clue-board detector to isolate the relevant region of the camera image. I also built OpenCV tools for cropping, HSV colour filtering, contour-based character segmentation, and morphological processing. Erosion separated characters that had merged during thresholding; dilation then restored the isolated characters before classification.

{% include project-media.html src="/assets/images/projects/image_processing.png" alt="A clue board labeled MOTIVE and MONEY, with the predicted text shown below" caption="A recognition example pairs the clue image with the predicted text, making it easier to inspect the result alongside the input." %}

## Training and debugging the perception pipeline

Clean synthetic characters looked different from Gazebo’s noisy, pixelated camera images. I built a data-generation pipeline with Gaussian noise, blur, affine transformations, skew, and other distortions so I could regenerate training sets as weaknesses appeared.

I initially developed a custom CNN character classifier and later explored YOLOv5-based character recognition, which was more robust at longer viewing distances. These iterations included both model training and changes to preprocessing.

{% comment %}
Ryan: confirm which recognition stages ran in the final competition system.
Did YOLOv5 replace the character CNN, and did HSV filtering, segmentation, and
erosion/dilation remain in the final recognition path?
{% endcomment %}

To separate model failures from preprocessing failures, I built a Jupyter test environment and a real-time graphical debugging node. Viewing intermediate images helped me trace the “fat letter” problem to merged characters instead of repeatedly retraining the network.

## Integration and recovery

I implemented a recovery node that compared camera frames over a short time window. When nearly identical frames persisted, it inferred that the robot was stuck and respawned it at the start.

Our perception subsystem worked alongside the team’s learned driving controller, crosswalk and pedestrian detectors, and finite-state machine. A dedicated high-resolution camera stream supported clue recognition while a lower-resolution stream served navigation.

{% include project-media.html src="/assets/images/projects/353_state_machine.png" alt="Finite-state machine for the autonomous detective robot" caption="The state machine coordinated navigation and obstacle handling alongside the perception subsystem." %}

## What the official run exposed

In the official run, added computational load reduced Gazebo’s real-time factor and changed the learned driving controller’s behaviour. The robot collided after collecting three clues. The difference from our eight-sign practice runs showed why integrated testing needed to account for simulation timing as well as recognition accuracy.
