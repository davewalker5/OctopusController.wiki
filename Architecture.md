# Architecture

The program separates graphical interaction from simulation state and numerical rules. Pygame handles the window, input and drawing; the simulation modules do not import Pygame.

The conceptual division described in Central Controller remains visible in the implementation: `CentralController` routes assignments and collects capture reports, `ControlledArm` manages one arm's activity, and `ReachController` schedules the local movement rules. Shared scheduling does not mean that the central controller calculates joint angles.

## Package structure and feature map

Application source lives in `src/octopus_controller`. The table maps modules and classes to the features explained in the principles pages.

| Module               | Class or principal functions                                         | Responsibility and corresponding feature                                                                     |
| -------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `app.py`             | `Application`, `main`                                                | Window lifecycle, keyboard/mouse input, selection, initial scene and fixed-step timing                       |
| `organism.py`        | `CentralController`                                                  | Eight-arm layout, assignment routing, shared simulation time, exclusive capture claims and reports           |
| `organism.py`        | `ControlledArm`                                                      | One arm's active/idle assignment, contact observations, grasp dwell, holding, carrying and retraction        |
| `organism.py`        | `ArmState`, `CaptureReport`                                          | Displayed activity states and immutable records of completed captures                                        |
| `model.py`           | `ArmParameters`, `Arm`                                               | Validated dimensions and movement limits, fixed attachment, relative joint angles and connected geometry     |
| `model.py`           | `ReachController`                                                    | Target storage, previous neighbour requests, trial joint movements, avoidance status and movement acceptance |
| `segment_control.py` | `SegmentRequest`, `request_start`, `turn_segment`, `wrap_angle`      | Local request construction, neighbour bend constraints, gradual turning and shortest-angle calculations      |
| `geometry.py`        | `Point`, `validate_point`, `closest_point`, `pose_points`            | Common coordinates, validation, finite-segment projection and forward reconstruction of joint positions      |
| `sensing.py`         | `ObjectKind`, `WorldObject`, `Contact`                               | Object types, immutable circular scene objects and immutable local observations                              |
| `sensing.py`         | `detect_contacts`                                                    | Segment sensing strips tested against food and obstacle circles                                              |
| `sensing.py`         | `Environment`                                                        | Editable object collection, stable identities, immutable snapshots and pointer selection                     |
| `avoidance.py`       | `steer_around_obstacles`, `safe_motion`                              | Local circular-boundary steering and conservative swept arm-clearance checks                                 |
| `grasping.py`        | `grasp_candidate`, `Grip`                                            | Adjacent same-food contact qualification, rigid attachment transforms and swept payload checks               |
| `view.py`            | `draw_scene`, `draw_sidebar`, `draw_arm`, `draw_card`, `draw_keycap` | World rendering, contact/ownership indicators, status cards, selected settings and shortcut reference        |
| `assets/octopus.png` | Packaged image asset                                                 | Window icon and the icon beside the main title and subtitle                                                  |

```mermaid
flowchart TD
    Entry["Entry point"] --> App["app.py: Application"]
    App --> Central["organism.py: CentralController"]
    App --> Scene["sensing.py: Environment"]
    App --> View["view.py: rendering"]
    Central --> Arm["organism.py: ControlledArm x 8"]
    Arm --> Reach["model.py: ReachController and Arm"]
    Arm --> Sensing["sensing.py: local contacts"]
    Arm --> Grip["grasping.py: capture and payload"]
    Reach --> Local["segment_control.py: neighbour rules"]
    Reach --> Avoid["avoidance.py: steering and movement guard"]
    Reach --> Geometry["geometry.py: shared geometry"]
    Sensing --> Geometry
    Avoid --> Geometry
    Grip --> Geometry
    Scene -.->|"Snapshots"| Arm
    Central -.->|"Read-only display access"| View
    Scene -.->|"Objects"| View
```

This is a responsibility and data-flow diagram rather than a complete import graph. All eight arms currently run in one process and are visited sequentially. Their independence comes from separate state and local rules, not separate threads or network connections.

## Application lifecycle and timing

`main` initialises Pygame, loads the packaged icon, creates fonts and the window, and then runs the application loop. Cleanup occurs in a `finally` block so the graphical resources are released even if an error interrupts the loop.

`Application` owns the `CentralController` and `Environment`. It also owns presentation interaction state: selected arm, placement tool, selected scene object, drag flags, pause flag and accumulated frame time.

The frame loop performs three tasks:

1. Handle pending input events.
2. Advance as many complete simulation ticks as the accumulated time allows.
3. Draw the current model state and present the frame.

Simulation ticks are `1 / 120` second. The display clock aims for at most 60 frames per second. `Application.advance` adds no more than 0.1 second from any single frame, avoiding a large catch-up jump after a window stall. That cap deliberately discards excess wall time: simulation time is not guaranteed to match wall time after a stall.

Pause prevents normal advancement. Single-step calls the same full simulation path for exactly one tick. Scene edits refresh sensing while paused, but do not advance contact dwell timers or move arms. A blocked/avoiding movement state is recalculated when simulation movement next advances.

## Full simulation step

The application uses `CentralController.step(elapsed_seconds, environment)` for the complete lifecycle.

```mermaid
flowchart TD
    Start["Validate duration"] --> Time["Advance shared simulation time"]
    Time --> Owners["Collect existing grip owners"]
    Owners --> Next["Visit next arm in stable order"]
    Next --> Local["ControlledArm.update_grasp"]
    Local --> Capture{"New capture?"}
    Capture -->|"Yes"| Report["Reserve object and record report"]
    Capture -->|"No"| More{"More arms?"}
    Report --> More
    More -->|"Yes"| Next
    More -->|"No"| Refresh["Refresh all sensing from final scene"]
```

Each arm takes a current scene snapshot when it is visited. A carried object moved by an earlier arm is therefore visible to a later arm in that same step. The final refresh makes all displayed contact readings correspond to the final scene.

`ControlledArm.update_grasp` first reconciles existing attachments and refreshes local contact. Its main branches are:

- **Already holding:** delegate to `_carry`, which either holds still or attempts movement.
- **Eligible food contact:** keep the pose still, accumulate dwell time, and create a `Grip` when the threshold is met.
- **No eligible candidate:** clear incomplete grasp progress and perform ordinary reaching/sensing through `update`.

The arm returns a newly captured object ID once. The central controller then reserves that object for later arms in the step, increments `capture_count`, and appends a `CaptureReport`. The report deque retains at most 32 entries; the total count is retained independently.

This reservation order prevents double ownership. It is not a goal-ranking system. Within an arm, `grasp_candidate` also uses stable object identity order when several foods qualify.

## Snapshot updates versus scene updates

Two update interfaces serve different purposes:

| Interface                                      | Purpose                                                 | Scene mutation and capture reporting                                                                     |
| ---------------------------------------------- | ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `CentralController.step(seconds, environment)` | Full interactive simulation                             | Supports grasping, ownership, carried-object movement and reports                                        |
| `CentralController.update(seconds, objects)`   | Isolated reaching/sensing against an immutable snapshot | Does not perform the grasp lifecycle or advance central simulation time                                  |
| `CentralController.refresh_sensing(objects)`   | Reconcile scene edits and update displayed observations | Does not advance movement or dwell time; can release invalid grips and cancel invalid contact candidates |

Use `step` when simulating capture or carrying. `update` is useful for numerical experiments that need only reaching and contact observations, and for testing those behaviours independently. It is not an interchangeable way to advance a live carrying scene.

## Arm geometry and local movement

`ArmParameters` validates the segment count, segment length, maximum bend and turning speed. `Arm` stores its fixed base and relative joint angles. Its `points` property reconstructs a fresh list through `geometry.pose_points`, keeping connectivity and lengths exact without storing a second mutable representation of the pose.

`ReachController` owns the target and the previous `SegmentRequest` messages. In each movement update it:

1. Filters the scene to obstacle circles, leaving food out of collision handling.
2. Handles an enclosed target or a completed ordinary reach.
3. Builds local endpoint goals from the previous neighbour requests, with the target supplied only at the tip.
4. Redirects local goals around nearby obstacles and computes new requests.
5. Proposes bounded joint turns from the fixed base outwards, rechecking local steering from each updated attachment.
6. Accepts the proposed angles only when `avoidance.safe_motion` approves the swept movement.

The controller stores new requests even when the geometric guard rejects the trial pose. This allows later requests to evolve without forcing unsafe movement. The guard examines the whole trial movement but only returns an accept/reject result; it does not generate a centrally planned pose.

The equations and coordinate conventions are described in Reach Controller and Arm Movement. `segment_control.py` contains the small numerical rules without access to the whole arm, while `ReachController` schedules those rules and materialises the connected chain.

## Sensing and scene ownership

`WorldObject` is an immutable dataclass containing a positive identity, centre, type and radius. `Environment` owns a private identity-to-object dictionary. Moving an object replaces its record; `objects` returns an immutable tuple snapshot. Removing an object does not reuse its ID later.

`detect_contacts` returns immutable `Contact` records containing the segment index, object identity, object type and closest position on the segment. Each `ControlledArm` replaces its own contact tuple on refresh. Multiple observations of one object and multiple objects on one segment remain distinguishable.

The environment stores no separate grip-owner table. Existing `Grip` records provide ownership when `CentralController.step` builds the unavailable-ID set. A completed local capture is added immediately to that set for the rest of the step.

User object edits call `release_object` before directly moving or deleting a held object. Sensing also checks whether a grip's object still exists at its expected attachment position. This second check reconciles external scene edits and prevents a deleted or dragged object from being recreated or snapped back.

## Grasping and carrying

`grasp_candidate` groups food contacts by object identity and looks for consecutive segment indices. Two adjacent segments must maintain the same candidate for 0.25 simulation seconds. During that interval, the arm retains its pose. An interrupted candidate loses its accumulated time.

`Grip.attach` records the object's position relative to the final segment in the qualifying pair. `Grip.centre` applies that local offset to any subsequent pose. This is a rigid latch model: it does not solve friction forces or require both original contacts to remain present after capture.

When carrying, `ControlledArm._carry` translates the requested object destination into a changing tip objective. It saves the previous angles, lets the reach controller attempt a movement, and then calls `Grip.safe_motion` for the object's swept circle. If the payload check fails, it restores the previous angles and marks movement blocked. The scene object moves only after an accepted payload check.

Retraction is an ordinary carrying destination 40 pixels outward from the fixed attachment along the initial arm direction. Arrival within two pixels changes carrying to holding. Releasing clears the attachment and idles the arm. Geometry resets release held food before rebuilding the arm; speed-only edits preserve the attachment.

## State and presentation

`ArmState` is derived from underlying flags, contacts and grip state rather than stored as an independently mutable state variable. Display priority is:

1. Blocked or Avoiding, while the arm is active.
2. Holding, Carrying or Retracting when a grip exists.
3. Grasping while a candidate is maturing.
4. Contact when observations exist.
5. Idle, Reached or Reaching according to activity and reach progress.

A displayed restriction does not erase other state. For example, a blocked carry still has a grip, a carry destination and contact observations. `ReachController.status` separately provides the “Beyond reach” diagnosis used by the selected-arm display.

`view.py` reads these values but does not move objects, change angles or assign tasks. It draws the world, arm identities, contact locations, ownership rings and the three sidebar cards. The keypress/action table is a reference, not a set of clickable buttons. Fonts are created at startup and supplied to rendering; the smaller font is shared by settings contents and shortcut contents.

World bounds are shared with input handling so drag positions are clamped to the visible area. This is a presentation boundary, not an additional collision wall in the model.

## Important defaults and boundaries

| Setting                                   | Current value or distinction                                                |
| ----------------------------------------- | --------------------------------------------------------------------------- |
| Arms                                      | Eight, with fixed radial attachments                                        |
| Body radius                               | 32 pixels                                                                   |
| Segments per arm                          | 20 by default; model accepts 2–100, interface adjusts 2–40                  |
| Segment length                            | 12 pixels in the eight-arm scene; standalone `ArmParameters` defaults to 18 |
| Maximum relative bend                     | π/3 radians, displayed as 60 degrees                                        |
| Turning speed                             | 1.5 radians per second per joint                                            |
| Local steering response                   | 20 per second                                                               |
| Ordinary reach and carry tolerance        | 2 pixels                                                                    |
| Sensing radius and arm obstacle clearance | Both 3 pixels, but used for separate tests                                  |
| Default scene object radius               | 14 pixels                                                                   |
| Obstacle lookahead                        | Up to three segment lengths                                                 |
| Grasp requirement                         | Two adjacent contacts on one food for 0.25 seconds                          |
| Retraction offset                         | 40 pixels from the fixed arm base along its initial heading                 |

These are model and interface defaults, not biological measurements. An arm can remain trapped by the local rules. Obstacles are circles; body collision, arm-to-arm collision, grasp-force modelling and goal-priority arbitration are not implemented.

## Running and verification

The package declares Python 3.14 or newer and Pygame Community Edition. The development dependencies are pytest and Ruff. NumPy is not required by the current implementation.

From the project root with the supplied environment activated:

```sh
python -m octopus_controller
```

The installed `octopus-controller` command calls `app.main`, and `scripts/run.sh` activates the local environment before launching it. Package-relative icon loading avoids depending on the current working directory.

The automated checks are:

```sh
python -m pytest
python -m ruff check src tests
python -m ruff format --check src tests
```

Tests are organised by responsibility:

| Test file                 | Main coverage                                                                    |
| ------------------------- | -------------------------------------------------------------------------------- |
| `test_model.py`           | Reaching, retargeting, geometry invariants, speed/bend limits and invalid inputs |
| `test_segment_control.py` | Local numerical edge cases and one-neighbour-per-tick propagation                |
| `test_organism.py`        | Independent arms, radial layout, assignments, idle/resume and isolation          |
| `test_sensing.py`         | Contact boundaries, object types, stable identity and contact clearing           |
| `test_avoidance.py`       | Detours, swept crossings, blocked targets and retained constraints               |
| `test_grasping.py`        | Dwell, ownership, reporting, carrying, retraction, release and payload safety    |
| `test_app.py`             | Input, pause/step, scene editing, default demonstrations and headless rendering  |

The numerical tests are deterministic. Graphical tests use SDL's dummy display and audio drivers, allowing interface and startup checks without opening a desktop window.
