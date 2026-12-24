# MiniMax H3 Realistic Faces + Dialogue Lock (ComfyUI)

Make long AI films in ComfyUI with MiniMax H3, with real skin on every character and dialogue that says your exact ElevenLabs line.

This is my [RefPacks + OBVPM timeline workflow](https://github.com/TheBeast-Spec/minimax-h3-refpacks-obvpm-comfyui) with two upgrades:

1. **Realism LoRA.** fal's [MiniMax-H3 Realism People LoRA](https://huggingface.co/fal/MiniMax-H3-Realism-People-LoRA) removes the smooth, plastic "AI skin" look. It adds pores and texture, and the upscale keeps them.
2. **Dialogue lock.** Load a line you made in ElevenLabs, and H3 builds the mouth movement around your audio instead of inventing a voice. Extends carry on from where the last clip ended.

Video walkthrough: [Noncoder on YouTube](https://www.youtube.com/@noncoderr).

## Download

[MiniMax_H3_Realism_Dialogue_Timeline.json](workflows/MiniMax_H3_Realism_Dialogue_Timeline.json): open it, click **Download raw file**, then drag it onto the ComfyUI canvas.

## Quick start

1. Install the [dependencies](#dependencies) and the [models](#models), then restart ComfyUI.
2. **Make at least one RefPack first** (group **0**, below). The workflow can't run until a pack exists.
3. **Dialogue:** load your line in **Dialogue • ElevenLabs line**. No set line for this clip? Select the **Dialogue · ElevenLabs audio lock** group and press **Ctrl+B** to bypass it. Then H3 makes its own sound.
4. Press **R** to refresh, pick a pack in **Pack 1** (group **1**), write a prompt in group **2**, and press **Run**. Slots 2 to 8 are off until you [turn them on](#1--characters-pick-your-refpacks).
5. Review the clip in the timeline (group **3**). Keep it with **Add to timeline**, then click the clip's pin and choose **Extend new** for the next scene. Each new clip carries motion from the last one.
6. When the film is done, upscale the whole timeline (group **5**).

## Upgrade 1 · Realism LoRA

- **Where it is:** open the **H3 Model Optimization** node in group **4** (double-click it). The node is **Realism LoRA (Ctrl+B = off)**, just before the sigma shift.
- **Why it sits there:** it then runs in both the generate engine and the upscale engine, so the skin detail survives the upscale.
- **Strength:** `0.75` to start. Drop to `0.5`–`0.6` if the skin looks overdone. Don't go above `0.8`.
- **Use it for:** people, especially close-ups.
- **Don't use it for:** anime (it pushes faces toward photo skin) or shots with no people. It's trained on human faces.
- **Turn it off:** select the node and press **Ctrl+B** (it turns purple).
- **Don't load it twice.** The **H3 Content LoRAs** node can hold LoRAs too. Use one place or the other.
- **Download:** [`h3-realism-people-t2v-i2v-r2v.safetensors`](https://huggingface.co/fal/MiniMax-H3-Realism-People-LoRA). Put it directly in `models/loras`, not in a subfolder.

**How to see what it does:** run one seed with the LoRA off and then on. The difference shows most on a close-up with no character RefPack. When a RefPack's photos are strong, they already carry a lot of the realism, so the gap is smaller.

## Upgrade 2 · Dialogue lock (ElevenLabs)

The group **Dialogue · ElevenLabs audio lock** uses the **H3 Song Lock** node with a dialogue track in place of a song:

| Node | Job |
|---|---|
| **Dialogue • ElevenLabs line** (Load Audio) | your line as a WAV |
| **H3 Song Lock • Dialogue** | locks that audio into the take |
| **Dialogue lock report** | says where the take landed in the audio |

**How to use it:**

1. Make the line in ElevenLabs and export a WAV. One file can hold a whole scene's dialogue.
2. Load it into **Dialogue • ElevenLabs line**.
3. **First take:** leave `unpinned_at_seconds` at `0`, so the take starts at 0:00 of the WAV. If a fresh take should start later in the file, set the second it starts at.
4. **Extends** carry on by themselves. The lock matches the held overlap against the audio, so the next take picks up where the last one ended.
5. Put the **exact line** in the prompt. Set the take's length to the line's length plus about 1 s of closed mouth, so H3 doesn't make up extra speech.
6. Run, then read the report. An extend should say **"matched … error 0.00000"**. A first take should say **"unpinned take, set to start at 0:00"**.

**To turn it off:** set `enabled` to false, or bypass the whole group with **Ctrl+B**. Either way, the Load Audio node still needs a valid file unless you bypass the group.

## 0 · New character: make a RefPack

1. Load two photos of the same subject: one full body and one close-up. The same image shape works best.
2. Type a **Character name**.
3. Turn **Save new characters** on.
4. Click the **Save character** node, then press ▶ in the bar above it to run just that part.
5. Turn **Save new characters** off again.

Packs save to `models/refpacks/`. A name that already exists isn't overwritten.

**Voice pack:** add a clean clip of one speaker (no music, 10–30 s), type a **Voice name**, and run **Save voice** the same way. A voice pack gives H3 the sound of a voice. The dialogue lock gives it the exact words.

## 1 · Characters: pick your RefPacks

There are 8 slots. Slot 1 is on. Slots 2 to 8 start bypassed (purple). To use one:

1. Select its **Pack** and **Role** nodes together and press **Ctrl+B**.
2. Pick a pack and set its **role**.

Don't leave a slot switched on with no pack picked, because ComfyUI won't make the video. Once a slot has a pack, you can use its **enabled** toggle to turn it on and off.

| Role | Use it for |
|---|---|
| `character` | a person or creature |
| `item` | a prop, vehicle or object |
| `outfit` | clothing |
| `location` | a place you want to look the same every time |
| `audio` | a voice pack, so that character speaks in it |
| `motion` | a video reference |

Each role is numbered in slot order: the first enabled character is `<Character 1>`, the next is `<Character 2>`, the first location is `<Location 1>`, and so on. After a run, the **Picture map** shows every tag and the pack behind it. Turn off the slots a scene doesn't need.

If ComfyUI marks **Voice clip**, **Photo 1** or **Photo 2** in group **0** red when you press **Run**, ignore it. Those are only needed for saving a new character or voice, and the video still generates.

## 2 · Prompt & Seed

Write the scene: who is in it, what happens, the camera, and the exact line. Refer to your packs by their tags. For example: *"`<Character 1>` sits in `<Location 1>`, turns to her partner and says: 'We need to talk about the case.'"* Set the seed to **increment** to get a new take on every run.

The default size is **0.7 megapixels**, which is good for drafting. Upscale at the end.

## 5 · Upscale the finished film

Select any clip in the timeline and click **Upscale**. It upscales every clip and joins them into one film. Set the final size in **H3 Upscale Options** (`upscale_to_megapixels`, default 2). On 16 GB, about 2–3 megapixels is safe.

## Engine presets

- **Generate:** `lightx2v`. 8 steps with the lightx2v turbo LoRA [`minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors`](https://huggingface.co/lightx2v/Minimax-h3-Turbo/blob/main/minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors). Put it directly in `models/loras`.
- **Upscale:** `vanilla 10 steps refine`. 10 steps without a turbo LoRA.
- Both run sigma shift **12/3**, the settings my demo clips were made with.
- To run without the turbo LoRA, switch the generate preset to `vanilla` (20 steps).

## Dependencies

Install through ComfyUI Manager unless a link says otherwise. These are the versions the workflow was built on:

- ComfyUI **0.48.2** (MiniMax H3 support and nested subgraphs)
- [H3 Song Lock](https://github.com/TheBeast-Spec/minimax-h3-song-lock-comfyui): `git clone` it into `custom_nodes` (the dialogue lock)
- [ComfyUI-RefPacks](https://github.com/BExplains/ComfyUI-RefPacks) **1.2.0** and [ComfyUI-MiniMax-H3-RefPacks](https://github.com/BExplains/ComfyUI-MiniMax-H3-RefPacks) **1.1.2**
- [comfyui-obvpm](https://github.com/chanon/comfyui-obvpm) **0.2.17**
- [comfyui-obvpm-timeline](https://github.com/chanon/comfyui-obvpm-timeline) **0.1.4**
- [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes) **1.5.0**
- [rgthree-comfy](https://github.com/rgthree/rgthree-comfy)
- [ComfyUI-MiniMax-H3-Turbo](https://github.com/Larryvrh/ComfyUI-MiniMax-H3-Turbo) **1.2.3** (optional `larryvrh` preset)
- [ComfyUI-Spectrum-MiniMax-H3](https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3) **0.2.28** (optional speed-up, off by default)
- [Comfyui_Minimax_h3_latent_Upscaler](https://github.com/LBH-123-AI/Comfyui_Minimax_h3_latent_Upscaler)

The optional packs still need to be installed so the whole graph opens.

## Models

| Purpose | File |
|---|---|
| Diffusion model | `minimax_h3_ref2va_pruned_int8_convrot.safetensors` |
| Text/vision encoder | `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` |
| Generation video VAE | `minimax_h3_video_vae_int8_convrot.safetensors` |
| Upscale video VAE | `minimax_h3_video_vae_fp16.safetensors` |
| Audio VAE | `minimax_h3_audio_vae_fp32.safetensors` |
| Live preview | `taeh3.safetensors` |
| Latent upscaler | `minimax_h3_latent_upscaler_3d_conv_v1_fp16.safetensors` |
| Turbo LoRA (`lightx2v` preset) | `minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors` |
| **Realism LoRA** | `h3-realism-people-t2v-i2v-r2v.safetensors` ([fal](https://huggingface.co/fal/MiniMax-H3-Realism-People-LoRA)) |

Most files are in [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3). If you have a different version of a file, select it in its loader.

## Privacy and testing

The JSON was rebuilt from an allowlist: prompts, file names, pack selections, audio, project folders, timeline state, previews and session metadata were removed, and model paths were cut to plain file names. No images, RefPacks, voices, audio, videos or model weights are included. The cleaned graph was checked node for node against the original. It opens on ComfyUI 0.49.3 with no missing nodes, and its inputs were checked against ComfyUI's rules with one, two and three packs, both with a dialogue line loaded and with the dialogue group bypassed. It has not been run as a fresh generation after cleaning.

## Credits

- Realism People LoRA: [fal](https://huggingface.co/fal/MiniMax-H3-Realism-People-LoRA). Not included here. Check its model card for the license terms.
- RefPacks: [B Explains Everything](https://github.com/BExplains) ([ComfyUI-RefPacks](https://github.com/BExplains/ComfyUI-RefPacks), [ComfyUI-MiniMax-H3-RefPacks](https://github.com/BExplains/ComfyUI-MiniMax-H3-RefPacks), MIT).
- Original OBVPM timeline: ChanonDevs ([OBVPM 007 video](https://youtu.be/k5GF5cu72ps), [comfyui-obvpm-timeline](https://github.com/chanon/comfyui-obvpm-timeline)).
- Models: [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3). Turbo LoRA: [lightx2v/Minimax-h3-Turbo](https://huggingface.co/lightx2v/Minimax-h3-Turbo).

## License

The workflow is an adaptation of the OBVPM timeline and is distributed under GPL-3.0, the upstream license. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [licenses/OBVPM-GPL-3.0.txt](licenses/OBVPM-GPL-3.0.txt). This repository contains a workflow file only: no custom-node code or model weights. Those keep their own licenses.
