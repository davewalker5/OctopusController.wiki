## Overview

Octopus Controller explores the control of flexible, octopus-inspired arms through a series of increasingly sophisticated simulations.

The demonstrations progress from controlling a single arm to coordinating multiple arms, responding to local sensory information, navigating around obstacles and interacting with objects through grasping.

The underlying theme is **distributed control**: investigating how relatively simple control mechanisms, operating at the level of individual arms, can contribute to more complex and coordinated behaviour.

These demonstrations illustrate the capabilities of the simulation rather than attempting to reproduce the biological nervous system of an octopus in complete detail.

## 1. Single-Arm Controller

<img src="https://github.com/davewalker5/OctopusController/blob/main/images/01-single-arm-controller.gif" alt="Single Arm Controller" width="600">

The first demonstration establishes the basic movement capabilities of a single flexible arm.

Unlike a conventional rigid robotic manipulator, an octopus arm can bend continuously along its length, allowing it to adopt a wide range of shapes while reaching towards a target.

This demonstration illustrates:

- Control of a flexible, multi-segment arm
- Changes in arm curvature during movement
- Movement of the arm towards a specified target

**Significance:** Establishes the fundamental control mechanism used in subsequent demonstrations. More complex behaviours depend upon the ability to position and reshape individual arms.

## 2. Multi-Arm Controller

<img src="https://github.com/davewalker5/OctopusController/blob/main/images/02-multiple-arm-controller.gif" alt="Multi-Arm Controller" width="600">

The second demonstration extends the single-arm controller to a complete arrangement of eight arms.

Each arm can move independently, allowing the system to represent multiple simultaneous movements without treating the entire animal as a single rigid mechanism.

This demonstration illustrates:

- Eight flexible arms arranged around a central body
- Independent movement and positioning of individual arms
- Simultaneous operation of multiple arm controllers

**Significance:** Introduces the multi-arm architecture and provides the foundation for investigating distributed control.

In an octopus, the central nervous system interacts with substantial neural circuitry distributed throughout the arms. This simulation takes inspiration from that organisation while adopting a simplified computational model.

## 3. Local Sensing

<img src="https://github.com/davewalker5/OctopusController/blob/main/images/03-local-sensing.gif" alt="Local Sensing" width="600">

The third demonstration introduces local environmental sensing.

Rather than relying exclusively on predefined movement targets, individual arms can respond to local contact with nearby objects. This is contact sensing, not long-range food detection.

This is an important step towards modelling behaviour in which the environment influences how an arm moves.

This demonstration illustrates:

- Contact detection along each segment’s sensing strip
- Arm responses informed by nearby environmental features
- The interaction between sensory information and movement control

**Significance:** Introduces sensory feedback into the control process.

Biological octopus arms possess extensive sensory capabilities, including receptors associated with their suckers. These allow an arm to acquire information about objects it encounters.

The simulation explores the broader computational principle that local sensory input can influence an appendage's behaviour without requiring every response to be individually specified by a central controller.

## 4. Obstacle Avoidance

<img src="https://github.com/davewalker5/OctopusController/blob/main/images/04-obstacle-avoidance.gif" alt="Obstacle Avoidance" width="600">

The fourth demonstration introduces environmental constraints in the form of obstacles.

Reaching a target is no longer simply a matter of moving towards a destination. The arm must modify its movement in response to objects that obstruct its path.

This demonstration illustrates:

- Detection of nearby obstacles
- Modification of arm movement in response to environmental constraints
- Continued target-directed movement while negotiating obstacles

**Significance:** Extends the controller from basic target-directed movement towards environmentally responsive navigation.

Obstacle avoidance is particularly relevant to flexible appendages because the available movement strategies extend beyond those of conventional rigid-jointed manipulators. An arm may change its curvature and configuration to negotiate the surrounding environment.

## 5. Grasping

<img src="https://github.com/davewalker5/OctopusController/blob/main/images/05-grasping.gif" alt="Grasping" width="600">

The fifth demonstration extends the controller from positioning an arm to interacting with an object.

An arm approaches food and establishes a grip when two adjacent segments maintain eligible contact for the required interval. The model represents the resulting grip as an attachment, not a physical simulation of sucker adhesion or friction.

This demonstration illustrates:

- Target-directed reaching
- Curvature changes associated with grasping
- Object interaction through coordinated arm movement

**Significance:** Introduces an important functional behaviour: object manipulation.

Grasping requires movement to be organised around an interaction with the environment, rather than merely achieving a particular position.

It also provides a foundation for investigating carrying and the interaction between grasping, safety responses and competing tasks. Cooperative lifting is not currently modelled.

---

## From Movement to Behaviour

Considered together, the five demonstrations represent a progression in the capabilities of the control system:

| Stage | Capability         | Principal development                          |
| ----- | ------------------ | ---------------------------------------------- |
| 1     | Single-arm control | Flexible movement towards a target             |
| 2     | Multi-arm control  | Simultaneous operation of eight arms           |
| 3     | Local sensing      | Movement informed by environmental information |
| 4     | Obstacle avoidance | Movement adapted to environmental constraints  |
| 5     | Grasping           | Purposeful interaction with objects            |

The progression illustrates how additional capabilities can be built upon a relatively simple movement controller.

Of particular interest is the relationship between central coordination and local control. In biological octopuses, the nervous system distributes substantial sensory processing and motor control throughout the arms.

The simulation provides a simplified experimental framework for exploring aspects of this organisation.

## Beyond the five demonstrations

The original five demonstrations introduce movement, sensing, avoidance and grasping. The current controller also explores local hazard recoil, escalation to central control and deterministic conflict resolution. These additions are best explored through the dedicated [Hazards, Recoil and Conflict Resolution](https://github.com/davewalker5/OctopusController/wiki/Hazards-Recoil-and-Conflict-Resolution) guide and its scenarios. For a combined movement-and-grasping example, see [Behaviour Showcase](https://github.com/davewalker5/OctopusController/wiki/Behaviour-Showcase).

## Scope and Limitations

Octopus Controller is a biologically inspired computational experiment, not a detailed neurophysiological model.

The demonstrations should therefore be understood as examples of simulated control behaviours rather than evidence that the biological mechanisms employed by real octopuses have been reproduced.

In particular, the simulation does not establish that its behaviours arise through the same neural processes observed in living animals.

Nevertheless, it provides a useful foundation for investigating distributed control, sensory feedback and the relationship between local and coordinated behaviour.
