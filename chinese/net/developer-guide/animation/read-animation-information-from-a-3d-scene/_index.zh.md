---
title: 从 3D 场景读取动画信息
type: docs
weight: 20
url: /zh/net/read-animation-information-from-a-3d-scene/
description: "Aspose.3D for .NET 允许您检查加载的 3D 场景的动画数据——动画剪辑、将属性连接到曲线数据的绑定点以及关键帧通道。"
---

# **从 3D 场景读取动画信息**
当从 FBX、glTF 或其他受支持的格式加载带有动画的场景时，Aspose.3D 将动画数据存储为动画剪辑。每个剪辑包含一个动画节点树；每个动画节点持有将对象属性连接到关键帧曲线数据的绑定点，每个绑定点为每个动画属性分量公开一个通道——像 `Translation` 这样的 `Vector3` 属性通常有 `X`/`Y`/`Z` 三个通道。

# **枚举动画通道**
此代码示例加载一个带动画的场景并打印每个动画通道及其关键帧数量：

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

# **查找属性的动画**
从 26.4 版本开始，每个 `Property` 都公开 `BindPoints` 集合和 `Owner` 对象，因此您可以无需遍历整个剪辑树就能找出哪些动画通道以某属性为目标：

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

此代码示例对于 `cube1` 节点具有关键帧 `Translation` 属性的场景产生以下输出：

```
Clip: AnimClip
Translation.X: 3 keyframes
Translation.Y: 0 keyframes
Translation.Z: 3 keyframes
Property Translation is animated by bind point Translation
```
