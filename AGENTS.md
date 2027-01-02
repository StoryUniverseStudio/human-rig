# Human rig: notes for AI agents

A skeleton for the Human body, with fingers, toes and joints that follow any age, height and build. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Human rig.blend` | The skeleton, its two helper meshes and seven node groups |
| `asset.json` | The version, every setting with its limits, and what it needs |

## Use it from Python

The shared compiler sets it up from a recipe, with the constraints that move each bone to its joint. This does it by hand for a body of the starting shape only. Run it from the repository folder. `human-body` has to be beside it.

```python
import bpy

def load(path, *names):   # links node groups, objects or materials by name
    with bpy.data.libraries.load(path, link=True, relative=False) as (src, dst):
        for kind, name in names: setattr(dst, kind, [name])
    return [getattr(dst, kind)[0] for kind, name in names]

def put(obj, group, **settings):   # adds the group as a modifier and changes settings
    mod = obj.modifiers.new(group.name, "NODES"); mod.node_group = group
    ids = {s.name: s.identifier for s in group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
    for name, value in settings.items(): getattr(mod.properties.inputs, ids[name.replace("_", " ")]).value = value
    return mod

def add(name, data): obj = bpy.data.objects.new(name, data); bpy.context.scene.collection.objects.link(obj); return obj

group, model = load("../human-body/Human body.blend", ("node_groups", "Human body"), ("objects", "Human body"))
part = {}
for kind, names in (("objects", ("Human rig", "Human rig joints", "Human rig motion")), ("node_groups", ("Body joints", "Body shape", "Body motion", "Follow the body"))):
    for name in names: part[name], = load("Human rig.blend", (kind, name))
rig = add("Rig", part["Human rig"].data)
plain = add("Fitting mesh", model.data); put(plain, group, Fitting_mesh=True); plain.hide_viewport = plain.hide_render = True
joints = add("Joints", part["Human rig joints"].data); put(joints, part["Body joints"], Body=plain); joints.hide_viewport = joints.hide_render = True
motion = add("Motion", part["Human rig motion"].data); put(motion, part["Body shape"], Body=plain); put(motion, part["Body motion"], Joints=joints, Rig=rig, On_the_floor=1.0); motion.hide_viewport = motion.hide_render = True
body = add("Body", model.data); put(body, group); put(body, part["Follow the body"], Motion=motion, Skin=True)
bpy.context.view_layer.update()   # a new skeleton can only be posed after this
rig.pose.bones["forearm.L"].rotation_mode = "YXZ"; rig.pose.bones["forearm.L"].rotation_euler.x = 1.2
```

## What to rely on

- **Bones** are in metres with the front facing -Y, like Human body. Left bones end in `.L` and right ones in `.R`. The right side mirrors the left, so the same turn has the opposite sign on Y and Z.
- **Angles are in the order YXZ:** Y turns along the bone, X bends the joint, Z swings it sideways.
- **`toes.L` and `toes.R`** curl a whole row. The twist and `shoulder half` bones only copy others, so don't pose them.
- **Body motion and Body joints find bones and points by number.** Never reorder them.
- **Follow the body:** use Skin for the body itself, Strands for hair that grew on the unbent body, and Head only for eyes, teeth, tongue, brows and lashes. With none of them it's for clothes.
- **Fit things to the unbent body,** then add Follow the body. Something fitted to the bent body is already in place, and would bend twice.
- **On the floor** moves the skin and everything that follows it, but not the bones. To bring the bones along, use two skeletons, as Human figure does. Give Body motion a hidden one that isn't moved, and it stores the distance in `floor`. Then move the real skeleton by that, and leave On the floor at 0 where the skin follows it. With only one skeleton, Blender finds a loop.
- **Raise by the sole** adds to `floor` only. Put it after Body motion on the motion piece, and multiply its Sole height by the same number as On the floor.
- **Room for cloth** goes last on a hidden copy of the bent body that hands rest on, never on the skin itself. It reads `rest` and moves only the legs.
- **It writes** `bent w`, `bent v` and `bent shift` on the skin. [Loose hair](https://github.com/StoryUniverseStudio/loose-hair) and [Tied hair](https://github.com/StoryUniverseStudio/tied-hair) read them, so that hair hangs down when the head tilts.

## Change it

The script is `human-rig/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring) and the joints and weights are worked out in `human/skeleton.py`, and `human/README.md` there says what it needs. Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Keep setting, attribute and material names the same, because [Human figure](https://github.com/StoryUniverseStudio/human-figure) depends on them.
