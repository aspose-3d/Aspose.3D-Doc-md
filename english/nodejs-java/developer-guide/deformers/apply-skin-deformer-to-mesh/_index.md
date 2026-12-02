---
title: Apply Skin Deformer to Mesh
type: docs
weight: 10
url: /nodejs-java/apply-skin-deformer-to-mesh/
description: Aspose.3D for Node.js via Java lets you bind a mesh to a skeleton with a SkinDeformer — each bone controls a subset of the mesh's control points through blend weights, enabling skeletal animation.
---

# **Apply Skin Deformer to Mesh**

Skeletal animation works by attaching a mesh to a skeleton: a `SkinDeformer` binds the mesh's control points to one or more bones, and moving the bone nodes displaces the parts of the mesh they influence.

Each `Bone` in the deformer is linked to a `Node` in the scene — the bone node — through its `setNode()` method. Every control point of the geometry can be bound to more than one bone; the per-control-point blend weights define how strongly each bone influences that point.

## **Creating a Skinned Mesh**

This code example creates a tall box mesh, builds a two-bone skeleton, and binds the lower half of the mesh to the first bone and the upper half to the second:

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

// Create a scene with a tall box mesh
var scene = new aspose.threed.Scene();
var mesh = new aspose.threed.Box(1, 8, 1).toMesh();

// Skeleton: bone1 at the root, bone2 as its child
var bone1Node = scene.getRootNode().createChildNode("bone1");
var bone2Node = bone1Node.createChildNode("bone2");

// Create the skin deformer, each bone is linked to a skeleton node
var skin = new aspose.threed.SkinDeformer("skin");
var bone1 = new aspose.threed.Bone("bone1");
bone1.setNode(bone1Node);
var bone2 = new aspose.threed.Bone("bone2");
bone2.setNode(bone2Node);
skin.getBones().add(bone1);
skin.getBones().add(bone2);

// Blend weights per control point: lower half follows bone1, upper half follows bone2
for (var i = 0; i < mesh.getControlPoints().size(); i++) {
    var cp = mesh.getControlPoints().get(i);
    var weight = cp.y >= 0 ? 1.0 : 0.0;
    bone1.setWeight(i, 1.0 - weight);
    bone2.setWeight(i, weight);
}

// Attach the deformer to the mesh and add the mesh to the scene
mesh.getDeformers().add(skin);
scene.getRootNode().createChildNode("skinned-box", mesh);

// Save to FBX, the skin and its bones are written as deformer clusters
scene.save("skinned.fbx", aspose.threed.FileFormat.FBX7400ASCII);
{{< /highlight >}}

## **Animating the Bones**

The bones are ordinary scene nodes, so they can be animated with key-frame animation like any other node — animating a bone node's transform deforms the skinned mesh, see [add animation property and setup target camera in 3D document](/3d/java/add-animation-property-and-setup-target-camera-in-3d-document/) in the Aspose.3D for Java documentation.

## **Notes on File Formats**

Skins roundtrip through FBX, where each bone is written as a deformer cluster.

{{% alert color="primary" %}}

The glTF 2.0 exporter currently does not write skins — a scene with a `SkinDeformer` saved to glTF 2.0 keeps only the geometry, without warning. If you need the skeleton in glTF, export to FBX and convert with an external tool for now.

{{% /alert %}}
