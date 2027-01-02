# Human rig

A skeleton for the Human body, with fingers, toes and joints that follow any age, height and build.

![A walking figure, a figure reaching up and a gripping hand, with the bones showing through](images/preview.jpg)

- **100 bones:** three joints in every finger and thumb, palm bones, every toe, and helpers that share the twist of arms and thighs
- **Fits everyone:** each joint is found in the body as it's shaped now, from birth to 100
- **Bent limbs keep their thickness,** and everything on the body moves with the skin
- **CC0:** free for anything, with no credit needed

## How to use it

**For a person you can pose, use [Human figure](https://github.com/StoryUniverseStudio/human-figure).** It has the controls, joint limits and ready poses. This repository only has what's inside: the skeleton, and the node groups that bend the skin and carry eyes, teeth and hair along.

To give a skeleton to an assembly of your own, list it under `rigs` in its [recipe](https://github.com/StoryUniverseStudio/asset-format/blob/main/RECIPES.md). `Human figure.json` is the example.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested.

## What's inside

| Thing | What it's for |
|---|---|
| Human rig | The skeleton. Local X is the axis each joint bends round |
| Human rig joints, with **Body joints** | One point for each bone, where that joint is in the body |
| Human rig motion, with **Body shape** and **Body motion** | The fitting mesh, where each point knows how it will move |
| **Follow the body** | Added last to any piece. It moves with the skin nearest to it |
| **Raise by the sole** | Goes after Body motion, and raises the figure until the lowest corner of its soles is on the floor |
| **Room for cloth** | Thickens the legs slightly, so that hands rest on trousers and not in them |
| **Same shape** | Repeats another piece, so that the body can be used bent and unbent |

## Limits

- It only fits [Human body](https://github.com/StoryUniverseStudio/human-body) and its [fitting mesh](https://github.com/StoryUniverseStudio/human-body#fitting-mesh).
- Skin that meets itself, as inside a bent elbow, isn't pushed apart.
- There are no foot or hand targets. You turn each joint.
- The face has no bones. It has its own settings.
- A baby's toes overlap their neighbours by up to about 1 mm.

## Where it comes from

The joints and skin weights started from MakeHuman's CC0 files, joined into fewer bones. The joints, hinges and weights of the fingers, thumbs and toes are our own. Finger bone lengths follow [Buryanov and Kotiuk, 2010](https://scielo.cl/pdf/ijmorphol/v28n3/art15.pdf). Toe joints are our own estimate from the length of the foot.

No credit is required, but they deserve it:

- [MakeHuman base mesh, joints and skin weights](https://github.com/makehumancommunity/makehuman), by Data Collection AB, Joel Palmius and Jonas Hauquier, with original work by Manuel Bastioni, released under CC0. See [MakeHuman's licence](https://github.com/makehumancommunity/makehuman/blob/master/LICENSE.md).

This isn't made or endorsed by the MakeHuman project.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Python that makes the file, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.
- **What isn't from this process:** the MakeHuman work credited above.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.2.1:** Raise by the sole finds the lowest corner of the soles in any pose, so shoes stand on the floor in walking and kneeling. Bare feet are the same
- **1.2.0:** adds Raise by the sole and Room for cloth, for people who wear clothes. Everything else is the same
- **1.1.0:** Body motion also stores how far the floor is, so a skeleton can come down with the body
- **1.0.0:** first version
