---
title: Working with PointCloud
type: docs
weight: 110
url: /nodejs-java/working-with-pointcloud/
description: "Aspose.3D for Node.js via Java lets you encode and decode meshes and point clouds with Google Draco and PLY files, convert a mesh into a point cloud, and export a whole 3D scene as a point cloud."
---

# **Working with PointCloud**

A point cloud stores 3D positions without any topology — no edges or faces, only points. Aspose.3D represents them with the `PointCloud` entity (a `Geometry` subclass holding just control points and vertex elements), and can both produce and consume them through the Google Draco and PLY formats.

`FileFormat.DRACO` and `FileFormat.PLY` work directly on an entity, so a mesh can be encoded or decoded without building a `Scene`.

## **Encode a Mesh to a Draco File**

This code example encodes a sphere mesh directly to a Draco file, without building a scene:

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

aspose.threed.FileFormat.DRACO.encode(new aspose.threed.Sphere(), "Sphere.drc");
{{< /highlight >}}

## **Decode a Mesh from a Draco File**

This code example decodes a mesh from a Draco file directly, without building a scene:

{{< highlight "java" >}}
var mesh = aspose.threed.FileFormat.DRACO.decode("Sphere.drc");
{{< /highlight >}}

Decoding always returns a `Mesh` — this includes Draco files that were written as point clouds, so do not treat the result as a `PointCloud`.

## **Encode a Mesh as a Point Cloud in Draco**

Set the `pointCloud` flag on `DracoSaveOptions` to sample the entity's surface and write the result as a point cloud:

{{< highlight "java" >}}
var opt = new aspose.threed.DracoSaveOptions();
opt.setPointCloud(true);
aspose.threed.FileFormat.DRACO.encode(new aspose.threed.Sphere(), "SpherePointCloud.drc", opt);
{{< /highlight >}}

## **Encode a Mesh to a PLY File**

{{< highlight "java" >}}
aspose.threed.FileFormat.PLY.encode(new aspose.threed.Sphere(), "Sphere.ply");
{{< /highlight >}}

## **Decode a Mesh from a PLY File**

{{< highlight "java" >}}
var mesh = aspose.threed.FileFormat.PLY.decode("Sphere.ply");
{{< /highlight >}}

## **Export a Mesh to PLY as a Point Cloud**

Set the `pointCloud` flag on `PlySaveOptions` to write the entity as a point cloud instead of a triangulated surface:

{{< highlight "java" >}}
var opt = new aspose.threed.PlySaveOptions();
opt.setPointCloud(true);
aspose.threed.FileFormat.PLY.encode(new aspose.threed.Sphere(), "SpherePointCloud.ply", opt);
{{< /highlight >}}

## **Convert a Mesh to a Point Cloud**

The `PointCloud.fromGeometry` method creates a `PointCloud` from any geometry. With a density argument, the mesh's triangles are sampled — density is the number of points generated per unit triangle, where a unit triangle is the triangle with the largest surface area in the mesh. This example converts a box mesh into a point cloud of 84 sampled points and exports it to OBJ as a point cloud:

{{< highlight "java" >}}
var cloud = aspose.threed.PointCloud.fromGeometry(new aspose.threed.Box(1, 8, 1).toMesh(), 10);
console.log("Points: " + cloud.getControlPoints().size()); // 84

var scene = new aspose.threed.Scene(cloud);
var opt = new aspose.threed.ObjSaveOptions();
opt.setPointCloud(true);
scene.save("Cloud.obj", opt);
{{< /highlight >}}

## **Export a 3D Scene as a Point Cloud**

A whole scene can be exported as a point cloud with the `setPointCloud` method of `ObjSaveOptions` — every entity's surface is sampled into points:

{{< highlight "java" >}}
var scene = new aspose.threed.Scene(new aspose.threed.Sphere());
var opt = new aspose.threed.ObjSaveOptions();
opt.setPointCloud(true);
scene.save("ScenePointCloud.obj", opt);
{{< /highlight >}}

## **Import a Point Cloud from XYZ Files**

The XYZ format stores one `x y z` line per point — the common exchange format for laser scans. Aspose.3D loads an XYZ file directly into a `PointCloud` entity, and can save one back:

{{< highlight "java" >}}
// Load a point cloud from an XYZ file
var scene = aspose.threed.Scene.fromFile("cloud.xyz");
var cloud = scene.getRootNode().getChildNodes().get(0).getEntity();
console.log(cloud.getControlPoints().size() + " points loaded");

// Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.save("cloud-out.xyz", aspose.threed.FileFormat.XYZ);
{{< /highlight >}}

