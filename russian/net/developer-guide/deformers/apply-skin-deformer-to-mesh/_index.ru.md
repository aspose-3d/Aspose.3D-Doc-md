---
title: Применение скин-деформера к мешу
type: docs
weight: 10
url: /ru/net/apply-skin-deformer-to-mesh/
description: "Aspose.3D for .NET позволяет привязать меш к скелету с помощью SkinDeformer — каждая кость управляет подмножеством контрольных точек меша через весовые коэффициенты, обеспечивая скелетную анимацию."
---

# **Применение скин-деформера к мешу**
Скелетная анимация работает за счёт присоединения меша к скелету: `SkinDeformer` связывает контрольные точки меша с одной или несколькими костями, и перемещение узлов костей смещает те части меша, на которые они влияют.

Каждая кость `Bone` в деформере связана с узлом `Node` сцены — узлом кости — через свойство `Node`. Каждая контрольная точка геометрии может быть привязана более чем к одной кости; весовые коэффициенты определяют, насколько сильно каждая кость влияет на эту точку.

# **Создание скиннированного меша**
Этот пример кода создаёт длинный меш-параллелепипед, строит скелет из двух костей и привязывает нижнюю половину меша к первой кости, а верхнюю — ко второй:

{{< highlight "csharp" >}}
using Aspose.ThreeD.Deformers;
// Create a scene with a tall box mesh
var scene = new Scene();
var mesh = new Box(1, 8, 1).ToMesh();

// Skeleton: bone1 at the root, bone2 as its child
var bone1Node = scene.RootNode.CreateChildNode("bone1");
var bone2Node = bone1Node.CreateChildNode("bone2");

// Create the skin deformer, each bone is linked to a skeleton node
var skin = new SkinDeformer("skin");
var bone1 = new Bone("bone1");
bone1.Node = bone1Node;
var bone2 = new Bone("bone2");
bone2.Node = bone2Node;
skin.Bones.Add(bone1);
skin.Bones.Add(bone2);

// Blend weights per control point: lower half follows bone1, upper half follows bone2
for (int i = 0; i < mesh.ControlPoints.Count; i++)
{
    var cp = mesh.ControlPoints[i];
    double weight = cp.Y >= 0 ? 1.0 : 0.0;
    bone1.SetWeight(i, 1.0 - weight);
    bone2.SetWeight(i, weight);
}

// Attach the deformer to the mesh and add the mesh to the scene
mesh.Deformers.Add(skin);
scene.RootNode.CreateChildNode("skinned-box", mesh);

// Save to FBX, the skin and its bones are written as deformer clusters
scene.Save("skinned.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

# **Анимирование костей**
Кости — обычные узлы сцены, поэтому их можно анимировать покадрово, как любой другой узел — анимация трансформации узла кости деформирует скиннированный меш, см. [добавление свойства анимации и настройка целевой камеры в 3D-документе](/3d/ru/net/add-animation-property-and-setup-target-camera-in-3d-document/).

# **Замечания о файловых форматах**
Скиннинг корректно сохраняется через FBX, где каждая кость записывается как кластер деформера.

{% alert color="primary" %}

Экспортёр glTF 2.0 в настоящее время не записывает скиннинг — сцена со `SkinDeformer`, сохранённая в glTF 2.0, сохраняет только геометрию, без предупреждения. Если нужен скелет в glTF, экспортируйте в FBX и преобразуйте внешним инструментом.

{% /alert %}
