---
title: Animationsinformationen aus einer 3D-Szene lesen
type: docs
weight: 20
url: /de/net/read-animation-information-from-a-3d-scene/
description: "Aspose.3D for .NET ermöglicht die Inspektion der Animationsdaten einer geladenen 3D-Szene — Animationsclips, Bindepunkte, die Eigenschaften mit Kurvendaten verbinden, und Keyframe-Kanäle."
---

# **Animationsinformationen aus einer 3D-Szene lesen**
Wenn eine Szene mit Animation aus FBX, glTF oder einem anderen unterstützten Format geladen wird, speichert Aspose.3D die Animationsdaten als Animationsclips. Jeder Clip enthält einen Animationsknotenbaum; jeder Animationsknoten enthält Bindepunkte, die die Eigenschaft eines Objekts mit Keyframe-Kurvendaten verbinden, und jeder Bindepunkt legt einen Kanal pro animierter Eigenschaftskomponente offen — eine `Vector3`-Eigenschaft wie `Translation` hat üblicherweise die Kanäle `X`/`Y`/`Z`.

# **Animierte Kanäle aufzählen**
Dieses Codebeispiel lädt eine animierte Szene und gibt jeden Animationskanal mit seiner Keyframe-Anzahl aus:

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

# **Animationen einer Eigenschaft finden**
Ab Version 26.4 stellt jede `Property` die Sammlung `BindPoints` und das Objekt `Owner` bereit, sodass Sie herausfinden können, welche Animationskanäle eine Eigenschaft anvisieren, ohne den gesamten Clipbaum zu durchlaufen:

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

Dieses Codebeispiel erzeugt die folgende Ausgabe für eine Szene, deren Knoten `cube1` eine per Keyframe animierte Eigenschaft `Translation` besitzt:

```
Clip: AnimClip
Translation.X: 3 keyframes
Translation.Y: 0 keyframes
Translation.Z: 3 keyframes
Property Translation is animated by bind point Translation
```
