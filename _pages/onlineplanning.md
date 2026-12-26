---
layout: project
project_stylesheet: /assets/css/planning.css
project_media: /files/onlineplanning
figure_format: pdf
title: "Real-Time Whole-Body Motion Planning for Aerial Manipulators With Certified Workspace Feasibility"
permalink: /onlineplanning/
author_profile: false
description: Real-time whole-body motion planning for aerial manipulators without a prior map, with certified continuous-time workspace feasibility.
venue: IEEE Robotics and Automation Letters · Early Access 2026
resources:
  - label: PDF
    url: /files/onlineplanning/paper.pdf
  - label: IEEE Xplore
    url: https://ieeexplore.ieee.org/document/11865174
  - label: Video
    url: "#ring-pass"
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

<figure class="flight-demo">
  <a href="{{ '/files/onlineplanning/figures/cover.pdf' | relative_url }}" aria-label="Open Figure 1 as PDF">
    <img src="{{ '/files/onlineplanning/figures/cover.png' | relative_url }}" width="1000" height="551" fetchpriority="high" alt="The aerial manipulator above a hedge and the planned paths of the hexrotor and gripper on the onboard map.">
  </a>
  <figcaption>
    <span class="eyebrow">Fig. 1 · Outdoor flight</span>
    <h2>Clearing a hedge</h2>
    <p>The hexrotor climbs as the arm retracts, lifting the gripper over the branches. The map below the flight image shows the two paths planned onboard.</p>
    {% include planning-times.html baseline_label="Full onboard pipeline" baseline=2.25 planned_label="Trajectory optimization" planned=1.62 unit="ms" %}
    <a href="#outdoor-flight">Watch the outdoor flight ↓</a>
  </figcaption>
</figure>

<nav class="paper-nav" aria-label="On this page">
  <a href="#abstract">Overview</a>
  <a href="#framework">Method</a>
  <a href="#experiments">Experiments</a>
  <a href="#simulation">Simulation</a>
  <a href="#citation">Citation</a>
</nav>

<section class="project-section" id="abstract" markdown="1">

## Overview

A flight path that clears a hedge can still leave the gripper tangled in the branches. We plan the motion of the multirotor and the arm together, using only onboard sensing to map the surroundings as the robot flies.

Two enclosing balls model the robot and its payload for collision checks. A test on B-spline control points certifies that the planned end-effector motion stays within the modeled workspace between samples. In indoor and outdoor flights, the full planning pipeline took less than 3 ms on average in each task.

<details class="paper-abstract">
  <summary>Read the paper abstract</summary>
  <p>Motion planning for aerial manipulators in constrained environments typically relies on a prior map, leading to poor adaptability. To address this, we present a real-time whole-body motion planning method that operates without a prior map. An enclosure-certified two-ball collision model with theoretically guaranteed feasibility is first introduced. An initial trajectory for the multi-rotor serves as a guiding trajectory, and the initial trajectory for the robotic arm is generated using a quadratic Bézier curve. Both trajectories are parameterized as B-spline curves. A unified gradient-based optimization refines both trajectories using smoothness, kinematic-feasibility, workspace-feasibility, and obstacle-avoidance costs. The convex-hull property of B-spline curves provides a sufficient control-point criterion for certified continuous-time workspace feasibility. Post-optimization checks verify kinematic and workspace feasibility, while sampled online checks monitor obstacle avoidance. Simulations and real-world experiments demonstrate the effectiveness of the proposed method. To the best of our knowledge, this work provides the first experimental demonstration of this capability in constrained indoor and outdoor environments.</p>
</details>

</section>

<section class="project-section" id="framework" markdown="1">

## Planning Framework

Kinodynamic A\* finds an initial flight path. A quadratic Bézier curve describes the arm’s motion relative to the aircraft. We convert both paths to cubic B-splines with shared knots, then jointly optimize the multirotor and virtual end-effector trajectories for smoothness, kinematic limits, workspace feasibility and obstacle clearance.

{% include planning-figure.html file="framework" number=3 width=1440 height=634 alt="Initial flight and arm paths feed into a shared B-spline optimization using a distance map." caption="The optimizer adjusts the multirotor path (red) and the end-effector path (green) together." %}

<div class="study-row">
  <div>
    <h3>Two balls enclose the robot</h3>
    <p>One ball encloses the multirotor and the fixed part of the arm. The other covers the remaining links and the payload. Its radius includes a margin for aircraft tilt, bounded at 0.25 rad in our experiments.</p>
  </div>
  {% include planning-figure.html file="collision-model" number=2 width=1000 height=625 alt="Two green balls enclose the aircraft and arm, with a tilt margin around the nominal blue ball." caption="Enclosure-certified two-ball collision model." %}
</div>

### What does the certificate guarantee?

Subtracting corresponding control points gives the arm’s relative trajectory. Each cubic segment lies in the convex hull of its four active control points. If every relative control point passes the workspace test, the **entire curve** stays in the convex Cartesian workspace. The planner rejects candidates that fail the check.

<div class="figure-pair">
  {% include planning-figure.html file="illustration-of-workspace" number=4 width=1000 height=424 alt="A sphere and a plane define the workspace; two plots show the corresponding signed distance approximations." caption="A spherical cap bounds the arm’s reach." %}
  {% include planning-figure.html file="workspace-convexhull" number=5 width=1050 height=384 alt="Two B-spline segments and their control polygons inside the workspace." caption="The green feasible set lies inside the cyan workspace." %}
</div>

Obstacle avoidance uses a separate **20 Hz** monitor. It samples the planned motion at 0.02 s intervals and triggers replanning when clearance is insufficient. These samples cannot certify continuous-time collision avoidance.

</section>

<section class="project-section" id="experiments" markdown="1">

## Real-World Experiments

<div class="study-row">
  <div>
    <h3>Onboard sensing and planning</h3>
    <p>Our F550 hexrotor carries a servo-driven arm and a Livox Mid-360 LiDAR. FAST-LIO2 estimates motion and builds a point-cloud map during flight. An Intel NUC runs perception, mapping, planning and control without a pre-built map.</p>
  </div>
  {% include planning-figure.html file="exp-platform" number=6 width=1000 height=543 alt="The hexrotor alongside the LiDAR, flight controller, Intel NUC and servo connections." caption="Experimental platform and onboard hardware." %}
</div>

<div class="study-row" id="ring-pass">
  <div>
    <h3>Ring passage and payload release</h3>
    <p>Both methods delivered the payload. Coordinating the arm with the flight removed the separate retraction and extension phases. Total task time, including the wait before release, fell by <strong>49.8%</strong>.</p>
    <table aria-label="Ring passage times">
      <thead><tr><th>Motion</th><th>Navigation</th><th>Total task</th></tr></thead>
      <tbody>
        <tr><td><a href="{{ '/files/onlineplanning/videos/ring-pass-sequential.mp4' | relative_url }}" aria-label="Watch the sequential baseline flight">Sequential ↗</a></td><td>4.91 s</td><td>13.06 s</td></tr>
        <tr><td>Whole-body</td><td>3.85 s</td><td>6.56 s</td></tr>
      </tbody>
    </table>
  </div>
  <figure class="paper-figure">
    {% include planning-video.html file="ring-pass" label="Whole-body ring passage with the onboard map and slow-motion payload release" %}
    <figcaption><a href="{{ '/files/onlineplanning/figures/indoor-ringpass.pdf' | relative_url }}">Fig. 11 ↗</a> Peak sampled tilt reached 0.217 rad. Onboard planning averaged 2.77 ms.</figcaption>
  </figure>
</div>

<div class="study-row">
  <div>
    <h3>Indoor hurdle crossing</h3>
    <p>The aircraft climbed as the arm retracted. It cleared the lower hurdle in all 12 trials. Odometry drift caused one failure at 0.60 m.</p>
    <table aria-label="Hurdle trials and mean onboard planning times">
      <thead><tr><th>Height</th><th>Success</th><th>Mean planning time</th></tr></thead>
      <tbody>
        <tr><td>0.30 m</td><td>12/12</td><td>2.24 ms</td></tr>
        <tr><td>0.60 m</td><td>11/12</td><td>2.26 ms</td></tr>
      </tbody>
    </table>
  </div>
  <figure class="paper-figure">
    {% include planning-video.html file="hurdle-crossing" label="Indoor flights over 0.30 m and 0.60 m hurdles, including the failed trial" %}
    <figcaption><a href="{{ '/files/onlineplanning/figures/indoor-hurdlecrossing.pdf' | relative_url }}">Fig. 10 ↗</a> The 0.60 m trials start at 0:14. The final replay shows the failed attempt.</figcaption>
  </figure>
</div>

<div class="study-row" id="outdoor-flight">
  <div>
    <h3>Outdoor vegetation crossing</h3>
    <p>The vehicle threaded between trees and lifted the gripper over a hedge. Optimization took <strong>1.62 ms</strong> on average. Including initialization, feasibility checks and inverse kinematics, the full onboard planning pipeline averaged <strong>2.25 ms</strong>.</p>
  </div>
  <figure class="paper-figure">
    {% include planning-video.html file="outdoor-vegetation" label="Outdoor flight over the hedge with a synchronized view of the map and planned trajectories" %}
    <figcaption><a href="{{ '/files/onlineplanning/figures/outdoor-vegetation-barrier-traversal.pdf' | relative_url }}">Fig. 12 ↗</a> Peak sampled tilt was 0.120 rad, below the 0.25 rad bound.</figcaption>
  </figure>
</div>

</section>

<section class="project-section" id="simulation" markdown="1">

## Simulation Studies

### How does the collision model affect flight?

We tested three collision models in the same replanning framework, with 20 random seeds for each of four combinations of obstacle density and robot configuration. The two-ball model produced the shortest mean path and flight time in each setting.

{% include planning-figure.html file="comparison-study" number=9 width=1440 height=705 alt="Two robot configurations and paths through obstacles for the sphere, ellipsoid and two-ball models." caption="A large fixed sphere can block a passage that the robot can traverse by moving its arm." %}

| Collision model | Success | Mean planning time |
|:--|--:|--:|
| Fixed sphere (Cao et al.) | 73/80 | 2.1–3.1 ms |
| Dynamic ellipsoid (Deng et al.) | 80/80 | 16.0–21.2 ms |
| **Two balls (ours)** | **80/80** | **2.5–3.7 ms** |

<p class="table-note">Success counts combine all four settings. Time ranges span the four mean pipeline times reported in Table III.</p>

### Why share obstacle gradients?

Sharing gradients lets an obstacle near the gripper influence the flight path, and vice versa. Across three ground-obstacle heights, joint optimization succeeded in **15 of 15** trials with gradient sharing, compared with 5 of 15 without it and 0 of 15 for sequential optimization. All three methods succeeded in every overhead-obstacle trial.

<div class="figure-pair">
  {% include planning-figure.html file="ablationstudy-wholebody-illustration" number=7 width=1440 height=556 alt="Obstacle gradients applied sequentially, jointly, and jointly with sharing." caption="How each strategy updates the two trajectories." %}
  {% include planning-figure.html file="ablationstudy-wholebody-result" number=8 width=1440 height=527 alt="Successful trajectories above and below obstacles, and examples of two failure modes." caption="Failures include collision and exceeding the arm’s reach." %}
</div>

</section>

<section class="project-section" id="citation" markdown="1">

<h2>Citation</h2>

Zhaopeng Zhang, Shizhen Wu, Chenfeng Guo, Hai Yu, Xiao Liang, and Jianda Han. “[Real-Time Whole-Body Motion Planning for Aerial Manipulators With Certified Workspace Feasibility](https://ieeexplore.ieee.org/document/11865174).” *IEEE Robotics and Automation Letters*, early access, 2026.

[Accepted manuscript (PDF)]({{ '/files/onlineplanning/paper.pdf' | relative_url }}) · [Code release updates on GitHub](https://github.com/cheungsiupaang/OnlinePlanner)

</section>
