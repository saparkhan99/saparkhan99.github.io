---
title: 'MIRAI: a social conversational robot'
summary: Built at NOVATORS. A social robot whose head is moved by a 3-DOF motion platform, with an animated face, speech recognition and text-to-speech on an NVIDIA Jetson Xavier.
date: 2023-10-01
tags:
  - Social Robots
  - Human–Robot Interaction
  - Robot Hardware
image:
  preview_only: true
---

{{< media-grid class="media-grid--square-clip" >}}
{{< tile src="teaser.mp4" loop="true" caption="Left: the final prototype. The 3-DOF platform moves the head while the screen face animates. Right: the bare platform in a motion test, before the shell went on." >}}
{{< /media-grid >}}

At **NOVATORS** (2023–2024) I led the team of engineers that developed a prototype of **MIRAI**, a social conversational robot.

MIRAI's social behaviour comes from four parts working together:
- direct and inverse kinematics of a **3-DOF motion platform** that moves the head
- image processing
- text-to-speech
- automatic speech recognition

All of it runs on an **NVIDIA Jetson Xavier**. The videos on this page are unedited recordings of the robot.

## An earlier prototype

{{< media-grid class="media-grid--square-clip" >}}
{{< tile src="projected-face-prototype.mp4" loop="true" caption="An earlier prototype with a projected face, during a test session." >}}
{{< /media-grid >}}

## Building it

{{< media-grid class="media-grid--4" >}}
{{< tile src="build-01-pcb.jpg" ratio="card" caption="Custom PCB made for MIRAI." >}}
{{< tile src="build-02-platform.jpg" ratio="card" caption="The 3-DOF motion platform: servo-driven linkages under the head." >}}
{{< tile src="build-03-camera-mount.jpg" ratio="card" caption="Fitting the camera to the head mechanism." >}}
{{< tile src="build-04-head-internals.jpg" ratio="card" caption="Head frame and camera mounted on the platform." >}}
{{< tile src="build-05-base-internals.jpg" ratio="card" caption="Inside the base." >}}
{{< tile src="build-06-two-prototypes.jpg" ratio="card" caption="Two projected-face prototypes." >}}
{{< tile src="build-07-projected-face.jpg" ratio="card" caption="A projected-face prototype running." >}}
{{< tile src="build-08-face-test.jpg" ratio="card" caption="Testing the face projection." >}}
{{< /media-grid >}}

## Recognition and demos

{{< media-grid class="media-grid--3" >}}
{{< tile src="event-01-visa.jpg" pos="top" caption="**Special Prize ($5,000 grant)** with MIRAI, Visa Kazakhstan's Business Springboard competition. [Reference](https://sites.google.com/view/hrilab/news?authuser=0)" >}}
{{< tile src="event-02-booth.jpg" pos="bottom" caption="The robot at the APRIL robot-assisted autism therapy booth, Nazarbayev University." >}}
{{< tile src="event-03-digital-bridge.jpg" caption="APRIL on stage at the Astana Hub Battle 2023 semi-final, Digital Bridge 2023." >}}
{{< /media-grid >}}

{{< media-grid class="media-grid--single" >}}
{{< tile src="digital-bridge-pitch.mp4" caption="APRIL's one-minute pitch video, Digital Bridge 2023." >}}
{{< /media-grid >}}
