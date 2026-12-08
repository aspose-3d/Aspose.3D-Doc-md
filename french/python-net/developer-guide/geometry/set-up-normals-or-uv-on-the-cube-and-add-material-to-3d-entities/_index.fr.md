---
title: Configurer des normales ou UV sur le cube et ajouter du matériel aux entités 3D
type: docs
weight: 20
url: /fr/python-net/set-up-normals-or-uv-on-the-cube-and-add-material-to-3d-entities/
description: Comment créer des normales ou des données uv sur un maillage dans Aspose.3D.
---
{{% alert color="primary" %}}

Aspose.3D for Python via .NET propose de gérer les normales et les UV sur les formes géométriques. Un maillage stocke les propriétés clés pour chaque sommet sont sa position dans l'espace et sa normale, un vecteur perpendiculaire à la surface d'origine. La normale est majeure pour les comptes d'ombrage. Les normales doivent être des vecteurs unitaires. La plupart des formats de maillage prennent également en charge une forme de coordonnées UV qui sont une représentation 2d séparée du maillage "déplié" pour montrer quelle partie d'une carte de texture en 2 dimensions à appliquer à différents polygones du maillage.

{{% /alert %}} {{% alert color="primary" %}}

L'objet de classe `Mesh` est utilisé dans le code. Nous pouvons [Créer un objet de classe `Mesh` comme raconté là](/3d/fr/python-net/create-3d-mesh-and-scene/), puis pointer le nœud vers la géométrie Mesh par [Création d'une scène 3D](/3d/fr/net/create-3d-mesh-and-scene/).

{{% /alert %}}
##  **Créer des vecteurs normaux**
Pour avoir un bon aspect visuel sur l'éclairage, nous devons spécifier des informations normales pour chaque sommet, pour avoir de meilleurs détails, nous pouvons également utiliser une carte normale et diffuse (que vous pouvez utiliser l'ombre/carte spéculaire) pour effectuer par pixel normal/couleur. Une information par sommet comme la normale ou la couleur de sommet est obtenue par `VertexElement`. Dans Aspose.3D, nous pouvons mapper des informations supplémentaires aux points de contrôle/polygone vertex/polygone/edge, un exemple pour définir les normales pour le vertex:

{{< highlight "python" >}}
from aspose import pycore
from aspose.threed.entities import Mesh, PolygonBuilder, MappingMode, ReferenceMode, VertexElementType, VertexElementNormal
from aspose.threed.utilities import Vector4, FVector4

# Build the cube mesh with the polygon builder
control_points = [Vector4(-5.0, 0.0, 5.0, 1.0), Vector4(5.0, 0.0, 5.0, 1.0), Vector4(5.0, 10.0, 5.0, 1.0), Vector4(-5.0, 10.0, 5.0, 1.0), Vector4(-5.0, 0.0, -5.0, 1.0), Vector4(5.0, 0.0, -5.0, 1.0), Vector4(5.0, 10.0, -5.0, 1.0), Vector4(-5.0, 10.0, -5.0, 1.0)]
# Initialize mesh object
mesh = Mesh()
# Add control points to the mesh
mesh.control_points.extend(control_points)
# Indices of the vertices per each polygon
indices = [0, 1, 2, 3, 1, 5, 6, 2, 5, 4, 7, 6, 4, 0, 3, 7, 0, 4, 5, 1, 3, 2, 6, 7]
vertex_id = 0
builder = PolygonBuilder(mesh)
for face in range(6):
    # Start defining a new polygon
    builder.begin()
    for v in range(4):
        # The index of the vertex per each polygon
        builder.add_vertex(indices[vertex_id])
        vertex_id += 1
    # Finished one polygon
    builder.end()

# Raw normal data
normals = [FVector4(-0.577350258, -0.577350258, 0.577350258), FVector4(0.577350258, -0.577350258, 0.577350258), FVector4(0.577350258, 0.577350258, 0.577350258), FVector4(-0.577350258, 0.577350258, 0.577350258), FVector4(-0.577350258, -0.577350258, -0.577350258), FVector4(0.577350258, -0.577350258, -0.577350258), FVector4(0.577350258, 0.577350258, -0.577350258), FVector4(-0.577350258, 0.577350258, -0.577350258)]
# Create a normal vertex element mapped to the control points
normal = mesh.create_element(VertexElementType.NORMAL, MappingMode.CONTROL_POINT, ReferenceMode.DIRECT)
element_normal = pycore.as_of(normal, VertexElementNormal) if pycore.is_assignable(normal, VertexElementNormal) else None
# Copy the data to the vertex element
element_normal.data.extend(normals)
{{< /highlight >}}

Les 8 vecteurs normaux sont mappés directement à 8 points de contrôle, dans l'exemple suivant, nous allons démontrer un scénario un peu plus complexe.
##  **Créer des coordonnées UV**
Ici, nous n'avons défini que 4 coordonnées UV, mais les avons appliquées à 24 sommets polygonaux (6 face * 4 sommets par polygone) en utilisant des indices.
Le Aspose.3D fournit 5 modes de mappage:

- `CONTROL_POINT` -chaque donnée est mappée au point de contrôle de la géométrie.
- `POLYGON_VERTEX` -les données sont mappées au sommet du polygone.
- `POLYGON` -les données sont mappées au polygone.
- `EDGE` -les données sont mappées au bord.
- `ALL_SAME` -une donnée mappée à la géométrie entière.



{{< highlight "python" >}}
from aspose import pycore
from aspose.threed.entities import Mesh, PolygonBuilder, MappingMode, ReferenceMode, TextureMapping, VertexElementUV
from aspose.threed.utilities import Vector4, FVector4

# Build the cube mesh with the polygon builder
control_points = [Vector4(-5.0, 0.0, 5.0, 1.0), Vector4(5.0, 0.0, 5.0, 1.0), Vector4(5.0, 10.0, 5.0, 1.0), Vector4(-5.0, 10.0, 5.0, 1.0), Vector4(-5.0, 0.0, -5.0, 1.0), Vector4(5.0, 0.0, -5.0, 1.0), Vector4(5.0, 10.0, -5.0, 1.0), Vector4(-5.0, 10.0, -5.0, 1.0)]
# Initialize mesh object
mesh = Mesh()
# Add control points to the mesh
mesh.control_points.extend(control_points)
# Indices of the vertices per each polygon
indices = [0, 1, 2, 3, 1, 5, 6, 2, 5, 4, 7, 6, 4, 0, 3, 7, 0, 4, 5, 1, 3, 2, 6, 7]
vertex_id = 0
builder = PolygonBuilder(mesh)
for face in range(6):
    # Start defining a new polygon
    builder.begin()
    for v in range(4):
        # The index of the vertex per each polygon
        builder.add_vertex(indices[vertex_id])
        vertex_id += 1
    # Finished one polygon
    builder.end()

# UVs
uvs = [FVector4(0.0, 1.0, 0.0, 1.0), FVector4(1.0, 0.0, 0.0, 1.0), FVector4(0.0, 0.0, 0.0, 1.0), FVector4(1.0, 1.0, 0.0, 1.0)]
# Indices of the uvs per each polygon
uvs_id = [0, 1, 3, 2, 2, 3, 5, 4, 4, 5, 7, 6, 6, 7, 9, 8, 1, 10, 11, 3, 12, 0, 2, 13]
# Create UV set
element_uv = mesh.create_element_uv(TextureMapping.DIFFUSE, MappingMode.POLYGON_VERTEX, ReferenceMode.INDEX_TO_DIRECT)
element_uv = pycore.as_of(element_uv, VertexElementUV) if pycore.is_assignable(element_uv, VertexElementUV) else None
# Copy the data to the UV vertex element
element_uv.data.extend(uvs)
element_uv.indices.extend(uvs_id)
{{< /highlight >}}
##  **Ajouter des matériaux aux objets 3D**
Aspose.3D for Python via .NET permet aux développeurs d'utiliser un algorithme d'ombrage pour un ombrage et des reflets précis. Le Phong a plusieurs entrées de carte que nous pouvons utiliser pour masquer l'effet au noeud. Physically Based Rendering (PBR) prend en compte certaines propriétés physiques des objets, une telle approche fournit l'apparence des matériaux comme dans le monde réel.
###  **Matériau Phong avec texture pour cube**
Lorsque les coordonnées UV sont prêtes à l'emploi, nous pouvons appliquer une texture sur la surface du maillage en utilisant du matériel. Seule la couleur du sommet ne peut pas décrire les détails de la surface, c'est à cela que servent les matériaux. Voici un exemple pour attacher un matériau Phong au nœud cube:

{{< highlight "python" >}}
from aspose.threed import FileFormat, Node, Scene
from aspose.threed.entities import Mesh, PolygonBuilder
from aspose.threed.shading import PhongMaterial, Texture
from aspose.threed.utilities import Vector3, Vector4

# Initialize scene object
scene = Scene()
# Initialize cube node object
cube_node = Node("cube")

# Build the cube mesh with the polygon builder
control_points = [Vector4(-5.0, 0.0, 5.0, 1.0), Vector4(5.0, 0.0, 5.0, 1.0), Vector4(5.0, 10.0, 5.0, 1.0), Vector4(-5.0, 10.0, 5.0, 1.0), Vector4(-5.0, 0.0, -5.0, 1.0), Vector4(5.0, 0.0, -5.0, 1.0), Vector4(5.0, 10.0, -5.0, 1.0), Vector4(-5.0, 10.0, -5.0, 1.0)]
# Initialize mesh object
mesh = Mesh()
# Add control points to the mesh
mesh.control_points.extend(control_points)
# Indices of the vertices per each polygon
indices = [0, 1, 2, 3, 1, 5, 6, 2, 5, 4, 7, 6, 4, 0, 3, 7, 0, 4, 5, 1, 3, 2, 6, 7]
vertex_id = 0
builder = PolygonBuilder(mesh)
for face in range(6):
    # Start defining a new polygon
    builder.begin()
    for v in range(4):
        # The index of the vertex per each polygon
        builder.add_vertex(indices[vertex_id])
        vertex_id += 1
    # Finished one polygon
    builder.end()

# Point node to the mesh
cube_node.entity = mesh
# Add cube to the scene
scene.root_node.child_nodes.append(cube_node)
# Initialize PhongMaterial object
mat = PhongMaterial()
# Initialize Texture object
diffuse = Texture()
# Set local file path
diffuse.file_name = "surface.dds"
# Set Texture of the material
mat.set_texture("DiffuseColor", diffuse)
# Embed raw content data to FBX (only for FBX and optional)
# Set file name
diffuse.file_name = "embedded-texture.png"
# Set binary content
diffuse.content = open("aspose-logo.jpg", "rb").read()
# Set color, red in this example
mat.specular_color = Vector3(1.0, 0.0, 0.0)
# Set brightness
mat.shininess = 100.0
# Set material property of the cube object
cube_node.material = mat
# Save 3D scene in the supported file formats
scene.save("MaterialToCube.fbx", FileFormat.FBX7400ASCII)
{{< /highlight >}}

Nous avons spécifié le mappage de texture diffuse et une couleur spéculaire avec un paramètre de brillante.
###  **Appliquer du matériel de rendu à base physique (PBR) à une boîte**
PBR joue un rôle clé pour les visuels du moteur de jeu, avec son rendu efficace et réaliste des interactions entre la lumière et la surface via l'atténuation de la luminosité et la diffusion de la lumière réfléchie. Les développeurs peuvent utiliser Aspose.3D API pour appliquer du matériel PBR aux objets 3D dans une scène. Cet exemple de code montre comment créer un objet Box, puis appliquer le matériau PBR.

**.NET, C#**

```py
import aspose.threed as a3d

# Initialize a scene
scene = a3d.Scene()

# Initialize PBR material object
mat = a3d.shading.PbrMaterial()

# An almost metal material
mat.metallic_factor = 0.9

# Material surface is very rough
mat.roughness_factor = 0.9

# Create a box to which the material will be applied
box_node = scene.root_node.create_child_node("box", a3d.entities.Box())

box_node.material = mat

# Save 3D scene into STL format
scene.save("PBR_Material_Box_Out.stl", a3d.FileFormat.STLASCII)
```
