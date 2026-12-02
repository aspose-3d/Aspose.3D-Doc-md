---
title: قراءة معلومات الحركة من مشهد ثلاثي الأبعاد
type: docs
weight: 20
url: /ar/net/read-animation-information-from-a-3d-scene/
description: "يتيح Aspose.3D for .NET فحص بيانات الحركة لمشهد ثلاثي الأبعاد محمَّل — مقاطع الحركة ونقاط الربط التي تصل الخصائص ببيانات المنحنيات وقنوات الإطارات المفتاحية."
---

# **قراءة معلومات الحركة من مشهد ثلاثي الأبعاد**
عند تحميل مشهد يحتوي على حركة من FBX أو glTF أو أي صيغة مدعومة أخرى، يخزن Aspose.3D بيانات الحركة كمقاطع حركة. كل مقطع يحتوي على شجرة عقد حركة؛ وكل عقدة حركة تحتوي على نقاط ربط تصل خاصية الكائن ببيانات منحنيات الإطارات المفتاحية، وتكشف كل نقطة ربط قناة لكل مكوّن من مكونات الخاصية المتحركة — الخاصية `Vector3` مثل `Translation` لديها عادة قنوات `X`/`Y`/`Z`.

# **تعداد قنوات الحركة**
يفحص مثال الكود التالي مشهدًا متحركًا ويطبع كل قناة حركة مع عدد إطاراتها المفتاحية:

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

# **إيجاد حركات خاصية ما**
بدءًا من الإصدار 26.4، تكشف كل `Property` المجموعة `BindPoints` والكائن `Owner`، بحيث يمكنك معرفة قنوات الحركة التي تستهدف خاصية ما دون المرور عبر شجرة المقاطع بالكامل:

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

ينتج مثال الكود هذا المخرجات التالية لمشهد تكون فيه عقدة `cube1` ذات خاصية `Translation` متحركة بالإطارات المفتاحية:

```
Clip: AnimClip
Translation.X: 3 keyframes
Translation.Y: 0 keyframes
Translation.Z: 3 keyframes
Property Translation is animated by bind point Translation
```
