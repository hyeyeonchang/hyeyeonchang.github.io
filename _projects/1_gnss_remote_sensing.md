---
layout: page
title: GNSS Remote Sensing from Commercial Small Satellites
description: Radio occultation and grazing-angle reflectometry from commercial LEO constellations
importance: 1
related_publications: true
---

<!-- Figure: add a representative image here, e.g.
{% raw %}{% include figure.liquid path="assets/img/projects/gnss_remote_sensing.png" class="img-fluid rounded z-depth-1" %}{% endraw %}
-->

Commercial small-satellite constellations now collect GNSS signals at a scale that no single science mission can match.
I develop methods to assess, calibrate, and exploit these observations for atmospheric and ionospheric remote sensing.

### Commercial radio occultation

I evaluated radio occultation (RO) data from CubeSat and small-satellite missions, including CICERO, GeoOptics, Spire Global, and PlanetiQ, against COSMIC observations {% nocite chang2020cicero chang2022geooptics %}([Chang et al., 2020](#chang2020cicero); [Chang et al., 2022](https://doi.org/10.1186/s40623-022-01667-6)).
For ionospheric applications, I assessed scintillation data from Spire Global and PlanetiQ and developed approaches to separate ionospheric scintillation from radio frequency interference and other anomalies {% nocite chang2025scintillation chang2025iongnss li2025rfi dittmann2025ml %}([Chang et al., 2025](https://doi.org/10.1029/2024JA033543); [Chang et al., 2025](#chang2025iongnss); [Li et al., 2025](#li2025rfi); [Dittmann et al., 2025](#dittmann2025ml)).
I also developed a multi-antenna data filling method to retrieve electron density profiles from KOMPSAT-5 RO data {% nocite chang2024multiantenna %}([Chang et al., 2024](https://doi.org/10.1109/TGRS.2024.3449337)).

### Grazing-angle GNSS reflectometry

As PI of a NASA Commercial Satellite Data Acquisition (CSDA) project, I evaluated grazing-angle GNSS reflectometry (GNSS-R) data from PlanetiQ satellites, detecting coherent reflections and testing ray-tracing-based altimetry {% nocite chang2026planetiq %}([Chang & Morton, 2026](#chang2026planetiq)).
I am now using reflected signals from commercial satellites to observe ionospheric irregularities over the polar regions, where ground-based coverage is sparse.

### Looking ahead

Combining RO and GNSS-R observations from the same platforms to locate ionospheric irregularities along the signal paths.
