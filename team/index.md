---
title: Team
nav:
  order: 2
  tooltip: About our team
---

# {% include icon.html icon="fa-solid fa-users" %}Team

We are part of the Plant Hormone Biology chair group at the Swammerdam Institute for Life Sciences. Our team members come from different backgrounds, and what unites us is the passion for research and the daily quest to learn and discover! 


{% include section.html %}

{% include list.html data="members" component="portrait" filter="role == 'principal-investigator'" %}
{% include list.html data="members" component="portrait" filter="role == 'postdoc'" %}
{% include list.html data="members" component="portrait" filter="role == 'phd'" %}

{% include section.html background="images/background.jpg" dark=true %}

Previous members:

Annick Tibboel (BSc student), 
Julian van Borkulo (BSc student), 
Michel Schulz (technician), 
Ids Hartman (MSc student), 
Lola Bedmar Correa (MSc student)

{% include section.html %}

{% capture content %}

{% include figure.html image="images/photo.jpg" %}
{% include figure.html image="images/photo.jpg" %}
{% include figure.html image="images/photo.jpg" %}

{% endcapture %}

{% include grid.html style="square" content=content %}
