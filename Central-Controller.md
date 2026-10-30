One of the most interesting questions raised by an octopus's nervous system is how much control needs to come from a central brain. With eight extraordinarily flexible arms, specifying the position of every segment centrally would be an enormous task.

Octopus Controller explores a simpler arrangement: **the central controller assigns objectives, while individual arms work out how to move towards them.** It is a computational experiment inspired by distributed control, not a reconstruction of the biological circuitry of an octopus.

For example, the instruction *"Arm 3, reach this position"* specifies a destination, not the precise shape the arm must adopt to get there. Arm 3 retains that objective while its local controller exchanges requests between neighbouring segments, limits their movement and responds to obstacles. The central controller does not calculate and impose a complete arm pose.

## Dividing the Work

The responsibilities of the central controller and those of each arm are deliberately different:

| Activity   | Central controller                                        | Individual arm                                                           |
| ---------- | --------------------------------------------------------- | ------------------------------------------------------------------------ |
| Assignment | Sends a reach or idle instruction to a selected arm       | Retains and carries out the instruction                                  |
| Reaching   | Supplies the destination                                  | Exchanges requests between neighbouring segments and turns them          |
| Obstacles  | Makes the shared environment available                    | Steers around nearby boundaries and rejects unsafe movement              |
| Hazards    | Makes hazardous regions available to local sensing        | Detects aversive regions locally, recoils and redirects movement         |
| Conflicts  | Applies system-level arbitration when priorities clash     | Yields, withdraws or retains tasks according to the outcome              |
| Sensing    | Schedules updates and allows their results to be observed | Determines which segments are touching which objects                     |
| Grasping   | Receives capture reports and prevents duplicate ownership | Recognises sustained contact by adjacent segments and establishes a grip |
| Carrying   | Supplies a new destination                                | Moves the attached object while respecting movement constraints          |

The arrangement can be summarised as follows:
<p>
<img src="https://github.com/davewalker5/OctopusController/blob/main/images/controller-arrangement.png" alt="Controller Arrangement">
</p>

Obstacles and hazards deliberately represent different kinds of environmental problem. An obstacle constrains where an arm can physically move, so local steering attempts to find a route around it and geometric checks prevent penetration. A hazard remains physically accessible but aversive and local detection can provoke recoil, temporarily moving the arm away from both the hazard and, potentially, its assigned target.

The central objective does not necessarily change when this happens. A local hazard response can interrupt direct progress, increase separation from the hazardous region and then allow the arm to resume its existing task. This distinction is explored in detail in **Hazards and Local Avoidance**.

There is an important limitation here. **The central controller does not decide autonomously which objective is most valuable.** In the present simulation, assignments originate with the experimenter or are specified in a scenario's starting conditions.

## Eight Arms, Independent Tasks

Each arm maintains its own destination, local messages, joint configuration and activity state. Changing the target of one arm does not replace the targets of the others, and an idle arm does not prevent its neighbours from moving.

Imagine three activities happening at once:

| Arm   | Activity                            | Expected behaviour                                                                        |
| ----- | ----------------------------------- | ----------------------------------------------------------------------------------------- |
| Arm 1 | Holding captured food               | Maintains its pose and attachment                                                         |
| Arm 3 | Reaching past an obstacle or hazard | Continues making local adjustments, steering around constraints or recoiling from hazards |
| Arm 6 | Idle                                | Remains still while continuing to sense nearby objects                                    |

This independence does not mean the arms inhabit separate environments. They encounter the same objects. If one arm moves a food object, the others can encounter it in its new position. A shared ownership rule also prevents two arms from holding the same object simultaneously.

Some interactions are deliberately outside the present model: the arms do not collide with one another, lift objects cooperatively or pull the central body in different directions. Those would require additional rules.

## What Can the Central Controller Ask an Arm to Do?

The available assignments cover more than simply reaching towards a point:

| Assignment | Description                                                                                                                                                                            |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Carry      | Once an arm is holding food, a destination refers to the *centre of the food object* rather than the arm tip. The local controller adjusts its movement accordingly                    |
| Idle       | Stop active movement without necessarily releasing an existing grip. Sensing continues, but an idle arm does not initiate a new grasp                                                  |
| Reach      | Move the arm tip towards a specified position. If the arm encounters sustained contact with food, it can establish a grasp locally, without waiting for a separate central instruction |
| Release    | Detach the food where it is and return the arm to idle. A new instruction is required before it can grasp the same object again                                                        |
| Retract    | Carry held food towards a point near the arm's attachment to the body. The arm changes its destination; its segments do not become shorter                                             |

There is also a separate *reset pose* operation. This rebuilds the arm's geometry and releases any held food, because an existing grip cannot safely remain attached to segments that have been recreated.

## Observing What the Arms Are Doing

An important part of the experiment is being able to distinguish an instruction from the behaviour that follows it.

When an arm successfully captures food, it reports the arm, the object and the simulation time. This event is recorded once, rather than repeatedly while the food remains held. The simulation retains the 32 most recent capture reports and a total capture count.

Ordinary contact readings remain **local sensory observations**. A segment may report that it is touching food, an obstacle or another environmental feature, and the interface can display that information so that the behaviour of the arm can be inspected.

Contact by itself, however, does not create a new objective. If an arm has been instructed to reach a particular position, touching something along the way does not mean that the central controller has suddenly decided that the object should become the arm's target.

Instead, local controllers may use contact information to modify their immediate behaviour — for example, by beginning the process that can lead to a grasp when suitable food contact is sustained. Only events that the model explicitly treats as significant are reported upwards or allowed to affect the wider control state.

This preserves an important distinction within the simulation:

> An arm can sense and respond to its surroundings locally without every sensory event becoming a new centrally assigned intention

Hazard detection follows the same general principle of local observation. A hazard can alter an arm's immediate behaviour without automatically creating a new central objective. This is important to the model: local recoil is a response to environmental information, not evidence that the central controller has replanned the entire task.

The simulation displays a concise state for each arm:

| State      | What it means                                                                             |
| ---------- | ----------------------------------------------------------------------------------------- |
| Avoiding   | Nearby obstacles are altering local movement requests                                     |
| Blocked    | A movement has been rejected, or a destination lies within an obstacle's clearance region |
| Carrying   | The arm is moving attached food towards a destination                                     |
| Contact    | Local sensors are touching an object; this does not yet constitute a grasp                |
| Grasping   | Adjacent segments have maintained contact with food for the required time                 |
| Holding    | Food is attached, but is not currently being moved                                        |
| Idle       | No movement assignment is active, and no higher-priority condition is being displayed     |
| Reached    | Its tip is within the specified arrival tolerance                                         |
| Reaching   | The arm is moving towards a tip destination                                               |
| Retracting | The arm is carrying food towards the body                                                 |

These labels describe the arm's most relevant *displayed* condition, not mutually exclusive physical states. A carrying arm may still sense contact while displaying **Blocked**. An obstacle can stop a carrying movement without detaching the food. Even an idle arm may show **Contact** if something touches it.

This distinction is useful when watching the simulation as the displayed status is a summary of what is happening, not an exhaustive account of every contact and constraint.

The same caution applies to arbitration and event history. A selected action describes what the controller has decided should take priority; the arm's movement state describes what it is actually managing to do; and a recorded event describes something that happened previously. A withdrawal decision can therefore remain active while movement is blocked, and a previous capture report does not prove that the object is still being held.

Hazard response adds another temporary local condition to this picture. An arm may still retain a **Reaching** or **Carrying** objective while part of its movement is being redirected away from a hazard. The objective describes what it is trying to achieve; the local response describes what it must deal with on the way.

## Sharing Time and Resolving Conflicts

All eight arms advance according to the same simulation timestep and the central controller updates them in a fixed order. This helps make experiments repeatable, but should not be mistaken for eight separate physical processors operating at different speeds.

The shared environment also requires a rule for ownership. Once an arm captures a food object, that object cannot be claimed by another arm. If several claims would succeed in the same update, the first completed claim in arm order wins. When several food objects are eligible for one arm, object identifiers provide a consistent ordering.

These rules resolve the practical question:

> Which arm is holding this object?

They do **not** attempt to answer the more interesting behavioural question:

> Which arm ought to have it?

The controller includes a deliberately simple arbitration layer for several specific conflicts. Local hazard avoidance can override reaching, withdrawal can override holding, competing claims to the same resource are resolved deterministically, and assigned tasks take precedence over incidental discoveries. **Conflict Resolution** explores those rules in detail.

## Where Central Control Stops

The most important design principle is also a deliberate limitation: **The central controller does not plan a collision-free route for an entire arm.**

Instead, local movement requests respond to nearby obstacles. A separate whole-arm geometric check can reject an unsafe turn, but it does not calculate a substitute path. Local steering proposes movements; the geometric check enforces constraints.

Hazards extend that separation in a different direction. They do not make a region geometrically forbidden. Instead, local sensing produces an aversive influence and, when necessary, an active recoil. The central controller can continue to specify the same destination while the arm temporarily moves away from the hazardous stimulus.

Grasping works along similar lines. Sustained contact between adjacent segments triggers a grasp locally. The central controller records the capture and prevents conflicting claims, but it does not prescribe the precise joint movements that produce the grip.

This separation between **assigning an objective** and **working out how to carry it out** is central to the investigation. It allows us to observe what a collection of local control rules can achieve within a shared environment, and where those rules begin to struggle.

**Reach Controller and Arm Movement**, looks more closely at the local rules governing the movement of individual arms.
