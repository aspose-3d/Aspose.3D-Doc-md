---
title: Convert Mesh to Triangle Mesh and Primitive Shape to Mesh
type: docs
weight: 30
url: /python-net/convert-mesh-to-triangle-mesh-and-primitive-shape-to-mesh/
description: Aspose.3D for Python via .NET API allows developers to convert any mesh object to triangle mesh with custom memory layout of the vertex. The custom memory layout of the Vertex is defined using the Struct or dynamically by VertexDeclaration class in the code examples.
---

## **Convert a Mesh to Triangle Mesh with Custom Memory Layout of the Vertex**
[Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) API allows developers to convert any mesh object to triangle mesh with custom memory layout of the vertex. The custom memory layout of the Vertex is defined using the Struct or dynamically by [`VertexDeclaration`](http://www.aspose.com/api/net/3d/aspose.threed.utilities/vertexdeclaration) class in the code examples.

{{% alert color="primary" %}}

This help topic creates meshes from the box and sphere to keep the code comprehensive and short. Developers may construct a mesh manually as narrated in this help topic: [Create a 3D Cube Mesh](/3d/python-net/create-3d-mesh-and-scene/).

{{% /alert %}}

These examples show how to:

- [Convert a Sphere to Triangle Mesh with custom memory layout of the vertex (defined in the Struct)](/3d/python-net/convert-mesh-to-triangle-mesh-and-primitive-shape-to-mesh/).
- [Convert a Box to Triangle Mesh with custom memory layout of the vertex (defined by VertexDeclaration class)](/3d/python-net/convert-mesh-to-triangle-mesh-and-primitive-shape-to-mesh/).
### **Convert Mesh**
Developers may convert mesh to triangle mesh because any complex (surface) structure can be represented as a bunch of triangles. The triangle is the most atomic geometry. Thus it is used as base for almost anything.
### **Access Vertices of a Triangle Mesh**
Developers can access Indices, actual vertices, vertices before merging and total bytes of vertices in memory.

Below example converts a Sphere to triangle mesh with custom memory layout.

{{< highlight "python" >}}
from aspose.threed import Scene, FileFormat
from aspose.threed.entities import Sphere, TriMesh

# Initialize scene object
scene = Scene()

# Initialize Node class object
cube_node = scene.root_node.create_child_node("sphere")

sphere = Sphere().to_mesh()
# Convert any mesh into TriMesh
tri_mesh = TriMesh.from_mesh(sphere, True)
# Get the vertex data in raw byte array
vertices = tri_mesh.vertices_to_array()
# Get the indices
indices = []
tri_mesh.indices_to_array(indices)
import io

ms = io.BytesIO()
# Or we can write the vertex directly into stream like:
tri_mesh.write_vertices_to(ms)
# The indices data can be directly written to stream, we support 32-bit and 16-bit indices
tri_mesh.write_16b_indices_to(ms)
tri_mesh.write_32b_indices_to(ms)

# Save 3D scene in the supported file formats
scene.save("SphereToTriangleMeshCustomMemoryLayoutScene.fbx", FileFormat.FBX7400ASCII)

print("Indices = {}, Actual vertices = {}, vertices before merging = {}".format(
    tri_mesh.indices_count, tri_mesh.vertices_count, tri_mesh.unmerged_vertices_count))
print("Total bytes of vertices in memory {}bytes".format(tri_mesh.vertices_size_in_bytes))
{{< /highlight >}}




Below example converts a Box to triangle mesh with custom memory layout.

{{< highlight "python" >}}
from aspose.threed.entities import Box, TriMesh
from aspose.threed.utilities import VertexDeclaration, VertexFieldDataType, VertexFieldSemantic

# Get mesh of the Box
box = Box().to_mesh()
# Create a customized vertex layout
vd = VertexDeclaration()
position = vd.add_field(VertexFieldDataType.F_VECTOR4, VertexFieldSemantic.POSITION, -1, "position")
vd.add_field(VertexFieldDataType.F_VECTOR3, VertexFieldSemantic.NORMAL, -1, "normal")
# Get a triangle mesh
tri_mesh = TriMesh.from_mesh(vd, box)
{{< /highlight >}}
## **Convert the `Primitive` to a `Mesh`**
Using Aspose.3D for Python via .NET, developers can convert any primitive object to a mesh. Primitives include many of the most basic and most used objects like box, sphere, plane, cylinder, and torus.

{{% alert color="primary" %}}

Any class that implements an interface IMeshConvertible can be converted to mesh while exporting to any 3D file format.

{{% /alert %}}
### **Convert a `Sphere` to `Mesh`**
A sphere is a perfectly round geometrical object in three-dimensional space that appear everywhere from sports balls to planets in space. Let’s use the Sphere primitive to create a mesh.
The code example below converts a Sphere to mesh.

{{< highlight "python" >}}
from aspose.threed.entities import Sphere

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Sphere class
convertible = Sphere()
#  Convert a Sphere to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
### **Convert a `Box` to `Mesh`**
A Box describes a variety of containers and receptacles for permanent use as storage, or for temporary use, often for transporting contents. Let’s use the Box primitive to create a mesh. The code example below converts a Box to mesh.

{{< highlight "python" >}}
from aspose.threed.entities import Box

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Box class
convertible = Box()
#  Convert a Box to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
### **Convert a `Plane` to `Mesh`**
A plane extends infinitely without thickness. An example of a plane is a coordinate plane. Lets use the Plane primitive to create a mesh. The code example below converts a Plane to mesh.

{{< highlight "python" >}}
from aspose.threed.entities import Plane

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Plane class
convertible = Plane()
#  Convert a Plane to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
### **Convert a `Cylinder` to `Mesh`**
A cylinder is one of the most basic curvilinear geometric shapes, the surface formed by the points at a fixed distance from a given straight line, the axis of the cylinder. It can be used in many places, for example as a pillar in front of a home or as a car driveshaft. Lets use the Cylinder primitive to create a mesh. The code example below converts a Cylinder to mesh.

{{< highlight "python" >}}
from aspose.threed.entities import Cylinder

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Cylinder class
convertible = Cylinder()
#  Convert a Cylinder to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
### **Convert a `Torus` to `Mesh`**
A torus is a surface of revolution generated by revolving a circle in three-dimensional space about an axis coplanar with the circle. If the axis of revolution does not touch the circle, the surface has a ring shape and is called a torus of revolution. Let’s use the Torus primitive to create a mesh. The code example below converts a Torus to mesh.

{{< highlight "python" >}}
from aspose.threed.entities import Torus

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Torus class
convertible = Torus()
#  Convert a Torus to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
