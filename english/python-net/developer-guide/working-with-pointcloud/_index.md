---
title: Working with PointCloud
type: docs
weight: 150
url: /python-net/working-with-pointcloud/
description: "Aspose.3D for Python via .NET lets you encode and decode meshes and point clouds with Google Draco and PLY files, convert a mesh into a point cloud, and export a whole 3D scene as a point cloud."
---

# **Working with PointCloud**

A point cloud stores 3D positions without any topology — no edges or faces, only points. Aspose.3D represents them with the `PointCloud` entity (a `Geometry` subclass holding just control points and vertex elements), and can both produce and consume them through the Google Draco and PLY formats.

`FileFormat.DRACO` and `FileFormat.PLY` work directly on an entity, so a mesh can be encoded or decoded without building a `Scene`.

## **Encode a Mesh to a Draco File**

This code example encodes a sphere mesh directly to a Draco file, without building a scene:

{{< highlight "python" >}}
from aspose.threed import FileFormat
from aspose.threed.entities import Sphere
from aspose.threed.formats import DracoSaveOptions

FileFormat.DRACO.encode(Sphere(), "Sphere.drc", DracoSaveOptions())
{{< /highlight >}}

## **Decode a Mesh from a Draco File**

This code example decodes a mesh from a Draco file directly, without building a scene:

{{< highlight "python" >}}
mesh = FileFormat.DRACO.decode("Sphere.drc")
{{< /highlight >}}

Decoding always returns a `Mesh` — this includes Draco files that were written as point clouds, so do not treat the result as a `PointCloud`.

## **Encode a Mesh as a Point Cloud in Draco**

Set the `point_cloud` flag on `DracoSaveOptions` to sample the entity's surface and write the result as a point cloud:

{{< highlight "python" >}}
opt = DracoSaveOptions()
opt.point_cloud = True
FileFormat.DRACO.encode(Sphere(), "SpherePointCloud.drc", opt)
{{< /highlight >}}

## **Encode a Mesh to a PLY File**

{{< highlight "python" >}}
from aspose.threed.formats import PlySaveOptions

FileFormat.PLY.encode(Sphere(), "Sphere.ply", PlySaveOptions())
{{< /highlight >}}

## **Decode a Mesh from a PLY File**

{{< highlight "python" >}}
mesh = FileFormat.PLY.decode("Sphere.ply")
{{< /highlight >}}

## **Export a Mesh to PLY as a Point Cloud**

Set the `point_cloud` flag on `PlySaveOptions` to write the entity as a point cloud instead of a triangulated surface:

{{< highlight "python" >}}
opt = PlySaveOptions()
opt.point_cloud = True
FileFormat.PLY.encode(Sphere(), "SpherePointCloud.ply", opt)
{{< /highlight >}}

## **Convert a Mesh to a Point Cloud**

The `PointCloud.from_geometry` method creates a `PointCloud` from any geometry. With a density argument, the mesh's triangles are sampled — density is the number of points generated per unit triangle, where a unit triangle is the triangle with the largest surface area in the mesh. This example converts a box mesh into a point cloud of 84 sampled points and exports it to OBJ as a point cloud:

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Box, PointCloud
from aspose.threed.formats import ObjSaveOptions

cloud = PointCloud.from_geometry(Box(1.0, 8.0, 1.0).to_mesh(), 10)
print("Points:", len(cloud.control_points))  # 84

scene = Scene(cloud)
opt = ObjSaveOptions()
opt.point_cloud = True
scene.save("Cloud.obj", opt)
{{< /highlight >}}

## **Export a 3D Scene as a Point Cloud**

A whole scene can be exported as a point cloud with the `point_cloud` property of `ObjSaveOptions` — every entity's surface is sampled into points:

{{< highlight "python" >}}
scene = Scene(Sphere())
opt = ObjSaveOptions()
opt.point_cloud = True
scene.save("ScenePointCloud.obj", opt)
{{< /highlight >}}

## **Import a Point Cloud from XYZ Files**

The XYZ format stores one `x y z` line per point — the common exchange format for laser scans. Aspose.3D loads an XYZ file directly into a `PointCloud` entity, and can save one back:

{{< highlight "python" >}}
from aspose import pycore

# Load a point cloud from an XYZ file
scene = Scene.from_file("cloud.xyz")
cloud = pycore.as_of(scene.root_node.child_nodes[0].entity, PointCloud)
print(len(cloud.control_points), "points loaded")

# Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.save("cloud-out.xyz", FileFormat.XYZ)
{{< /highlight >}}

