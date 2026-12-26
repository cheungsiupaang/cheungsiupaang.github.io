---
layout: project
project_stylesheet: /assets/css/planning.css
project_media: /files/safeplanning
figure_format: png
title: "An End-Effector-Oriented Coupled Motion Planning Method for Aerial Manipulators in Constrained Environments"
permalink: /tmech/
author_profile: false
description: SafePlanning coordinates a hexrotor and a robotic arm to clear obstacles and approach a target with the gripper aligned for grasping.
venue: IEEE/ASME Transactions on Mechatronics · Vol. 30, No. 6 · 2025
affiliations:
  - Nankai University
  - Shenzhen Research Institute of Nankai University
project_authors:
  - id: zhaopeng_zhang
    affiliations: [1, 2]
  - id: hai_yu
    affiliations: [1, 2]
  - id: yi_chai
    affiliations: [1, 2]
  - id: zhichao_yang
    affiliations: [1, 2]
  - id: xiao_liang
    affiliations: [1, 2]
  - id: yongchun_fang
    affiliations: [1, 2]
  - id: jianda_han
    affiliations: [1, 2]
resources:
  - label: IEEE Xplore
    url: https://ieeexplore.ieee.org/document/10943237
  - label: Code
    url: https://github.com/cheungsiupaang/Safe-Planner
  - label: Video
    url: https://www.youtube.com/watch?v=0KmbkZefSSk
---

<figure class="flight-demo">
  {% include planning-video.html file="safeplan-1" label="Scenario 1. Planned trajectories followed by the flight over a single obstacle" %}
  <figcaption>
    <span class="eyebrow">Scenario 1 · Indoor flight</span>
    <h2>Clearing a single obstacle</h2>
    <p>Modeling how the arm moves lets the hexrotor take a shorter path. Planned arrival time falls by 2.71 s.</p>
    {% include planning-times.html baseline_label="Fixed sphere" baseline=17.38 planned_label="Dynamic polyhedron" planned=14.67 %}
    <a href="#scenario-1">Compare the flight paths ↓</a>
  </figcaption>
</figure>

<nav class="paper-nav" aria-label="On this page">
  <a href="#abstract">Overview</a>
  <a href="#framework">Method</a>
  <a href="#experiments">Experiments</a>
  <a href="#grasping">Grasping</a>
  <a href="#ablation">Ablation</a>
  <a href="#citation">Citation</a>
</nav>

<section class="project-section" id="abstract" markdown="1">

## Overview

A gripper can reach the right point and still strike the object. In our first grasping trial, the gripper approached the target at an angle to its own axis. Changing the permitted orientation let it close around the object at the same location.

SafePlanning plans the motion of the hexrotor and its arm together. A convex polyhedron follows the arm as it moves, so the planner can use space that a fixed sphere would exclude. At the goal, the planner controls both where the gripper stops and which way it points.

<details class="paper-abstract" markdown="1">
  <summary>Read the paper abstract</summary>

The aerial manipulator, composed of a multirotor and a robotic arm, could provide extra active operation capability and has the potential for applications in both military and civilian fields. Due to the complex working scenarios, planning a safe and reliable motion trajectory for aerial manipulators is of great importance. To achieve target grasping with aerial manipulators in complex environments, a coupled motion planning method for the aerial manipulator is proposed in this article, which conducts the motion planning for the multirotor and the robotic arm simultaneously. Specifically, the aerial manipulator is considered as enclosed by a convex polyhedron other than a big sphere so as to reduce the conservatism of the trajectory. Furthermore, the trajectory of the aerial manipulator could be represented by a set of polynomial functions of the flat outputs, including the position and the yaw angle of the multirotor and the joint angles of the robotic arm. Utilizing polynomial-based trajectory representation for both the multirotor's and the robotic arm's states simplifies the optimization problem and ensures dynamic feasibility. The simulation and experimental results show the effectiveness of the proposed method. Unlike the other works that only consider the position of the end-effector, the proposed method also takes into account the orientation of the end-effector as well, resulting in improved performance in grasping tasks.

</details>

</section>

<section class="project-section" id="framework" markdown="1">

## Planning Framework

<div class="study-row">
  <div>
    <h3>Coordinating flight and reach</h3>
    <p>In the upper diagram, the hexrotor flies into position before the arm swings toward the target. The gripper follows the aircraft first, then traces an arc as the arm extends.</p>
    <p>In the lower diagram, the planner chooses the flight path and joint motion together. Both motions shape the gripper’s approach, so it can reach the target with the desired orientation as the aircraft arrives.</p>
    <a href="#grasping">Watch the two grasping trials ↓</a>
  </div>
  {% include planning-figure.html file="coupled-motion" number=1 width=1172 height=1296 alt="The upper diagram separates flight and arm motion. The lower diagram shows both moving together." caption="The arm can move toward the target while the aircraft is still in flight." %}
</div>

<div class="study-row">
  <div>
    <h3>How much space does the robot need?</h3>
    <p>A sphere large enough to enclose the extended arm also reserves that space when the arm folds. We use a convex polyhedron whose vertices move with the aircraft and the arm joints.</p>
    <p>3D jump point search supplies waypoints through the obstacles. Overlapping convex regions around the path form a safe flight corridor. For each trajectory segment, the planner constrains the vertices of the robot’s enclosure to lie inside the corresponding region.</p>
  </div>
  {% include planning-figure.html file="envelope" number=2 width=1100 height=655 alt="A translucent polyhedron surrounds the hexrotor and arm. An arrow extends from the gripper." caption="Red points mark the vertices used for collision checks. The arrow shows the gripper axis." %}
</div>

<div class="study-row">
  <div>
    <h3>One trajectory for flight and manipulation</h3>
    <p>We represent the aircraft’s position with fifth-degree polynomials and its yaw and two arm joint angles with cubics. The optimizer chooses all coefficients and segment durations together, enforcing continuity at waypoints and limits on speed, acceleration and angular rates.</p>
    <p>The objective balances travel time against the integrated squares of translational snap, yaw acceleration and joint accelerations. The gripper must reach its target position. For a grasp, we can fix its final direction or specify a range of acceptable directions.</p>
  </div>
  {% include planning-figure.html file="framework" number=3 width=1000 height=564 alt="Initial and goal states, continuity, collision constraints and dynamic limits feed a polynomial trajectory optimizer." caption="The aircraft and arm share the same segment timing." %}
</div>

</section>

<section class="project-section" id="experiments" markdown="1">

## Real-World Experiments

<div class="study-row">
  <div>
    <h3>Flight platform and tracking</h3>
    <p>A 2.58 kg F550 hexrotor carries a 0.35 kg arm with two pitch joints. A 14-camera Qualisys system measures the aircraft’s motion. We solve the trajectory problem in Python with CasADi and send the reference through ROS.</p>
    <p>In both scenarios, the planner limits speed to 1.5 m/s and acceleration to 1.0 m/s² along each axis. The yaw rate limit is 0.1 rad/s and each arm joint has a rate limit of 0.2 rad/s.</p>
  </div>
  {% include planning-figure.html file="platform" number=4 width=1100 height=734 alt="Flight arena, motion capture cameras, aircraft, servo motors, flight controller and ground station." caption="The Pixhawk 6X controls the aircraft while the ground station sends the planned trajectory." %}
</div>

<div class="study-row" id="scenario-1">
  <div>
    <h3>Scenario 1 · Single obstacle</h3>
    <p>The robot starts and ends at rest. The gripper must reach (−1.6, −2.0, 1.1) m with no prescribed orientation. The dynamic polyhedron shortens the aircraft’s path by 0.23 m and reduces planned arrival time by <strong>15.6%</strong>. Solving the problem takes an extra 0.30 s.</p>
    <table aria-label="Scenario 1 results from Table II">
      <thead><tr><th>Enclosure</th><th>Arrival</th><th>Path</th><th>Compute</th></tr></thead>
      <tbody>
        <tr><td>Sphere</td><td>17.38 s</td><td>3.83 m</td><td>0.86 s</td></tr>
        <tr><td>Polyhedron</td><td><strong>14.67 s</strong></td><td><strong>3.60 m</strong></td><td>1.16 s</td></tr>
      </tbody>
    </table>
  </div>
  {% include planning-figure.html file="single-obstacle" number=5 width=1216 height=632 alt="Comparison of flight paths over one obstacle with a sphere on the left and a dynamic polyhedron on the right." caption="Blue traces the aircraft’s path. Green traces the gripper’s path over the obstacle." %}
</div>

<div class="study-row">
  <div>
    <h3>Scenario 2-A · Multiple obstacles</h3>
    <p>We move the starting point to (1.2, 2.4, 0.6) m and keep the same target. Both planners now use a fixed gripper direction. The polyhedron saves 0.60 s of planned travel time, but the gripper still strikes the object during the final approach.</p>
    <table aria-label="Scenario 2-A results from Table III">
      <thead><tr><th>Enclosure</th><th>Arrival</th><th>Path</th><th>Compute</th></tr></thead>
      <tbody>
        <tr><td>Sphere</td><td>19.15 s</td><td>5.78 m</td><td>2.62 s</td></tr>
        <tr><td>Polyhedron</td><td><strong>18.55 s</strong></td><td><strong>5.65 m</strong></td><td>2.99 s</td></tr>
      </tbody>
    </table>
  </div>
  {% include planning-figure.html file="multiple-obstacles" number=7 width=1228 height=748 alt="Planned paths weave between four obstacles using a sphere and a polyhedron." caption="Both paths reach the goal. The final approach determines whether the gripper can close around the object." %}
</div>

</section>

<section class="project-section" id="grasping" markdown="1">

## Why the Grasping Direction Matters

The two flights below use the same target and the same dynamic polyhedron. We change the constraint on the gripper’s final direction. Watch the front view in the lower right as the gripper reaches the object.

<div class="figure-pair flight-pair">
  <figure class="paper-figure">
    {% include planning-video.html file="safeplan-2-1" label="Scenario 2-A. The gripper strikes the object during the approach" %}
    <figcaption><strong>2-A · Fixed direction</strong>With the gripper pointing along (0, −1, 0), its direction of travel near the target is misaligned with its axis. A finger hits the object before the grasp.</figcaption>
  </figure>
  <figure class="paper-figure">
    {% include planning-video.html file="safeplan-2-2" label="Scenario 2-B. The gripper approaches at an angle and grasps the target" %}
    <figcaption><strong>2-B · Bounded direction</strong>Allowing a range of horizontal orientations lets the planner align the gripper with its approach. The fingers pass on either side of the object and close around it.</figcaption>
  </figure>
</div>

{% include planning-figure.html file="grasp-sequence" number=10 width=1626 height=651 alt="Two rows of six front-view frames. Red circles identify the collision in the top row. The bottom row shows a successful grasp." caption="The red circles mark contact in 2-A. The lower sequence shows the successful grasp in 2-B." %}

<div class="study-row">
  <div>
    <h3>How the final approach changes</h3>
    <p>In 2-B, the gripper axis stays horizontal at the goal. Its x component lies between −0.6 and −0.4, and its y component between −0.9 and −0.8. This gives the planner room to change the last part of the gripper path while keeping the grasp point fixed.</p>
    <p>All three planned trajectories meet the specified limits. During both grasping flights, the measured yaw rate briefly exceeds 0.1 rad/s.</p>
  </div>
  {% include planning-figure.html file="approach-directions" number=11 width=1056 height=700 alt="Top views of gripper paths in 2-A and 2-B, with a red ellipse marking the collision area in 2-A." caption="The green curves show the gripper paths. The arrows indicate the desired directions at the target." %}
</div>

<details class="paper-abstract">
  <summary>Compare planned and measured trajectories</summary>
  <p>Blue curves show measurements and dashed red curves show the plan. The bottom-right panels plot yaw and joint rates against the limits in gray. Open any plot for the full-resolution view.</p>
  <div class="tracking-plots">
    {% include planning-figure.html file="tracking-single" number=6 width=1550 height=1920 alt="Position, velocity, acceleration, gripper position, angles and angular rates for the single obstacle flight." caption="Scenario 1 · Single obstacle." %}
    {% include planning-figure.html file="tracking-fixed" number=8 width=1550 height=1940 alt="Measured and planned flight and arm states with fixed gripper direction." caption="Scenario 2-A · Fixed direction." %}
    {% include planning-figure.html file="tracking-bounded" number=9 width=1555 height=1920 alt="Measured and planned flight and arm states with bounded gripper direction." caption="Scenario 2-B · Bounded direction." %}
  </div>
</details>

</section>

<section class="project-section" id="ablation" markdown="1">

## Ablation Study

### Scenario 2-C · How does the time penalty affect motion?

We repeat the planning problem from 2-A and vary the weight on travel time. As the weight decreases from 0.1 to 0.0001, the integrated squared snap falls by over two orders of magnitude and arrival time more than doubles. With no time penalty, the solver fails to find a solution in this test.

| Time weight λ₄ | Integrated squared snap | Arrival time |
|:--|--:|--:|
| 0.1 | 2.09 × 10⁻³ | 21.77 s |
| 0.01 | 4.12 × 10⁻⁴ | 25.55 s |
| 0.001 | 5.79 × 10⁻⁵ | 33.60 s |
| 0.0001 | 7.17 × 10⁻⁶ | 45.58 s |

<p class="table-note">Table V in the paper. The weights on translational snap, yaw acceleration and arm joint acceleration are each fixed at 10.</p>

### What happens without the arm acceleration penalty?

With the time weight set to 1, removing the penalty on arm acceleration increases the integrated squared joint acceleration by a factor of **67**. Arrival time changes only slightly, from 18.55 s to 18.76 s. The arm penalty therefore has a large effect on how smoothly the joints move even when the total time is nearly unchanged.

</section>

<section class="project-section" id="citation" markdown="1">

<h2>Citation</h2>

Zhaopeng Zhang, Hai Yu, Yi Chai, Zhichao Yang, Xiao Liang, Yongchun Fang, and Jianda Han. “[An End-Effector-Oriented Coupled Motion Planning Method for Aerial Manipulators in Constrained Environments](https://ieeexplore.ieee.org/document/10943237).” *IEEE/ASME Transactions on Mechatronics*, vol. 30, no. 6, pp. 6027–6037, December 2025.

[DOI 10.1109/TMECH.2025.3550562](https://doi.org/10.1109/TMECH.2025.3550562) · [Code on GitHub](https://github.com/cheungsiupaang/Safe-Planner) · [Full video](https://www.youtube.com/watch?v=0KmbkZefSSk)

</section>
