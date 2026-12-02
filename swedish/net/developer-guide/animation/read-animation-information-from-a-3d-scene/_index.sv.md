---
title: Läsa animationsinformation från en 3D-scen
type: docs
weight: 20
url: /sv/net/read-animation-information-from-a-3d-scene/
description: "Aspose.3D for .NET låter dig inspektera animationsdata i en laddad 3D-scen — animationsklipp, bindpunkter som kopplar egenskaper till kurvdata och nyckelbildskanaler."
---

# **Läsa animationsinformation från en 3D-scen**
När en scen med animation läses in från FBX, glTF eller annat stödt format lagrar Aspose.3D animationsdata som animationsklipp. Varje klipp innehåller ett träd av animationsnoder; varje animationsnod håller bindpunkter som kopplar ett objekts egenskap till nyckelbildskurvdata, och varje bindpunkt exponerar en kanal per animerad egenskapskomponent — en `Vector3`-egenskap som `Translation` har vanligtvis kanalerna `X`/`Y`/`Z`.

# **Räkna upp animationskanaler**
Detta kodeexempel laddar en animerad scen och skriver ut varje animationskanal med dess antal nyckelbilder:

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

# **Hitta en egenskaps animationer**
Från version 26.4 exponerar varje `Property` samlingen `BindPoints` och objektet `Owner`, så att du kan ta reda på vilka animationskanaler som riktar sig till en egenskap utan att gå igenom hela klippträdet:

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

Detta kodeexempel ger följande utdata för en scen där noden `cube1` har en nyckelbilderanimerad egenskap `Translation`:

```
Clip: AnimClip
Translation.X: 3 keyframes
Translation.Y: 0 keyframes
Translation.Z: 3 keyframes
Property Translation is animated by bind point Translation
```
