---
title: "CFD Research"
excerpt: "I studied two-dimensional cylinder wakes using custom mesh configurations."
order: 8
summary: >-
  At the University of Calgary after my first year, I studied computational fluid dynamics through the two-dimensional cylinder-wake problem. I explored custom mesh configurations for Kármán vortex shedding as part of a project comparing computational methods.
tags: ["CFD","Numerical Methods","OpenFOAM","Gmsh","Simulation","Research"]
header:
  teaser: /assets/images/projects/cfd.jpg
---

## Studying the wake with different meshes

I started with partial differential equations and numerical methods, then worked through the cylinder-wake problem using different custom meshes. This gave me a concrete flow case for studying how a computational mesh represents a wake.

{% include project-media.html src="/assets/images/projects/cfd.jpg" alt="A simulation visualization of alternating vortices behind a cylinder" caption="The cylinder-wake visualization shows alternating vortices. The displayed field is the z-component of vorticity." %}

By the end of the term, I was also learning about spectral element methods through the Nek5000 fluid solver.

{% comment %}
Ryan: what quantity did you compare across meshes: shedding frequency, drag or
lift, a field-error measure, runtime, or something else? Provide the mesh sizes,
comparison method, and one supported result. Also confirm the exact solver used
for the GPU-computing work before describing its GPU implementation.
{% endcomment %}
