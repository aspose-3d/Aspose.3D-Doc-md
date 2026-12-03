---
title: Split Mesh
type: docs
weight: 100
url: /nodejs-java/split-mesh/
description: Developers may require to split all meshes of a scene into several sub meshes per material. The SplitMesh method will not split a mesh of the scene If it has been assigned a single material. Developers can now achieve this by using Aspose.3D API.
---

## **Split All Meshes of a Scene Per Material**

Developers may require to split all meshes of a scene into several sub meshes per material. The `splitMesh` method will not split a mesh of the scene if it has been assigned a single material. Developers can now achieve this by using Aspose.3D API.

{{% alert color="primary" %}}

`SplitMeshPolicy` enum specifies the data policy used in mesh splitting algorithm, it supports two policies, share data between sub-meshes or each sub-mesh has its own data (only used data).

{{% /alert %}}

The code sample below splits all meshes of a scene per material. Each sub mesh shares the same direct data and only differs in indices.

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

// Load a 3D file
var scene = aspose.threed.Scene.fromFile("test.fbx");
// Split all meshes
aspose.threed.PolygonModifier.splitMesh(scene, aspose.threed.SplitMeshPolicy.CLONE_DATA);

// Save file
scene.save("test-splitted.fbx", aspose.threed.FileFormat.FBX7500ASCII);
{{< /highlight >}}

## **Split a Mesh by Specifying the Material**

Aspose.3D API allows developers to split a mesh by manually specifying the material. The split mesh option creates separate objects and each sub mesh will use only one material.

### **Split the Mesh of Box**

This help topic creates a mesh of the box to keep the code comprehensive and short. Furthermore, a box is composed by 6 planes and each plane will become a sub mesh. The code sample below splits a primitive mesh by manually specifying the material.

{{< highlight "java" >}}
// Create a mesh of box (a box is composed by 6 planes)
var box = new aspose.threed.Box().toMesh();
// Create a material element on this mesh
var mat = box.createElement(aspose.threed.VertexElementType.MATERIAL, aspose.threed.MappingMode.POLYGON, aspose.threed.ReferenceMode.INDEX);
// And specify different material index for each plane
var indices = mat.getIndices();
for (var i = 0; i < 6; i++) {
    indices.add(i);
}
// Now split it into 6 sub meshes, we specified 6 different materials on each plane, each plane will become a sub mesh.
// We used the CLONE_DATA policy, each plane will have the same control point information or control point-based vertex element information.
var planes = aspose.threed.PolygonModifier.splitMesh(box, aspose.threed.SplitMeshPolicy.CLONE_DATA);
console.log("Sub meshes: " + planes.length); // 6
{{< /highlight >}}

Now we can split it into 2 sub meshes by re-assigning the material indices with a different policy:

{{< highlight "java" >}}
// Specify material indices 0/0/0/1/1/1 for the 6 planes
indices.clear();
indices.add(0); indices.add(0); indices.add(0);
indices.add(1); indices.add(1); indices.add(1);
// Now split it into 2 sub meshes, the first mesh will contain the 0/1/2 planes, and the second mesh will contain the 3/4/5th planes.
// We used the COMPACT_DATA policy, each plane will have its own control point information or control point-based vertex element information.
var planes2 = aspose.threed.PolygonModifier.splitMesh(box, aspose.threed.SplitMeshPolicy.COMPACT_DATA);
console.log("Sub meshes: " + planes2.length); // 2
{{< /highlight >}}
