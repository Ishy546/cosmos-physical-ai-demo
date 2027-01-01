# Sample videos

The notebook looks for these exact filenames and skips any that are missing. To test your own footage, replace a file and keep its name.

| File | What happens | Original file in [NVIDIA/cosmos](https://github.com/NVIDIA/cosmos/tree/0005b7febf5cb1bc94657baf9ba67409e9ff6d12) |
| --- | --- | --- |
| `clip1_manipulation.mp4` | A robot arm grips a metal bowl on the left of a wooden counter, moves it to the middle, and lets go. | `skills/cosmos3-inference-action/assets/bridge_lerobot_example/videos/observation.images.image_0/chunk-000/file-000.mp4` |
| `clip2_driving.mp4` | A car drives through a city intersection toward a second crosswalk, where a pedestrian crosses from right to left. | `skills/cosmos3-inference-reasoning/assets/action_cot_driving_scene.mp4` |
| `clip3_edge_case.mp4` | A simulated scene with a green panel. Metal balls move past quickly in the first second, then one slowly leaves the frame on the right. | `skills/cosmos3-inference-reasoning/assets/physical_plausibility.mp4` |

The clips are unmodified apart from their names, and are shared under the [OpenMDW 1.1 license](LICENSE-OpenMDW-1.1.txt).
