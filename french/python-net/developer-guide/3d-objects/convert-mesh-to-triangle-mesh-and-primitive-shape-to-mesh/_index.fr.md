---
title: Convertir la maille en maille triangulaire et la forme primitive en maille
type: docs
weight: 30
url: /fr/python-net/convert-mesh-to-triangle-mesh-and-primitive-shape-to-mesh/
description: Aspose.3D for Python via .NET API permet aux développeurs de convertir n'importe quel objet maillage en maillage triangulaire avec une disposition de mémoire personnalisée du sommet. La disposition de mémoire personnalisée du sommet est définie à l'aide de la classe Struct ou dynamiquement par VertexDeclaration dans les exemples de code.
---
##  **Convertir un maillage en maillage Triangle avec la disposition de mémoire personnalisée du Vertex**
[Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) API permet aux développeurs de convertir n'importe quel objet maillage en maillage triangulaire avec une disposition de mémoire personnalisée du sommet. La disposition de mémoire personnalisée du sommet est définie à l'aide de la classe Struct ou dynamiquement par [`VertexDeclaration`](http://www.aspose.com/api/net/3d/aspose.threed.utilities/vertexdeclaration) dans les exemples de code.

{{% alert color="primary" %}}

Cette rubrique d'aide crée des maillages à partir de la boîte et de la sphère pour garder le code complet et court. Les développeurs peuvent construire un maillage manuellement comme rapporté dans cette rubrique d'aide: [Créer un maillage de cube 3D](/3d/fr/python-net/create-3d-mesh-and-scene/).

{{% /alert %}}

Ces exemples montrent comment:

- [Convertir une sphère en maille triangle avec une disposition de mémoire personnalisée du sommet (défini dans le Struct)](/3d/fr/python-net/convert-mesh-to-triangle-mesh-and-primitive-shape-to-mesh/).
- [Convertir une boîte en Triangle Mesh avec une disposition de mémoire personnalisée du sommet (définie par la classe VertexDeclaration)](/3d/fr/python-net/convert-mesh-to-triangle-mesh-and-primitive-shape-to-mesh/).
###  **Convertir Maille**
Les développeurs peuvent convertir le maillage en maillage triangulaire car toute structure complexe (surface) peut être représentée comme un tas de triangles. Le triangle est la géométrie la plus atomique. Ainsi, il est utilisé comme base pour presque tout.
###  **Les sommets d'accès d'un maillage Triangle**
Les développeurs peuvent accéder aux indices, aux sommets réels, aux sommets avant la fusion et au total des octets de sommets en mémoire.

L'exemple ci-dessous convertit une sphère en maillage triangle avec une disposition de mémoire personnalisée.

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




Ci-dessous, l'exemple convertit une boîte en maillage triangle avec une disposition de mémoire personnalisée.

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
##  **Convertissez le 'Primitive' en un 'Mesh'**
En utilisant Aspose.3D for Python via .NET, les développeurs peuvent convertir n'importe quel objet primitif en maillage. Les primitives comprennent plusieurs des objets les plus basiques et les plus utilisés comme la boîte, la sphère, le plan, le cylindre et le tore.

{{% alert color="primary" %}}

Toute classe qui implémente une interface IMeshConvertible peut être convertie en maillage lors de l'exportation vers n'importe quel format de fichier 3D.

{{% /alert %}}
###  **Convertir un 'sphère' en 'mesh'**
Une sphère est un objet géométrique parfaitement rond dans un espace tridimensionnel qui apparaît partout, des balles de sport aux planètes dans l'espace. Utilisons la Sphère primitive pour créer un maillage.
L'exemple de code ci-dessous convertit une sphère en maillage.

{{< highlight "python" >}}
from aspose.threed.entities import Sphere

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Sphere class
convertible = Sphere()
#  Convert a Sphere to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
###  **Convertir une «boîte» en «mesh»**
Une boîte décrit une variété de conteneurs et de récipients pour une utilisation permanente comme stockage, ou pour une utilisation temporaire, souvent pour le transport du contenu. Utilisons la boîte primitive pour créer un maillage. L'exemple de code ci-dessous convertit une boîte en maillage.

{{< highlight "python" >}}
from aspose.threed.entities import Box

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Box class
convertible = Box()
#  Convert a Box to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
###  **Convertir un «avion» en «mesh»**
Un plan s'étend infiniment sans épaisseur. Un exemple de plan est un plan de coordonnées. Permet d'utiliser le plan primitif pour créer un maillage. L'exemple de code ci-dessous convertit un plan en maillage.

{{< highlight "python" >}}
from aspose.threed.entities import Plane

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Plane class
convertible = Plane()
#  Convert a Plane to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
###  **Convertir un 'cylindre 'en 'mesh'**
Un cylindre est l'une des formes géométriques curvilignes les plus élémentaires, la surface formée par les points à une distance fixe d'une ligne droite donnée, l'axe du cylindre. Il peut être utilisé dans de nombreux endroits, par exemple comme pilier devant une maison ou comme arbre de transmission de voiture. Permet d'utiliser le cylindre primitif pour créer un maillage. L'exemple de code ci-dessous convertit un cylindre en maillage.

{{< highlight "python" >}}
from aspose.threed.entities import Cylinder

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Cylinder class
convertible = Cylinder()
#  Convert a Cylinder to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
###  **Convertir un 'Torus' en 'Mesh'**
Un tore est une surface de révolution générée en faisant tourner un cercle dans un espace tridimensionnel autour d'un axe coplanaire avec le cercle. Si l'axe de révolution ne touche pas le cercle, la surface a une forme d'anneau et s'appelle un tore de révolution. Utilisons le Torus primitif pour créer un maillage. L'exemple de code ci-dessous convertit un Torus en maillage.

{{< highlight "python" >}}
from aspose.threed.entities import Torus

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Torus class
convertible = Torus()
#  Convert a Torus to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
