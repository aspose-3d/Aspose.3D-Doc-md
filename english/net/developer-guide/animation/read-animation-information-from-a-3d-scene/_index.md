---
title: Read Animation Information from a 3D Scene
type: docs
weight: 20
url: /net/read-animation-information-from-a-3d-scene/
description: Aspose.3D for .NET lets you inspect the animation data of a loaded 3D scene — the animation clips, the bind points that connect properties to curve data, and the keyframe channels.
---

# **Read Animation Information from a 3D Scene**

When a scene with animation is loaded from FBX, glTF or another supported format, Aspose.3D stores the animation data as animation clips. Each clip contains an animation node tree; each animation node holds bind points that connect an object's property to keyframe curve data, and each bind point exposes a channel per animated property component — a `Vector3` property like `Translation` usually has `X`/`Y`/`Z` channels.

## **Enumerate the Animation Channels**

This code example loads an animated scene and prints every animation channel with its keyframe count:

{{< highlight "csharp" >}}
// Load the 3D scene that contains animations
var scene = Scene.FromFile("PropertyToDocument.fbx");

// Walk over every animation clip and print the animated property channels
foreach (var clip in scene.AnimationClips)
{
    Console.WriteLine("Clip: {0}", clip.Name);
    foreach (var animation in clip.Animations)
    {
        foreach (var bindPoint in animation.BindPoints)
        {
            foreach (var channel in bindPoint.Channels)
            {
                var keyframes = channel.KeyframeSequence != null ? channel.KeyframeSequence.KeyFrames.Count : 0;
                Console.WriteLine("{0}.{1}: {2} keyframes", bindPoint.Name, channel.Name, keyframes);
            }
        }
    }
}
{{< /highlight >}}

## **Find the Animations of a Property**

Starting from version 26.4, every `Property` exposes the `BindPoints` collection and the `Owner` object, so you can find out which animation channels target a property without walking the whole clip tree:

{{< highlight "csharp" >}}
var scene = Scene.FromFile("PropertyToDocument.fbx");
// Enumerate the bind points that animate the properties of an object, e.g. a node's transform
var node = scene.RootNode.ChildNodes[0];
foreach (var property in node.Transform.Properties)
{
    foreach (var bindPoint in property.BindPoints)
    {
        Console.WriteLine("Property {0} is animated by bind point {1}", property.Name, bindPoint.Name);
    }
}
{{< /highlight >}}

This code example produces the following output for a scene whose `cube1` node has a keyframed `Translation` property:

```
Clip: AnimClip
Translation.X: 3 keyframes
Translation.Y: 0 keyframes
Translation.Z: 3 keyframes
Property Translation is animated by bind point Translation
```
