---
layout: page
title: Titan
description: 
img: assets/img/titan.jpeg
importance: 1
category: planets
related_publications: true
---

# Exploring the Interior and Seismic Activity of an _Ocean World_

## Overview

Saturn's largest moon, **Titan**, is one of the most intriguing _ocean worlds_ in the Solar System. Beneath its dense nitrogen-rich atmosphere, methane-based hydrological cycle, and icy surface, Titan is thought to harbour a deep subsurface ocean of liquid water, potentially containing dissolved ammonia (NH₃) or sodium chloride (NaCl).

Understanding Titan's interior structure, thermal evolution, and geophysical activity is essential to investigating its origin and evolution, as well as the processes that shape _ocean worlds_ throughout the Solar System.

My research focuses on investigating Titan's internal structure and seismic activity, with the broader goal of assessing the potential for future seismic observations by NASA's ***Dragonfly*** mission.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid
            loading="eager"
            path="assets/img/titan_global.jpeg"
            title="Titan as seen by the Cassini spacecraft (© NASA/JPL-Caltech)."
            class="img-fluid rounded z-depth-1"
        %}
    </div>
</div>
<div class="caption">
    Titan as seen by the Cassini spacecraft (© NASA/JPL-Caltech)
</div>

## Internal Structure and Ocean Composition

The physical properties and composition of Titan's subsurface ocean remain poorly constrained. In particular, the presence of dissolved ammonia (NH₃) could significantly affect the thermodynamic properties of the ocean, its density, and the structure of the surrounding ice layers.

I investigate the influence of ocean composition on Titan's internal structure through the development of thermodynamic models for liquid H₂O–NH₃ mixtures. These developments have been further refined and incorporated into **[SeaFreeze](https://github.com/Bjournaux/SeaFreeze)**, making the thermodynamic properties of H₂O–NH₃ solutions available to the broader planetary science community for use in modelling icy bodies.


These models allow me to explore how ocean composition affects:
- The density and thermal structure of the subsurface ocean.
- The thickness and configuration of the surrounding ice layers.
- Titan's gravity field and tidal response, including its Love number $k_2$.

This work aims to provide physically consistent interior models that can be used to investigate the relationship between Titan's internal structure, composition, and geophysical behavior.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid
            loading="lazy"
            path="assets/img/titan_interior.jpeg"
            title="Schematic representation of Titan's internal structure (© A. D. Fortes/UCL/STFC)"
            class="img-fluid rounded z-depth-1"
        %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid
            loading="lazy"
            path="assets/img/h2o_nh3_eos.png"
            title="Thermodynamic properties of H₂O–NH₃ liquid mixtures"
            class="img-fluid rounded z-depth-1"
        %}
    </div>
</div>
<div class="caption">
    (Left) Schematic representation of Titan's internal structure (© A. D. Fortes/UCL/STFC). (Right) Thermodynamic properties of H₂O–NH₃ mixtures.
</div>

## Seismicity and Tidal Triggering

Titan's seismic activity remains largely unexplored. However, its orbital eccentricity and interaction with Saturn generate periodic tidal stresses that may contribute to the activation of pre-existing faults within its icy lithosphere.

My research investigates the potential for tidally triggered seismicity on Titan by combining updated tidal stress calculations with models of lithospheric flexure and fault mechanics.

I use these stress fields to investigate the conditions under which faults may become unstable and to construct synthetic seismicity catalogues. These catalogues provide estimates of the possible frequency, magnitude, and spatial distribution of seismic events under different assumptions about Titan's interior and fault properties.

The objective is to better constrain the potential seismic activity of Titan and identify the physical parameters that control its occurrence.

## Seismic Wave Propagation and _Dragonfly_

The detection of seismic events on Titan will depend not only on their magnitude and distance from the lander, but also on how seismic waves propagate through its complex icy interior.

A key component of my work is therefore the investigation of seismic attenuation in water ice under conditions relevant to icy satellites. I develop and evaluate frequency-dependent attenuation models to better characterize seismic energy dissipation over the frequency range relevant to future planetary seismology experiments.

By combining internal structure models, synthetic seismicity catalogues, and seismic attenuation models, I aim to investigate the detectability of Titan's seismic activity by NASA's **_Dragonfly_** mission.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid
            loading="lazy"
            path="assets/img/dragonfly1.jpeg"
            title="Dragonfly"
            class="img-fluid rounded z-depth-1"
        %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid
            loading="lazy"
            path="assets/img/dragonfly2.jpeg"
            title="Dragonfly"
            class="img-fluid rounded z-depth-1"
        %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid
            loading="lazy"
            path="assets/img/dragonfly3.jpeg"
            title="Dragonfly"
            class="img-fluid rounded z-depth-1"
        %}
    </div>
</div>

<div class="caption">
    NASA's Dragonfly rotorcraft lander on Titan (© NASA/JHU APL).
</div>

*Dragonfly* will carry the DraGMet seismic package, including a vertical-component (JAXA's) seismometer and three-component geophones. Assessing their potential to detect Titan's seismic activity requires accounting for both instrument self-noise and the environmental noise generated by Titan's atmosphere and surface.

Ultimately, this research aims to establish a framework for interpreting future seismic observations and understanding the geophysical activity of Titan and other icy worlds.

Further information about *Dragonfly* is available on the [official mission website](https://dragonfly.jhuapl.edu/).

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid
            loading="lazy"
            path="assets/img/attenuation_ice.jpeg"
            title="Frequency-dependent seismic attenuation in ice Ih (Delaroque et al., 2026)"
            class="img-fluid rounded z-depth-1"
        %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid
            loading="lazy"
            path="assets/img/synthetic_seismograms.png"
            title="Synthetic seismic waveforms for Titan (Delaroque et al., 2026)"
            class="img-fluid rounded z-depth-1"
        %}
    </div>
</div>
<div class="caption">
    (Left) Frequency-dependent seismic attenuation in ice Ih (Delaroque et al., 2026). (Right) Synthetic seismic waveforms for Titan (Delaroque et al., 2026).
</div>

## Relevance to Future Planetary Missions

Beyond Titan, these investigations contribute to the broader development of planetary seismology as a tool for exploring the interiors of icy bodies.

The combination of thermodynamic modelling, tidal stress calculations, seismic source modelling, and wave propagation simulations provides a framework that can be adapted to other _ocean worlds_, including Europa and Enceladus, and help prepare for future geophysical investigations beyond Earth.

