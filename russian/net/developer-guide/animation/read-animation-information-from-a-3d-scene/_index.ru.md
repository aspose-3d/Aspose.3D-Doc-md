---
title: Чтение информации об анимации из 3D-сцены
type: docs
weight: 20
url: /ru/net/read-animation-information-from-a-3d-scene/
description: "Aspose.3D for .NET позволяет изучать данные анимации загруженной 3D-сцены — клипы анимации, точки привязки, соединяющие свойства с данными кривых, и каналы ключевых кадров."
---

# **Чтение информации об анимации из 3D-сцены**
Когда сцена с анимацией загружается из FBX, glTF или другого поддерживаемого формата, Aspose.3D хранит данные анимации в виде клипов анимации. Каждый клип содержит дерево узлов анимации; каждый узел анимации содержит точки привязки (bind points), соединяющие свойство объекта с данными кривых ключевых кадров, и каждая точка привязки предоставляет канал для каждого компонента анимируемого свойства — свойство `Vector3` вроде `Translation` обычно имеет каналы `X`/`Y`/`Z`.

# **Перечисление каналов анимации**
Этот пример кода загружает сцену с анимацией и выводит каждый канал анимации с количеством ключевых кадров:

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

# **Поиск анимаций свойства**
Начиная с версии 26.4 каждое свойство `Property` предоставляет коллекцию `BindPoints` и объект `Owner`, так что можно узнать, какие каналы анимации воздействуют на свойство, не обходя всё дерево клипов:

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

Этот пример кода даёт следующий вывод для сцены, в которой узел `cube1` имеет анимированное по ключевым кадрам свойство `Translation`:

```
Clip: AnimClip
Translation.X: 3 keyframes
Translation.Y: 0 keyframes
Translation.Z: 3 keyframes
Property Translation is animated by bind point Translation
```
