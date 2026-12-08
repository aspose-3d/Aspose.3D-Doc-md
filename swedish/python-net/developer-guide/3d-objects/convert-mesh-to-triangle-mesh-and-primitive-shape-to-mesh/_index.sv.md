---
title: Konvertera Mesh till triangel Mesh och Primitive Form till mesh
type: docs
weight: 30
url: /sv/python-net/convert-mesh-to-triangle-mesh-and-primitive-shape-to-mesh/
description: Aspose.3D for Python via .NET API tillåter utvecklare att konvertera vilket mesh-objekt som helst till triangel mesh med egen layout av vertex. Vertex egen layout definieras med Struct eller dynamiskt av VertexDeclaration klass i co. Ge exempel.
---
##  **Konvertera en mesh till triangeln mesh med egna minneslayout för vertex**
[Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) API tillåter utvecklare att konvertera vilket mesh-objekt som helst till triangel mesh med egen layout av vertex. Den egna minneslayouten för Vertex definieras med Struct eller dynamiskt av klassen [`VertexDeclaration`](http://www.aspose.com/api/net/3d/aspose.threed.utilities/vertexdeclaration) i kodexempel s.

{{% alert color="primary" %}}

Detta hjälpämne skapar meshes från lådan och sfären för att hålla koden omfattande och kort. Utvecklare kan konstruera en mesh manuellt som är berättad i detta hjälpämne: [Skapa en 3D kubst](/3d/sv/python-net/create-3d-mesh-and-scene/).

{{% /alert %}}

Dessa exempel visar hur:

- [Konvertera en sfär till triangeln Mesh med anpassad layout av vertex (definierad i Struct)](/3d/sv/python-net/convert-mesh-to-triangle-mesh-and-primitive-shape-to-mesh/).
- [Konvertera en ruta till triangeln Mesh med egen layout av vertex (definierad av VertexDeclaration klass)](/3d/sv/python-net/convert-mesh-to-triangle-mesh-and-primitive-shape-to-mesh/).
###  **Konvertera mask**
Utvecklare kan konvertera mesh till triangeln mesh eftersom alla komplexa (yta) strukturer kan representeras som ett gäng trianglar. Triangeln är den mest atomiska geometrin. Således används den som bas för nästan allt.
###  **Åtkomst hörn av en triangel Mesh**
Utvecklare kan komma åt index, faktiska hörn, hörn före sammanslagning och total byte av hörn i minnet.

Nedan konverterar exempel en Sfär till triangeln mesh med anpassad minne layout.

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




Nedan konverterar exempel en Box till triangel mesh med anpassad minnes layout.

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
##  **Konvertera 'primitiv' till en 'Mesh'**
Med Aspose.3D for Python via .NET kan utvecklare konvertera vilket primitivt objekt till ett mesh. Primitiv omfattar många av de mest grundläggande och mest använda föremål som låda, sfär, plan, cylinder och torus.

{{% alert color="primary" %}}

Any class that implements an interface IMeshConvertible can be converted to mesh while exporting to any 3D file format.

{{% /alert %}}
###  **Konvertera ett 'Sphere' till 'Mesh'**
En sfär är ett perfekt rundt geometriskt objekt i tredimensionellt utrymme som visas överallt från sportbollar till planeter i rymden .. Låt oss använda sfären primitiv för att skapa ett nät.
Kodexemplet nedan konverterar en sfär till mesh.

{{< highlight "python" >}}
from aspose.threed.entities import Sphere

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Sphere class
convertible = Sphere()
#  Convert a Sphere to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
###  **Konvertera en 'ruta' till 'Mesh'**
I rutan beskrivs en mängd olika behållare och behållare för permanent användning som lagring eller för tillfällig användning. ofta för transport av innehåll. Låt oss använda Box primitivet för att skapa ett nät. Exempel på koden nedan omvandlar en ruta till mesh.

{{< highlight "python" >}}
from aspose.threed.entities import Box

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Box class
convertible = Box()
#  Convert a Box to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
###  **Konvertera en 'Plane' till 'Mesh'**
Ett plan sträcker sig oändligt utan tjocklek. Ett exempel på ett plan är ett koordinatplan. Låt oss använda planet primitivet för att skapa ett nät. Kodexemplet nedan konverterar ett plan till mesh.

{{< highlight "python" >}}
from aspose.threed.entities import Plane

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Plane class
convertible = Plane()
#  Convert a Plane to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
###  **Konvertera en 'cylinder' till 'Mesh'**
En cylinder är en av de mest grundläggande kurvorna geometriska formerna, den yta som bildas av punkterna på ett fast avstånd från en viss rät linje, cylinderns axel. Den kan användas på många ställen, t.ex. som en pelare framför ett hem eller som en bildrivräkt. Låt oss använda Cylinder primitivet för att skapa en mesh. Kodexemplet nedan konverterar en cylinder till mesh.

{{< highlight "python" >}}
from aspose.threed.entities import Cylinder

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Cylinder class
convertible = Cylinder()
#  Convert a Cylinder to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
###  **Konvertera en 'Torus' till 'Mesh'**
En torus är en yta av revolution som skapas genom att rotera en cirkel i tredimensionellt utrymme om en axel koplanar med cirkeln .. Om revolutionens axel inte rör cirkeln, har ytan en ringform och kallas en torus av revolution. Låt oss använda Torus primitivet för att skapa ett nät. Kodexemplet nedan konverterar en Torus till mesh.

{{< highlight "python" >}}
from aspose.threed.entities import Torus

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Torus class
convertible = Torus()
#  Convert a Torus to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
