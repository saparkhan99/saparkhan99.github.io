---
title: 'SmartView: drone monitoring for heap-leaching pads'
summary: A startup I co-founded. Drones and computer vision find broken irrigation sprinklers on gold-mining heap-leaching pads, cutting inspection time by 50%.
date: 2024-02-01
tags:
  - Drones
  - Computer Vision
  - Startup
image:
  preview_only: true
---

{{< media-grid class="media-grid--single" >}}
{{< tile src="wobbler-detection.mp4" loop="true" caption="Wobbler sprinklers detected live in drone footage of a heap-leaching pad." >}}
{{< /media-grid >}}

I co-founded **SmartView Innovations** in 2023. We built an automated system that monitors irrigation sprinklers ("wobblers") on gold-mining heap-leaching pads. It cut **inspection time by 50%** and workers' **exposure to chemicals by 85%**.

How it works:
- Drones film the pad.
- A fine-tuned **VideoMAE** encoder with a classification head labels each sprinkler as working or not working. It reached **94.5% accuracy** from a limited set of video samples.
- A triangulation pipeline converts GPS to pixels and back, which **localises every sprinkler** on the pad.

## In the field

{{< media-grid class="media-grid--vertical-pair" >}}
{{< tile src="drone-flight.mp4" loop="true" caption="Launching the inspection drone at the mine site." >}}
{{< tile src="drone-landing.mp4" loop="true" caption="Bringing the drone back after a survey flight." >}}
{{< /media-grid >}}

{{< media-grid class="media-grid--2" >}}
{{< tile src="field-01-sprinkler.jpg" ratio="wide-photo" caption="A wobbler sprinkler on the irrigation line." >}}
{{< tile src="field-02-sprinkler-line.jpg" ratio="wide-photo" caption="Sprinkler and feed pipe on a heap-leaching pad." >}}
{{< /media-grid >}}

## From footage to a map

{{< media-grid class="media-grid--single" >}}
{{< tile src="pipeline-overview.mp4" loop="true" caption="Pipeline overview at 4× speed: detection, working/not-working classification, pad maps and the web dashboard." >}}
{{< /media-grid >}}

{{< media-grid class="media-grid--4" >}}
{{< tile src="field-03-orthomosaic.jpg" ratio="map" caption="Drone orthomosaic of a heap-leaching pad." >}}
{{< tile src="field-04-thermal.jpg" ratio="map" caption="Thermal map of a pad." >}}
{{< tile src="field-05-coverage-a.jpg" ratio="map" caption="Coverage map computed from an orthomosaic." >}}
{{< tile src="field-06-coverage-b.jpg" ratio="map" caption="Coverage map of a second pad." >}}
{{< /media-grid >}}

## Awards

{{< media-grid class="media-grid--4" >}}
{{< tile src="award-01-2023-stage.jpg" ratio="card" pos="top" caption="**2nd place ($7,000 grant)**, Industry 4.0 Startup Battle, June 2023. [Reference](https://techgarden.kz/news/show/144)" >}}
{{< tile src="award-02-2023-board.jpg" ratio="card" pos="top" caption="Industry 4.0 Startup Battle, June 2023." >}}
{{< tile src="award-03-2024-stage.jpg" ratio="card" pos="top" caption="**Yandex Cloud Prize ($20,000 grant)**, Industry 4.0 Startup Battle, Digital Almaty 2024. [Reference](https://optimism.kz/2024/02/05/a-record-of-digital-almaty-2024-more-than-30-thousand-people-visited-the-forum/)" >}}
{{< tile src="award-04-2024-booth.jpg" ratio="card" pos="top" caption="Demonstrating SmartView at Digital Almaty 2024." >}}
{{< /media-grid >}}
