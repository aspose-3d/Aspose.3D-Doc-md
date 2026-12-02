---
title: Lire les informations d'animation d'une scène 3D
type: docs
weight: 20
url: /fr/net/read-animation-information-from-a-3d-scene/
description: "Aspose.3D for .NET permet d'inspecter les données d'animation d'une scène 3D chargée — les clips d'animation, les points de liaison reliant les propriétés aux données de courbes et les canaux d'images clés."
---

# **Lire les informations d'animation d'une scène 3D**
Lorsqu'une scène avec animation est chargée depuis FBX, glTF ou un autre format pris en charge, Aspose.3D stocke les données d'animation sous forme de clips d'animation. Chaque clip contient un arbre de nœuds d'animation ; chaque nœud d'animation contient des points de liaison reliant la propriété d'un objet aux données de courbes d'images clés, et chaque point de liaison expose un canal par composante de la propriété animée — une propriété `Vector3` comme `Translation` possède généralement des canaux `X`/`Y`/`Z`.

# **Énumérer les canaux d'animation**
Cet exemple de code charge une scène animée et affiche chaque canal d'animation avec son nombre d'images clés :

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

# **Trouver les animations d'une propriété**
À partir de la version 26.4, chaque `Property` expose la collection `BindPoints` et l'objet `Owner`, ce qui permet de savoir quels canaux d'animation ciblent une propriété sans parcourir tout l'arbre des clips :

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

Cet exemple de code produit la sortie suivante pour une scène dont le nœud `cube1` possède une propriété `Translation` animée par images clés :

```
Clip: AnimClip
Translation.X: 3 keyframes
Translation.Y: 0 keyframes
Translation.Z: 3 keyframes
Property Translation is animated by bind point Translation
```
