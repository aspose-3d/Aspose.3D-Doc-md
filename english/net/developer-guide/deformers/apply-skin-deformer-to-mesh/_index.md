---
title: Apply Skin Deformer to Mesh
type: docs
weight: 10
url: /net/apply-skin-deformer-to-mesh/
description: Aspose.3D for .NET lets you bind a mesh to a skeleton with a SkinDeformer — each bone controls a subset of the mesh's control points through blend weights, enabling skeletal animation.
---

# **Apply Skin Deformer to Mesh**

Skeletal animation works by attaching a mesh to a skeleton: a `SkinDeformer` binds the mesh's control points to one or more bones, and moving the bone nodes displaces the parts of the mesh they influence.

Each `Bone` in the deformer is linked to a `Node` in the scene — the bone node — through its `Node` property. Every control point of the geometry can be bound to more than one bone; the per-control-point blend weights define how strongly each bone influences that point.

## **Creating a Skinned Mesh**

This code example creates a tall box mesh, builds a two-bone skeleton, and binds the lower half of the mesh to the first bone and the upper half to the second:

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

## **Animating the Bones**

The bones are ordinary scene nodes, so they can be animated with key-frame animation like any other node — animating a bone node's transform deforms the skinned mesh, see [add animation property and setup target camera in 3D document](/3d/net/add-animation-property-and-setup-target-camera-in-3d-document/).

## **Notes on File Formats**

Skins roundtrip through FBX, where each bone is written as a deformer cluster.

{{% alert color="primary" %}}

The glTF 2.0 exporter currently does not write skins — a scene with a `SkinDeformer` saved to glTF 2.0 keeps only the geometry, without warning. If you need the skeleton in glTF, export to FBX and convert with an external tool for now.

{{% /alert %}}
