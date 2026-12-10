---
title: "Experience"
permalink: /experience/
author_profile: true
search: false
---

{% include experience-entry.html id="abcellera" company="AbCellera" role="Mechatronics Engineering Intern" %}

{% comment %}
Ryan: supply the AbCellera description you are allowed to publish. Keep duties,
results, specifications, and technical details out until you approve that wording.
Confirm the dates for both roles before adding them.
{% endcomment %}

{% capture scopesys_description %}
During my co-op at ScopeSys, I developed a pressure-control prototype for a microfluidic cell. I worked on sensor and actuator integration, modeled pressure as a function of syringe position, and logged the response with Python. I also designed and 3D-printed microscope alignment and manufacturing fixtures in SolidWorks.
{% endcapture %}
{% include experience-entry.html id="scopesys" company="ScopeSys" role="Co-op" description=scopesys_description project_url="/projects/clic-confinement-prototype/" project_label="Explore the pressure-control prototype" %}
