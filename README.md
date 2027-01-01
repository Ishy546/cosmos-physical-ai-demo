# Physical AI Reasoning with NVIDIA Cosmos3-Edge

Ask a 4B-parameter model what is happening in a robot or driving video, what should happen next, and what could go wrong, all on a single GPU.

<!-- TODO: put the demo here. Either drag an .mp4 into GitHub's README editor, or commit a GIF and use:
![Demo: Cosmos3-Edge reasoning about a video clip](assets/demo.gif)
-->

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ishy546/cosmos-physical-ai-demo/blob/main/cosmos_physical_ai_demo.ipynb)

## What is Embodied / Physical AI Reasoning?

Video captioning tells you what is in a clip: "a robot arm next to a cup." Physical AI reasoning asks what that means for something that has to act in the scene. Is the cup within reach? What is the next safe move? What might that pedestrian do? Answering well takes a grasp of space, time, cause and effect, and objects that still exist when they are out of view.

## Quickstart

1. **Get a GPU.** Click the Colab badge above, then choose *Runtime → Change runtime type → A100 GPU*.
2. **Add a Hugging Face token (optional).** Cosmos3-Edge is not gated, so this only raises download limits. Create a [Read token](https://huggingface.co/settings/tokens), then add it under the key icon in Colab's left sidebar as `HF_TOKEN`.
3. **Run everything.** Choose *Runtime → Run all*. The notebook downloads the model, tests it on a clip from NVIDIA, then runs three prompts on each clip in [`sample_videos/`](sample_videos/).

To use the model on your own video, call the notebook's helper:

```python
result = run_inference("my_clip.mp4", "What should the robot do next?")
print(result["output"], result["latency_s"])
```

## Results & Failure Modes

> **Status:** the notebook is ready, but the results below have not been filled in yet.

| Clip | Prompt | Output summary | Latency | What worked | What failed |
| --- | --- | --- | --- | --- | --- |
| Manipulation: robot arm moves a bowl | TODO | TODO | TODO | TODO | TODO |
| Driving: pedestrian at a crosswalk | TODO | TODO | TODO | TODO | TODO |
| Edge case: fast balls that leave the frame | TODO | TODO | TODO | TODO | TODO |

Each clip is run with three prompts:

- **Scene description:** "Describe the objects, their spatial positions, and what happens in this video."
- **Task planning:** "What should the robot/vehicle do next to safely complete the task? List the steps."
- **Safety check:** "Identify any potential collisions, obstacles, or unsafe states in this scene."

## Setup Gotchas

- **Use Transformers 5.15 or newer.** Earlier releases do not include the `cosmos3_edge` model type. The notebook pins 5.27.1.
- **The default frame rate is not the recommended one.** NVIDIA recommends 4 fps video input, but the Transformers processor samples at 2. The notebook samples at 4 fps itself and passes the matching timestamps to the model. It samples by timestamp, so phone and screen recordings with a variable frame rate also work.
- **An empty answer usually means the token budget ran out.** The model thinks before it answers, and a low `max_new_tokens` can end the output before the answer starts. The notebook allows 4096 tokens and flags any output that was cut off.
- **Colab shows a red `datasets` / `huggingface-hub` conflict during install.** Transformers pulls in a newer `huggingface-hub` than Colab's preinstalled `datasets` allows. This notebook does not use `datasets`, so you can ignore the message.
- **It needs less memory than "4B" suggests.** Transformers loads only the 2.44B-parameter reasoner: 4.87 GB of GPU memory for the weights, and a 6.19 GB peak on a 25-frame clip (measured on an A100 40 GB in bfloat16). The download is still about 7.7 GB. Longer or larger clips will use more memory.

## Model and license

The sample clips come from [NVIDIA/cosmos](https://github.com/NVIDIA/cosmos); see [`sample_videos/`](sample_videos/) for sources. [nvidia/Cosmos3-Edge](https://huggingface.co/nvidia/Cosmos3-Edge) is released by NVIDIA under [OpenMDW 1.1](https://openmdw.ai/license/1-1/). This is an independent demo, not an NVIDIA product. Model outputs can be wrong, so do not use them to control a real robot or vehicle without independent validation.
