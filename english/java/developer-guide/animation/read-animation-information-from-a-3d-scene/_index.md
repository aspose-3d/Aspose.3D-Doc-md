---
title: Read Animation Information from a 3D Scene
type: docs
weight: 20
url: /java/read-animation-information-from-a-3d-scene/
description: Aspose.3D for Java lets you inspect the animation data of a loaded 3D scene — the animation clips, the bind points that connect properties to curve data, and the keyframe channels.
---

# **Read Animation Information from a 3D Scene**

When a scene with animation is loaded from FBX, glTF or another supported format, Aspose.3D stores the animation data as animation clips. Each clip contains an animation node tree; each animation node holds bind points that connect an object's property to keyframe curve data, and each bind point exposes a channel per animated property component — a `Vector3` property like `Translation` usually has `X`/`Y`/`Z` channels.

## **Enumerate the Animation Channels**

This code example loads an animated scene and prints every animation channel with its keyframe count:

{{< highlight "java" >}}
// Load the 3D scene that contains animations
Scene scene = Scene.fromFile("PropertyToDocument.fbx");

// Walk over every animation clip and print the animated property channels
for (Object clipObj : scene.getAnimationClips()) {
    AnimationClip clip = (AnimationClip) clipObj;
    System.out.println("Clip: " + clip.getName());
    for (Object animObj : clip.getAnimations()) {
        AnimationNode animation = (AnimationNode) animObj;
        for (Object bpObj : animation.getBindPoints()) {
            BindPoint bindPoint = (BindPoint) bpObj;
            for (Object chObj : bindPoint.getChannels()) {
                AnimationChannel channel = (AnimationChannel) chObj;
                int keyframes = channel.getKeyframeSequence() != null
                        ? channel.getKeyframeSequence().getKeyFrames().size() : 0;
                System.out.println(bindPoint.getName() + "." + channel.getName() + ": " + keyframes + " keyframes");
            }
        }
    }
}
{{< /highlight >}}

## **Find the Animations of a Property**

Starting from version 26.4, every `Property` exposes the `getBindPoints()` collection and the `getOwner()` object, so you can find out which animation channels target a property without walking the whole clip tree:

{{< highlight "java" >}}
// Enumerate the bind points that animate the properties of an object, e.g. a node's transform
Node node = scene.getRootNode().getChildNodes().get(0);
for (Object propObj : node.getTransform().getProperties()) {
    Property property = (Property) propObj;
    for (Object bpObj : property.getBindPoints()) {
        BindPoint bindPoint = (BindPoint) bpObj;
        System.out.println("Property " + property.getName() + " is animated by bind point " + bindPoint.getName());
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
