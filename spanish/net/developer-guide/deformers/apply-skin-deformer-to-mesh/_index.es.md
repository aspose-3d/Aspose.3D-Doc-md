---
title: Aplicar un deformador de piel a una malla
type: docs
weight: 10
url: /es/net/apply-skin-deformer-to-mesh/
description: "Aspose.3D for .NET permite enlazar una malla a un esqueleto con un SkinDeformer: cada hueso controla un subconjunto de los puntos de control de la malla mediante pesos de mezcla, lo que habilita la animación esquelética."
---

# **Aplicar un deformador de piel a una malla**
La animación esquelética funciona adjuntando una malla a un esqueleto: un `SkinDeformer` vincula los puntos de control de la malla a uno o más huesos, y mover los nodos de los huesos desplaza las partes de la malla que estos influyen.

Cada `Bone` del deformador se enlaza a un `Node` de la escena — el nodo del hueso — mediante su propiedad `Node`. Cada punto de control de la geometría puede vincularse a más de un hueso; los pesos de mezcla por punto de control definen cuánto influye cada hueso en ese punto.

# **Crear una malla con piel**
Este ejemplo de código crea una malla de caja alargada, construye un esqueleto de dos huesos y vincula la mitad inferior de la malla al primer hueso y la mitad superior al segundo:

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

# **Animar los huesos**
Los huesos son nodos de escena normales, por lo que pueden animarse con animación de fotogramas clave como cualquier otro nodo: animar la transformación del nodo de un hueso deforma la malla con piel, vea [añadir propiedad de animación y configurar cámara objetivo en un documento 3D](/3d/es/net/add-animation-property-and-setup-target-camera-in-3d-document/).

# **Notas sobre los formatos de archivo**
La piel funciona en ida y vuelta a través de FBX, donde cada hueso se escribe como un clúster de deformador.

{% alert color="primary" %}

El exportador de glTF 2.0 actualmente no escribe piel: una escena con un `SkinDeformer` guardada en glTF 2.0 conserva solo la geometría, sin aviso. Si necesita el esqueleto en glTF, exporte a FBX y convierta con una herramienta externa por ahora.

{% /alert %}
