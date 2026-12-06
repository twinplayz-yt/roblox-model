# /roblox-model

Turn **a picture of a creature** and **one sentence** into a 3D model built in Blender, ready for Roblox.

```
/roblox-model A black fire bull with glowing flame horn tips and a gold nose ring.
```
(attach your reference image)

Claude reads the image, picks a style (faceted low-poly or blocky voxel), builds the model in Blender, renders it, compares it with your picture and fixes it until it matches. With Roblox export turned on, you also get an FBX file that's ready for Roblox.

---

## Install

### Option 1: Claude Code (two commands)
Run these inside Claude Code:
```
/plugin marketplace add twinplayz-yt/roblox-model
/plugin install roblox-model@roblox-model
```
Then type `/roblox-model` followed by your creature sentence, and attach your image.

### Option 2: Claude app (desktop or claude.ai)
1. Download **[`roblox-model.skill`](https://github.com/twinplayz-yt/roblox-model/raw/main/roblox-model.skill)** (it's also at the top of this repo).
2. Upload it in the Skills section of Claude's settings.
3. In a new chat, attach your image and type `/roblox-model` followed by your sentence.

> Skills have to be enabled for your account. On Team and Enterprise plans, an admin may need to allow them.

---

## What you need
- **Blender** (free, from blender.org).
- **A reference image** of your creature. Images that show the front and side views work best.
- **Optional: a Blender connection for Claude.** With one, Claude builds the model directly in Blender. Without one, you get a single script: open Blender, go to the **Scripting** tab, paste the script, and press **Run**.

## How to use it
1. Write one sentence describing your creature.
2. Attach the reference image. **The image is what Claude follows.** The sentence is a label.
3. Optional: attach a few example images of the finish you like.
4. For a Roblox file, add *"also do the Roblox export"*.

## What you get
- Short notes: the style Claude picked, the proportions, the part list and the colors
- Final renders from the angle of your image, from the side, and from the back
- A `.blend` file, or a script you can run in Blender
- Optional: an FBX with a baked texture that imports into Roblox Studio (Scale Unit = Studs)

## Tips
- Use a clean image on a plain background.
- If something is off, tell Claude what to fix. For example: *"legs are too short, make the horns curve more"*. The model is built from a single script, so fixes are quick.

## License
MIT
