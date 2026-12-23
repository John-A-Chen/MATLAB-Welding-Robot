# MATLAB Welding Robot

A simulated welding cell with two robot arms: a large KUKA holds the heavy part while a UR3e welds it. It was a team project for 41013 Industrial Robotics. I came back to it for 41014 Sensors and Controls, using a camera to guide a Dobot Magician.

[![Final video](https://img.youtube.com/vi/RnitCm5TBhw/hqdefault.jpg)](https://youtu.be/RnitCm5TBhw)

[Read the full write-up on my portfolio](https://john-a-chen.github.io/projects/matlab-welding-robot.html)

**Videos:** [final video](https://youtu.be/RnitCm5TBhw), [team video](https://youtu.be/qjHxWVd3D6w), [camera calibration and tracking](https://youtu.be/nlIlINuIPB4)

## What it does

- Moves both arms along planned paths in the same space (resolved motion rate control).
- Slows down near awkward poses instead of jumping (damped least squares).
- Checks each link against ellipsoids around the obstacles.
- Lets you move the joints with sliders, or the tool with a game controller, and has an E-stop.

It ran in simulation only. Do not use it to control a real welder.

## Run it

You need MATLAB, Peter Corke's Robotics Toolbox, and the helper classes from the subject (such as `RobotBaseClass` and `PlaceObject`). See `docs/dependencies-and-setup.md`.

Open this folder in MATLAB, then run:

```matlab
bootstrap_paths
start_welding_demo('A2')
```

`A2` is the full demo. `A230` tries different motion settings, and `A2J2` is a lighter version for testing.

## Where things are

```text
src/controllers/   the main demos
src/models/        robot models
src/experiments/   motion and camera experiments
src/utils/         start-up and helper scripts
assets/            meshes, textures and photos
docs/              setup notes and a map of the files
archive/           old scripts, kept for reference
```
