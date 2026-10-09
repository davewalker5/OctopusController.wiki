A scenario is a UTF-8 JSON file describing the starting body position, food, circular obstacles, arm parameters and individual reach targets. No additional dependencies are needed.

From the project directory, load the included example:

```sh
./scripts/run.sh scenarios/two-targets.json
```

With the virtual environment activated, either entry point also accepts a file:

```sh
octopus-controller scenarios/two-targets.json
python -m octopus_controller scenarios/two-targets.json
```

The setup opens **paused**. Press **Space** to play or pause, **N** to advance one simulation step while paused, and **D** to restart the loaded setup, paused. The scenario name appears in the window title. Existing selection, target dragging, object editing and parameter controls remain available; **R** still resets only the selected arm's pose.

Restart restores the initial food and obstacles, targets, parameters and arm poses, and clears elapsed simulation time and capture history. It uses the validated setup held in memory. To pick up edits to the JSON file, relaunch with that file. Starting without a filename retains the original running demonstration.

## Example

```json
{
  "version": 1,
  "name": "Two arms reaching for food",
  "body": [400, 460],
  "defaults": {
    "segment_count": 20,
    "segment_length": 12,
    "maximum_bend_degrees": 60,
    "turning_speed_degrees": 90
  },
  "food": [
    { "id": "meal-a", "position": [400, 240], "radius": 12 },
    { "id": "meal-b", "position": [620, 460], "radius": 12 }
  ],
  "obstacles": [
    { "position": [520, 570], "radius": 25 }
  ],
  "arms": [
    { "number": 1, "target": { "food": "meal-a" } },
    {
      "number": 3,
      "parameters": { "segment_count": 24 },
      "target": { "food": "meal-b" }
    },
    { "number": 5, "target": { "position": [400, 650] } }
  ]
}
```

## JSON conventions

The file must contain one JSON object, encoded as UTF-8. Field names are case-sensitive and must match the names below exactly. Unknown fields and duplicate JSON keys are rejected at every level. Comments and trailing commas are not supported.

Numbers must be JSON numbers, not quoted strings or booleans. All coordinates, lengths, radii and speeds must be finite; `NaN`, infinity and numbers too large to represent as finite floating-point values are rejected. Integer fields require integer notation: use `20`, not `20.0`.

Optional fields should be omitted to select their defaults. Explicit `null` is not a substitute for omission. Empty objects are allowed for `defaults` and `parameters`; empty arrays are allowed for `food`, `obstacles` and `arms`.

## Top-level fields

| Field       | JSON type            | Required | Accepted values / meaning                                                     | Default when omitted      |
| ----------- | -------------------- | -------- | ----------------------------------------------------------------------------- | ------------------------- |
| `version`   | Integer              | Yes      | Exactly `1`                                                                   | None                      |
| `name`      | String               | No       | Contains at least one non-whitespace character; displayed in the window title | `"Untitled scenario"`     |
| `body`      | Array of two numbers | No       | Fixed body centre `[x, y]`; both coordinates finite                           | `[400, 460]`              |
| `defaults`  | Object               | No       | Any of the four arm parameters listed below                                   | Built-in arm defaults     |
| `food`      | Array of objects     | No       | Food circles, as described below                                              | `[]`                      |
| `obstacles` | Array of objects     | No       | Obstacle circles, as described below                                          | `[]`                      |
| `arms`      | Array of objects     | No       | Up to eight entries with distinct arm numbers                                 | `[]`; all eight arms idle |

The smallest valid scenario is:

```json
{ "version": 1 }
```

This creates eight idle arms at the default body position with no food or obstacles.

## Coordinates and units

Every `body` or `position` value is an array of exactly two numbers: `[x, y]`. Coordinates, segment lengths and object radii are measured in screen pixels. X increases rightwards and Y increases downwards. Fractional and negative coordinates are accepted.

The visible world spans x = 20–779 and y = 90–759. These are display bounds, not validation limits: off-screen coordinates are accepted and geometry is clipped when drawn. Keep objects and targets within this area to see them.

Arms retain the standard radial attachment points around the body and gently curved initial poses. The format does not set individual attachment points or joint angles.

## Food entries

Each object in `food` accepts only these fields:

| Field      | JSON type            | Required | Accepted values / range                                               | Default when omitted |
| ---------- | -------------------- | -------- | --------------------------------------------------------------------- | -------------------- |
| `position` | Array of two numbers | Yes      | `[x, y]`, both finite                                                 | None                 |
| `radius`   | Number               | No       | Finite and strictly greater than 0 pixels; no explicit upper bound    | `14`                 |
| `id`       | String               | No       | Contains at least one non-whitespace character; unique among food IDs | No named reference   |

Food without an `id` can still be contacted and captured. IDs are case-sensitive and compared exactly; whitespace is not trimmed. For example, `"meal-a"` and `"Meal-A"` are different IDs.

```json
{
  "version": 1,
  "food": [
    { "id": "meal-a", "position": [400, 240], "radius": 12 },
    { "position": [300, 350] }
  ]
}
```

## Obstacle entries

Each object in `obstacles` accepts only these fields:

| Field      | JSON type            | Required | Accepted values / range                                            | Default when omitted |
| ---------- | -------------------- | -------- | ------------------------------------------------------------------ | -------------------- |
| `position` | Array of two numbers | Yes      | `[x, y]`, both finite                                              | None                 |
| `radius`   | Number               | No       | Finite and strictly greater than 0 pixels; no explicit upper bound | `14`                 |

Obstacles are circles. They do not accept an `id`, shape, width or height. Their collection determines their type, so neither food nor obstacles accept a `kind` field.

## Arm entries

Each object in `arms` accepts only these fields:

| Field        | JSON type | Required | Accepted values / meaning                   | Default when omitted    |
| ------------ | --------- | -------- | ------------------------------------------- | ----------------------- |
| `number`     | Integer   | Yes      | 1–8 inclusive; each number may appear once  | None                    |
| `parameters` | Object    | No       | Any of the four arm parameters listed below | Inherit shared defaults |
| `target`     | Object    | No       | Exactly one `position` or `food` field      | Arm remains idle        |

Numbering starts at the top and proceeds clockwise, matching the keyboard controls:

| Arm | Attachment direction |
| --- | -------------------- |
| 1   | Up                   |
| 2   | Upper right          |
| 3   | Right                |
| 4   | Lower right          |
| 5   | Down                 |
| 6   | Lower left           |
| 7   | Left                 |
| 8   | Upper left           |

The order of entries does not matter. Unlisted arms still exist and receive the shared defaults, but remain idle. A listed arm without a target also remains idle; this allows its parameters to be configured without starting a reach.

## Arm parameters and ranges

These same names are accepted in both top-level `defaults` and each arm's `parameters` object. All are optional.

| Parameter               | JSON type | Units                        | Accepted range                                              | Built-in default                                   |
| ----------------------- | --------- | ---------------------------- | ----------------------------------------------------------- | -------------------------------------------------- |
| `segment_count`         | Integer   | Segments                     | 2–100 inclusive                                             | `20`                                               |
| `segment_length`        | Number    | Pixels per segment           | Finite and strictly greater than 0; no explicit upper bound | `12`                                               |
| `maximum_bend_degrees`  | Number    | Degrees                      | Strictly greater than 0 and at most 180                     | `60`                                               |
| `turning_speed_degrees` | Number    | Degrees per second per joint | Finite and strictly greater than 0; no explicit upper bound | Approximately `85.9436692696` (1.5 radians/second) |

`maximum_bend_degrees` limits a joint's relative bend in either direction. `turning_speed_degrees` limits how quickly each joint turns; it is not a tip speed in pixels per second. Zero speed is invalid: omit the arm's target to leave it idle, or pause the simulation.

Degree values are converted internally to radians. Use the degree-suffixed names above in files; `maximum_bend` and `turning_speed` are not accepted file fields. Values must remain positive and finite after conversion to the model's floating-point units; extremely tiny degree values that underflow to zero are rejected.

Parameter precedence, for each individual field, is:

1. The built-in default.
2. A replacement in top-level `defaults`, if supplied.
3. A replacement in the arm's own `parameters`, if supplied.

For example, the complete example above gives every arm 20 segments except Arm 3, which has 24. All arms inherit a segment length of 12, a bend limit of 60 degrees and a turning speed of 90 degrees/second. Overriding one parameter does not discard the others.

The file ranges are wider than some interactive keyboard controls. Keyboard edits retain their existing limits: 2–40 segments, lengths of 6–30 pixels, bends of 5–180 degrees, and turning speeds of 0.25–4 radians/second (approximately 14.32–229.18 degrees/second). Editing a file-supplied value outside a keyboard range can clamp it back into that range.

## Target entries

If `target` is present, it must contain exactly one of the following fields:

| Field      | JSON type            | Accepted values                         | Behaviour                                                |
| ---------- | -------------------- | --------------------------------------- | -------------------------------------------------------- |
| `position` | Array of two numbers | `[x, y]`, both finite                   | Assign a fixed tip destination                           |
| `food`     | String               | Exact ID of an existing entry in `food` | Assign that food's initial centre as a fixed destination |

Coordinate target:

```json
{
  "version": 1,
  "arms": [
    { "number": 1, "target": { "position": [400, 240] } }
  ]
}
```

Named food target:

```json
{
  "version": 1,
  "food": [
    { "id": "meal-a", "position": [400, 240] }
  ],
  "arms": [
    { "number": 1, "target": { "food": "meal-a" } }
  ]
}
```

A food reference resolves at load time. It does not track food moved later or reserve that food for the assigned arm. The normal contact and grasping rules still determine whether an arm captures it. Several arms may reference the same food.

An empty target, `null`, an unknown food ID, or a target containing both `food` and `position` is invalid. Omit `target` entirely for an idle arm.

## Validation and movement

The entire file is checked before a window opens. Invalid input reports the filename and a useful error, for example `Arm 3 references unknown food 'meal-c'`.

Loaded targets use the existing distributed movement, obstacle avoidance and contact-based grasping rules. The loader does not promise that targets are reachable or that an obstacle layout admits a route. Multiple arms can target the same food, with the existing capture rules resolving ownership. This format stores starting conditions, not an in-progress simulation or a sequence of future commands.

## Common validation errors

| Invalid input                       | Reason / correction                       |
| ----------------------------------- | ----------------------------------------- |
| `"version": 2`                      | Only version 1 is supported               |
| `"segment_count": 20.0`             | Use the integer `20`                      |
| `"segment_length": "12"`            | Use a number, not a string                |
| `"maximum_bend_degrees": 181`       | Maximum is 180 degrees                    |
| `"turning_speed_degrees": 0`        | Speed must be strictly positive           |
| `"position": [400]`                 | Supply exactly two coordinates            |
| `"radius": -5`                      | Radius must be strictly positive          |
| Two entries with `"number": 3`      | Each arm number may appear only once      |
| Two food entries with the same `id` | Food IDs must be unique                   |
| `"target": {}`                      | Supply one target field, or omit `target` |
| `"target": { "food": "missing" }`   | Define food with that exact ID            |
| `"segment_lenght": 12`              | Unknown field; use `segment_length`       |

The loader validates the file structure and parameter values, not the physical feasibility of the experiment. Overlapping obstacles, obstacles intersecting initial arm poses, or targets inside obstacles may be accepted as a file but prevent movement. The format has no fields for autoplay, custom arm counts, object tracking, command sequences or saved simulation progress.
