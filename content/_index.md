---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2026-12-13
type: landing

sections:
  - block: resume-biography-3
    content:
      username: me
      text: ''
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: md
      avatar:
        size: medium
        shape: circle
  - block: collection
    id: papers
    content:
      title: Publications
      count: 0
      text: ''
      filters:
        folders:
          - publications
        exclude_featured: false
    design:
      view: pubmedia
  - block: collection
    id: projects
    content:
      title: Projects
      count: 0
      text: Robots, drones and driving systems I have built, with photos and videos of the real hardware.
      filters:
        folders:
          - projects
    design:
      view: projmedia
---
