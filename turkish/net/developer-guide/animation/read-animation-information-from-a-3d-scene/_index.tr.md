---
title: Bir 3D sahnesinden animasyon bilgisi okumak
type: docs
weight: 20
url: /tr/net/read-animation-information-from-a-3d-scene/
description: "Aspose.3D for .NET, yüklenen bir 3D sahnesinin animasyon verilerini incelemenizi sağlar — animasyon klipleri, özellikleri eğri verilerine bağlayan bağlama noktaları ve anahtar kare kanalları."
---

# **Bir 3D sahnesinden animasyon bilgisi okumak**
Animasyonlu bir sahne FBX, glTF veya desteklenen başka bir formattan yüklendiğinde Aspose.3D animasyon verilerini animasyon klipleri olarak saklar. Her klip bir animasyon düğüm ağacı içerir; her animasyon düğümü bir nesnenin özelliğini anahtar kare eğri verilerine bağlayan bağlama noktalarını tutar ve her bağlama noktası animasyonlu özelliğin her bileşeni için bir kanal sunar — `Translation` gibi bir `Vector3` özelliği genellikle `X`/`Y`/`Z` kanallarına sahiptir.

# **Animasyon kanallarını numaralandırmak**
Bu kod örneği animasyonlu bir sahneyi yükler ve her animasyon kanalını anahtar kare sayısıyla yazdırır:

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

# **Bir özelliğin animasyonlarını bulmak**
26.4 sürümünden itibaren her `Property`, `BindPoints` koleksiyonunu ve `Owner` nesnesini sunar; böylece tüm klip ağacını dolaşmadan hangi animasyon kanallarının bir özelliği hedeflediğini öğrenebilirsiniz:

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

Bu kod örneği, `cube1` düğümü anahtar karelerle animasyonlu bir `Translation` özelliğine sahip olan sahne için aşağıdaki çıktıyı üretir:

```
Clip: AnimClip
Translation.X: 3 keyframes
Translation.Y: 0 keyframes
Translation.Z: 3 keyframes
Property Translation is animated by bind point Translation
```
