---
title: Leggere le informazioni di animazione da una scena 3D
type: docs
weight: 20
url: /it/net/read-animation-information-from-a-3d-scene/
description: "Aspose.3D for .NET consente di ispezionare i dati di animazione di una scena 3D caricata — i clip di animazione, i bind point che collegano le proprietà ai dati delle curve e i canali dei keyframe."
---

# **Leggere le informazioni di animazione da una scena 3D**
Quando una scena con animazione viene caricata da FBX, glTF o un altro formato supportato, Aspose.3D memorizza i dati di animazione come clip di animazione. Ogni clip contiene un albero di nodi di animazione; ogni nodo di animazione contiene bind point che collegano la proprietà di un oggetto ai dati delle curve dei keyframe, e ogni bind point espone un canale per ogni componente della proprietà animata: una proprietà `Vector3` come `Translation` ha normalmente i canali `X`/`Y`/`Z`.

# **Enumerare i canali di animazione**
Questo esempio di codice carica una scena animata e stampa ogni canale di animazione con il suo numero di keyframe:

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

# **Trovare le animazioni di una proprietà**
A partire dalla versione 26.4, ogni `Property` espone la collezione `BindPoints` e l'oggetto `Owner`, così è possibile scoprire quali canali di animazione puntano a una proprietà senza attraversare l'intero albero dei clip:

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

Questo esempio di codice produce il seguente output per una scena il cui nodo `cube1` ha una proprietà `Translation` animata con keyframe:

```
Clip: AnimClip
Translation.X: 3 keyframes
Translation.Y: 0 keyframes
Translation.Z: 3 keyframes
Property Translation is animated by bind point Translation
```
