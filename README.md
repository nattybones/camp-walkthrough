# Camp walkthrough

A walkable 3D scene of a camp clearing and shore, built from photos with Gaussian splatting. It runs in a web browser on a computer, a phone or a VR headset. The controls were tested in a simulated Quest 2.

## Controls

| Device | Look | Walk | Change spot |
|---|---|---|---|
| Computer | Drag | W A S D or arrow keys | 1 to 5, or **Next spot** |
| Phone | Drag | Circle at the bottom left | **Next spot** |
| Quest headset | Move your head, right stick turns | Left stick | A, or B for the first spot |

In a headset, choose **Enter VR** first. X lowers the detail if it stutters.

## What is real

The scene comes from 15 photos. Places the photos did not cover look smeared or empty, and ground hidden under objects is filled with nearby ground colours. Distances are estimates.

## Use

The scene and photos belong to their owner, and no licence to reuse them is given. Please don't use the scene commercially: Depth Anything 3, one of the models used to build it, is licensed for non-commercial use (CC BY-NC 4.0).

## Credits

- [Depth Anything 3](https://github.com/ByteDance-Seed/Depth-Anything-3): camera positions and depth
- [RoMa](https://github.com/Parskatt/RoMa): matching between photos
- [gsplat](https://github.com/nerfstudio-project/gsplat): training
- [Spark](https://github.com/sparkjsdev/spark) and [three.js](https://github.com/mrdoob/three.js): the viewer. Their licences are in `THIRD-PARTY-LICENSES.txt`.
