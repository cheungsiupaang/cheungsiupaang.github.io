---
layout: project
title: "Real-Time Whole-Body Motion Planning for Aerial Manipulators With Certified Workspace Feasibility"
permalink: /ringo/
author_profile: false
description: Real-time whole-body motion planning for aerial manipulators without a prior map, with certified continuous-time workspace feasibility.
venue: IEEE Robotics and Automation Letters, accepted, 2026
hide_project_footer: true
affiliations:
  - Nankai University
  - Shenzhen Research Institute of Nankai University
  - Nanyang Technological University
project_authors:
  - id: zhaopeng_zhang
    affiliations: [1, 2]
  - id: shizhen_wu
    affiliations: [3]
  - id: chenfeng_guo
    affiliations: [1, 2]
  - id: hai_yu
    affiliations: [1, 2]
  - id: xiao_liang
    affiliations: [1, 2]
  - id: jianda_han
    affiliations: [1, 2]
---

<section class="project-section project-abstract" markdown="1">
<h2 id="abstract">Abstract</h2>

Motion planning for aerial manipulators in constrained environments typically relies on a prior map, leading to poor adaptability. To address this, we present a real-time whole-body motion planning method that operates without a prior map. An enclosure-certified two-ball collision model with theoretically guaranteed feasibility is first introduced. An initial trajectory for the multi-rotor serves as a guiding trajectory, and the initial trajectory for the robotic arm is generated using a quadratic Bézier curve. Both trajectories are parameterized as B-spline curves. A unified gradient-based optimization refines both trajectories using smoothness, kinematic-feasibility, workspace-feasibility, and obstacle-avoidance costs. The convex-hull property of B-spline curves provides a sufficient control-point criterion for certified continuous-time workspace feasibility. Post-optimization checks verify kinematic and workspace feasibility, while sampled online checks monitor obstacle avoidance. Simulations and real-world experiments demonstrate the effectiveness of the proposed method. To the best of our knowledge, this work provides the first experimental demonstration of this capability in constrained indoor and outdoor environments.

</section>
