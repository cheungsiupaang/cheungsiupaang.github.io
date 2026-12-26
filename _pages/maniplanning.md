---
layout: project
project_stylesheet: /assets/css/planning.css
project_media: /files/maniplanning
figure_format: png
title: "A Collision-Aware Motion Planning Framework With Goal State Generation for Aerial Manipulation in Constrained Environments"
permalink: /maniplanning/
author_profile: false
project_name: ManiPlanning
description: Collision-aware whole-body motion planning for aerial manipulation in constrained environments.
venue: IEEE Transactions on Industrial Electronics · Early Access 2026
affiliations:
  - Nankai University
  - Shenzhen Research Institute of Nankai University
project_authors:
  - id: zhaopeng_zhang
    affiliations: [1, 2]
  - id: hai_yu
    affiliations: [1, 2]
  - id: wei_he
    affiliations: [1, 2]
  - id: yongchun_fang
    affiliations: [1, 2]
  - id: jianda_han
    affiliations: [1, 2]
  - id: xiao_liang
    affiliations: [1, 2]
resources:
  - label: IEEE Xplore
    url: https://doi.org/10.1109/TIE.2026.3748210
  - label: Code
    url: https://github.com/cheungsiupaang/ManiPlanner
  - label: Video
    url: https://www.youtube.com/watch?v=sBdlaGuF9AE
---

<figure class="flight-demo">
  <a href="{{ '/files/maniplanning/figures/picking.png' | relative_url }}" aria-label="Open Figure 12 at full resolution">
    <img src="{{ '/files/maniplanning/figures/picking.png' | relative_url }}" width="1550" height="695" fetchpriority="high" alt="Planned motion and flight photographs for a top-down grasp inside a bin and a side approach into a shelf.">
  </a>
  <figcaption>
    <span class="eyebrow">Fig. 12 · Object picking</span>
    <h2>Two ways to reach the target</h2>
    <p>The gripper enters the bin from above and the shelf from the side. Planning took less than half a second in each demonstration.</p>
    {% include planning-times.html baseline_label="Shelf planning" baseline=421.2 planned_label="Bin planning" planned=345.0 unit="ms" %}
    <a href="#results">Watch both flights ↓</a>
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

<h3 id="contributions">Contributions</h3>

The framework addresses whole-body motion planning for aerial manipulators operating with limited obstacle clearance. Its main contributions are:

- **Collision-aware goal state generation.** The planner exploits kinematic redundancy to select a favorable goal state by minimizing the whole-body collision margin while satisfying the desired end-effector pose. This goal state guides the subsequent path search and trajectory optimization.
- **Link-level whole-body collision modeling.** Multiple sets of spheres represent the multirotor and individual arm links. An adjustment for the underactuated platform provides a theoretically guaranteed collision margin under bounded tilt motion.
- **Dynamically consistent trajectory optimization.** The optimizer uses the flat outputs of the complete aerial-manipulator system, with its center of mass as the position component, and incorporates whole-body collision avoidance and motion feasibility constraints.

<details class="paper-abstract" markdown="1">
  <summary>Read the paper abstract</summary>

In this article, we propose a collision-aware motion planning framework with goal state generation (GSG) for aerial manipulation in constrained environments. The framework generates nominal trajectories that satisfy the collision checks and are dynamically consistent. Owing to the kinematic redundancy of aerial manipulators, a given end-effector (EE) pose can correspond to multiple feasible system states. We introduce a collision-avoidance margin concept that quantifies the collision risk for aerial manipulators, and generate an optimal goal state by minimizing it while satisfying the target EE pose and collision-avoidance constraints. Then, a goal-state-biased path searching algorithm is developed in configuration space, where the generated optimal goal state guides the search to efficiently obtain a whole-body path that passes the geometric collision checks, and a weighted-sum cost is adopted to properly measure the distance between states. Finally, the generated path is converted into a dynamically consistent trajectory satisfying feasibility constraints for the flat outputs of the aerial manipulator by solving a gradient-based optimization problem that incorporates both collision-avoidance constraints and feasibility constraints, including velocity limits, acceleration limits, joint-angle limits, and maximum tilt-angle limit. The proposed method incorporates a geometrically accurate whole-body collision model for aerial manipulation, which explicitly accounts for the full geometry of both the multirotor and the robotic arm through multiple sets of spheres, supporting whole-body collision avoidance in constrained environments. The proposed motion planning framework is validated and shown to be effective in both simulation and real-world experiments.

</details>

</section>

<section class="project-section" id="framework" markdown="1">

<h2>Framework</h2>

Given the initial state, target end-effector pose, and an ESDF map, the planner proceeds through three stages: goal state generation, configuration-space path searching, and spatial-temporal trajectory optimization. The searched path initializes the optimization of the complete system's flat-output trajectory.

{% include planning-figure.html file="framework" number=3 width=1408 height=616 alt="ManiPlanning framework: target pose, start state and ESDF map feed goal state generation, path searching and collision-aware trajectory optimization." caption="Method overview. Goal state generation and path searching operate in configuration space; trajectory optimization operates on the spatial-temporal parameters of the flat outputs." %}

<div class="study-row planning-stage" id="goal-state-generation">
  <div>
    <span class="eyebrow">Stage 1</span>
    <h3>Goal state generation</h3>
    <p>The gripper can reach the same pose inside the bin from several hovering positions. A small change in the aircraft’s position can move an elbow away from the rim while the gripper stays on target.</p>
    <p>We optimize the aircraft position, yaw and joint angles while holding the gripper pose fixed. Each sphere covering the robot must clear the obstacles. Among feasible configurations, we minimize the total proximity penalty across all spheres. The chosen configuration becomes the goal for the path search.</p>
  </div>
  <figure class="paper-figure">
    <a href="{{ '/files/maniplanning/figures/bin-goal.png' | relative_url }}">
      <img src="{{ '/files/maniplanning/figures/bin-goal.png' | relative_url }}" width="944" height="552" loading="lazy" alt="The starting configuration on the right and the goal on the left, with the arm reaching vertically into the bin.">
    </a>
    <figcaption>The aircraft starts on the right. At the goal on the left, the gripper reaches inside while the rotors stay above the rim.</figcaption>
  </figure>
  <details class="paper-abstract">
    <summary>How the planner scores clearance</summary>
    <div class="study-row">
      <div>
        <p class="stage-equation"><var>d</var> = [max(0, <var>λ</var><sub>r</sub> <var>r</var> − <var>E</var>(<var>c</var>))]³</p>
        <p>The distance field gives the distance <var>E</var>(<var>c</var>) from a sphere’s center to the nearest obstacle. It must be at least the radius <var>r</var>. The penalty in Eq. (6) is zero at or above <var>λ</var><sub>r</sub> <var>r</var> and grows cubically below it. Equation (7) minimizes the sum across all spheres.</p>
      </div>
      {% include planning-figure.html file="collision-model" number=2 width=1195 height=365 alt="Gray spheres cover the hexrotor. Blue, pink and green spheres follow the individual arm links." caption="Each link has its own set of spheres. As the joints move, the spheres move with the links." %}
    </div>
  </details>
</div>

<div class="study-row planning-stage" id="path-search">
  <div>
    <span class="eyebrow">Stage 2</span>
    <h3>Path search in configuration space</h3>
    <p>Bi-RRT* grows two trees, one from the start and one from the goal. It alternates between them, sometimes sampling the opposite tree’s root to guide the search. A weighted distance combines aircraft translation, the shortest yaw change and the sum of joint-angle changes.</p>
    <p>The planner checks each new edge for collisions, using enlarged spheres to account for aircraft tilt. Once the trees connect, it removes closely spaced waypoints. The remaining configurations describe how to get over the rim and into the bin.</p>
  </div>
  <figure class="paper-figure">
    <a href="{{ '/files/maniplanning/figures/bin-waypoints.png' | relative_url }}">
      <img src="{{ '/files/maniplanning/figures/bin-waypoints.png' | relative_url }}" width="944" height="552" loading="lazy" alt="Discrete whole-body configurations from the starting pose on the right, up over the rim, then down into the bin on the left.">
    </a>
    <figcaption>Each pose is a waypoint. The search chooses the route and arm configurations. The next stage determines the timing.</figcaption>
  </figure>
  <details class="paper-abstract">
    <summary>Why the search enlarges the spheres</summary>
    <div class="study-row">
      <div>
        <p class="stage-equation"><var>r</var>′ = <var>r</var> + 2<var>ρ</var> sin(<var>α</var><sub>max</sub> / 2)</p>
        <p>The search omits roll and pitch. Here <var>ρ</var> denotes the maximum distance from the aircraft’s body-frame origin to the sphere center. The extra radius in Eq. (10) covers the displacement caused by tilting through any angle up to <var>α</var><sub>max</sub>. Spheres farther from the origin need more room.</p>
      </div>
      {% include planning-figure.html file="sphere-adjustment" number=4 width=1120 height=403 alt="The original sphere model next to the model with larger spheres around the arm." caption="Only the path search uses the enlarged spheres. Goal generation and trajectory optimization use the original radii." %}
    </div>
  </details>
</div>

<div class="study-row planning-stage" id="trajectory-optimization">
  <div>
    <span class="eyebrow">Stage 3</span>
    <h3>Trajectory optimization</h3>
    <p>We convert the waypoints into an initial trajectory for the robot’s flat outputs. These are the position of the combined center of mass, aircraft yaw and arm joint angles. The optimizer can reshape the path between the start and goal and change each segment’s duration.</p>
    <p>L-BFGS balances smoothness and travel time against penalties for obstacle proximity and violations of speed, acceleration, joint-angle and tilt limits. The planner checks the resulting motion at dense time samples and repeats the optimization if any check fails.</p>
  </div>
  <figure class="paper-figure">
    <a href="{{ '/files/maniplanning/figures/bin-trajectory.png' | relative_url }}">
      <img src="{{ '/files/maniplanning/figures/bin-trajectory.png' | relative_url }}" width="944" height="552" loading="lazy" alt="Successive poses along the optimized trajectory show the hexrotor climbing as the arm swings down, then lowering the gripper into the bin.">
    </a>
    <figcaption>The planned motion coordinates the climb and arm extension so the gripper clears the rim before descending. <a href="#results">Watch the flight ↓</a></figcaption>
  </figure>
  <details class="paper-abstract">
    <summary>How the optimizer sets the shape and timing</summary>
    <div class="study-row">
      <div>
        <p class="stage-equation"><var>y</var><sub>i</sub>(<var>τ</var>) = <var>C</var><sub>i</sub><sup>⊤</sup> <var>β</var>(<var>τ</var>), &nbsp; 0 ≤ <var>τ</var> ≤ <var>T</var><sub>i</sub></p>
        <p>In Eq. (11), the coefficients <var>C</var><sub>i</sub> set the shape of segment <var>i</var> and <var>T</var><sub>i</sub> sets its duration. The polynomial basis <var>β</var> contains powers of local time from 1 through <var>τ</var>⁷.</p>
      </div>
      <p>For each segment, we estimate how long translation, yaw and joint motion take at their reference speeds. The longest estimate gives the initial duration. The optimizer penalizes the integrated squared jerk of the flat outputs and the total duration. The final checks cannot rule out collisions between samples.</p>
    </div>
  </details>
</div>

</section>

<section class="project-section" id="experiments" markdown="1">

## Real-World Experiments

<div class="study-row">
  <div>
    <h3>Coordinating the hexrotor and arm</h3>
    <p>The F550 hexrotor carries a three-joint arm driven by Dynamixel servos. Eight Qualisys cameras track the aircraft and send its pose to an onboard NVIDIA Jetson NX over Wi-Fi.</p>
    <p>The Jetson plans the motion for the whole robot. It sends flight commands to the Pixhawk 6X over MAVLink and joint commands to the arm through the Dynamixel SDK.</p>
  </div>
  {% include planning-figure.html file="platform" number=5 width=1060 height=853 alt="The flight platform and connections between the motion capture system, onboard computer, flight controller and arm servos." caption="The flight controller compensates for the arm’s motion as the gripper reaches into the workspace." %}
</div>

<div class="figure-pair flight-pair" id="results">
  <figure class="paper-figure">
    {% include planning-video.html file="maniplanning-1" label="Bin picking from above, with top and side views of the flight" %}
    <figcaption><strong>Picking from a bin</strong>The hexrotor climbs first so the gripper clears the rim. The arm then lowers the gripper to the object inside the bin.</figcaption>
  </figure>
  <figure class="paper-figure">
    {% include planning-video.html file="maniplanning-2" label="Shelf picking from the side, with side and overhead views of the flight" %}
    <figcaption><strong>Picking from a shelf</strong>The arm reaches through the opening while the hexrotor stays outside the shelf. The overhead view shows how the aircraft lines up with the opening.</figcaption>
  </figure>
</div>

<div class="study-row">
  <div>
    <h3>How repeatable were the flights?</h3>
    <p>In a separate set of trials, we kept the initial state and target gripper pose fixed for each task. The robot planned a new trajectory and flew it on every trial.</p>
    <table aria-label="Success counts, position tracking errors and minimum clearance in repeated flights">
      <thead><tr><th>Metric</th><th>Bin</th><th>Shelf</th></tr></thead>
      <tbody>
        <tr><td>Successful flights</td><td><strong>5/6</strong></td><td><strong>5/5</strong></td></tr>
        <tr><td>Aircraft RMSE</td><td>11.2 ± 1.7</td><td>9.8 ± 1.2</td></tr>
        <tr><td>Gripper RMSE</td><td>15.9 ± 0.3</td><td>8.4 ± 4.8</td></tr>
        <tr><td>Min. clearance</td><td>11.9 ± 2.7</td><td>7.1 ± 2.8</td></tr>
      </tbody>
    </table>
    <p class="table-note">Table IX. Position errors and clearances are in centimeters, reported as mean ± standard deviation over successful flights.</p>
  </div>
  {% include planning-figure.html file="tracking" number=10 width=1495 height=760 alt="Bin and shelf flights with planned and measured clearance curves and gripper position errors over time." caption="Each plot shows the flight with the median minimum clearance for its task. The markers identify the closest approach and the gripper error at that instant." %}
</div>

<div class="study-row">
  <div>
    <h3>Contact with the bin rim</h3>
    <p>In the one unsuccessful flight, the gripper touched the rim during insertion. We measure the closest approach by checking the distance from every collision sphere’s surface to the nearest obstacle at every sampled instant.</p>
    <p>The clearance threshold determines when the optimizer starts penalizing proximity to obstacles. It does not guarantee a minimum distance during flight.</p>
    <a href="https://www.youtube.com/watch?v=sBdlaGuF9AE">Watch the full trials, including the rim contact ↗</a>
  </div>
  {% include planning-figure.html file="rim-contact" number=11 width=1380 height=359 alt="Four successive frames showing the gripper approaching and striking the edge of the bin." caption="The red circles mark the contact point in the final two frames." %}
</div>

</section>

<section class="project-section" id="simulation" markdown="1">

## Simulation Studies

<div class="study-row">
  <div>
    <h3>How does insertion depth affect planning?</h3>
    <p>We varied the target depth while keeping the rest of the gripper pose fixed. Goal state generation succeeded in all <strong>120 runs</strong>. Its mean computation time stayed below 2 ms at every depth.</p>
    <table aria-label="Mean goal state generation times by insertion depth">
      <thead><tr><th>Depth</th><th>Bin</th><th>Shelf</th></tr></thead>
      <tbody>
        <tr><td>0.10 m</td><td>—</td><td>1.82 ms</td></tr>
        <tr><td>0.20 m</td><td>1.52 ms</td><td>1.90 ms</td></tr>
        <tr><td>0.25 m</td><td>1.50 ms</td><td>—</td></tr>
        <tr><td>0.30 m</td><td>1.49 ms</td><td>1.75 ms</td></tr>
      </tbody>
    </table>
    <p class="table-note">Table III. Each entry averages 20 runs of goal state generation alone. Dashes mark depths outside the test set.</p>
  </div>
  {% include planning-figure.html file="goal-generation" number=6 width=1105 height=810 alt="Three target depths measured down from the bin rim and three depths measured horizontally into a shelf." caption="Deeper targets bring more of the arm inside the container, leaving less space for the links to move." %}
</div>

### How does the collision model affect the trajectory?

At each depth we gave all three optimizers the same 50 initial paths and changed only the collision cost. We checked every resulting trajectory with the same multi-sphere model. At a depth of **0.30 m**, the multi-sphere cost yielded 46 valid trajectories for the bin and 49 for the shelf.

| Collision cost | Bin · 0.30 m | Shelf · 0.30 m |
|:--|--:|--:|
| **Multi-sphere** | **92%** | **98%** |
| Dynamic polyhedron | 74% | 8% |
| Dynamic ellipsoid | 0% | 0% |

<p class="table-note">Table IV. These success rates isolate the trajectory optimization stage. The simulation used a 2 cm distance grid and 12 samples per trajectory segment.</p>

### Does the choice of goal state matter?

For a gripper target 0.30 m inside the bin, we ran the complete planner 40 times with each goal selection strategy. The collision-aware strategy produced two failures, compared with six for random selection and seven for the smallest joint displacement.

| Goal selection | Success | Median planning time |
|:--|--:|--:|
| Collision-aware | **38/40** | 331.0 ms |
| Random feasible | 34/40 | 314.7 ms |
| Minimum joint displacement | 33/40 | 371.2 ms |

<p class="table-note">Table V. Times cover successful runs. Neither difference in success rate reached statistical significance in a two-sided Fisher’s exact test (p = 0.263 and p = 0.154, respectively).</p>

### How does the number of joints affect planning time?

We repeated the 0.25 m bin task with three, four and five arm joints. We held the total arm length and collision spheres fixed. From three to five joints, the median time spent searching for a path rose from 23.3 to 109.6 ms.

| Arm | Success | Median planning time |
|:--|--:|--:|
| 3 joints | 38/40 | 143.5 ms |
| 4 joints | 38/40 | 180.3 ms |
| 5 joints | 37/40 | 229.5 ms |

<p class="table-note">Table VII. Times include all three planning stages in successful runs. Simulations ran on an Intel Core i7-10700K.</p>

</section>

<section class="project-section" id="citation" markdown="1">

<h2>Citation</h2>

Zhaopeng Zhang, Hai Yu, Wei He, Yongchun Fang, Jianda Han, and Xiao Liang. “[A Collision-Aware Motion Planning Framework With Goal State Generation for Aerial Manipulation in Constrained Environments](https://doi.org/10.1109/TIE.2026.3748210).” *IEEE Transactions on Industrial Electronics*, early access, 2026.

[DOI 10.1109/TIE.2026.3748210](https://doi.org/10.1109/TIE.2026.3748210) · [Planner code](https://github.com/cheungsiupaang/ManiPlanner) · [Flight controller](https://github.com/cheungsiupaang/PX4-Autopilot/)

</section>
