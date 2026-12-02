---
title: Read Animation Information from a 3D Scene
type: docs
weight: 20
url: /python-net/read-animation-information-from-a-3d-scene/
description: Aspose.3D for Python via .NET lets you inspect the animation data of a loaded 3D scene — the animation clips, the bind points that connect properties to curve data, and the keyframe channels.
---

# **Read Animation Information from a 3D Scene**

When a scene with animation is loaded from FBX, glTF or another supported format, Aspose.3D stores the animation data as animation clips. Each clip contains an animation node tree; each animation node holds bind points that connect an object's property to keyframe curve data, and each bind point exposes a channel per animated property component — a `Vector3` property like `Translation` usually has `X`/`Y`/`Z` channels.

## **Enumerate the Animation Channels**

This code example loads an animated scene and prints every animation channel with its keyframe count:

{{< highlight "python" >}}
from aspose.threed import Scene

# Load the 3D scene that contains animations
scene = Scene.from_file("PropertyToDocument.fbx")

# Walk over every animation clip and print the animated property channels
for clip in scene.animation_clips:
    print("Clip: {}".format(clip.name))
    for animation in clip.animations:
        for bind_point in animation.bind_points:
            for channel in bind_point.channels:
                keyframes = len(list(channel.keyframe_sequence.key_frames)) if channel.keyframe_sequence else 0
                print("{}.{}: {} keyframes".format(bind_point.name, channel.name, keyframes))
{{< /highlight >}}

## **Find the Animations of a Property**

Starting from version 26.4, every `Property` exposes the `bind_points` collection and the `owner` object, so you can find out which animation channels target a property without walking the whole clip tree:

{{< highlight "python" >}}
# Enumerate the bind points that animate the properties of an object, e.g. a node's transform
node = scene.root_node.child_nodes[0]
for property in node.transform.properties:
    for bind_point in property.bind_points:
        print("Property {} is animated by bind point {}".format(property.name, bind_point.name))
{{< /highlight >}}

This code example produces the following output for a scene whose `cube1` node has a keyframed `Translation` property:

```
Clip: AnimClip
Translation.X: 3 keyframes
Translation.Y: 0 keyframes
Translation.Z: 3 keyframes
Property Translation is animated by bind point Translation
```
