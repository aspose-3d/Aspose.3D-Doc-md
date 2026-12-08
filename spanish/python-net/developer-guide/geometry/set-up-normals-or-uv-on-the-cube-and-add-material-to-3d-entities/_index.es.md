---
title: Configurar normales o UV en el cubo y agregar material a entidades 3D
type: docs
weight: 20
url: /es/python-net/set-up-normals-or-uv-on-the-cube-and-add-material-to-3d-entities/
description: Cómo crear datos normales o uv en una malla en Aspose.3D.
---
{{% alert color="primary" %}}

Aspose.3D for Python via .NET ofrece administrar normales y UV en las formas geométricas. Una malla almacena las propiedades clave para cada vértice son su posición en el espacio y su normal, un vector perpendicular a la superficie original. Lo normal es importante para los recuentos de sombreado. Las normales deben ser vectores unitarios. La mayoría de los formatos de malla también admiten alguna forma de coordenadas UV que son una representación 2d separada de la malla "desplegada" para mostrar qué parte de un mapa de textura bidimensional aplicar a diferentes polígonos de la malla.

{{% /alert %}} {{% alert color="primary" %}}

El objeto de clase `Mesh` se está utilizando en el código. Podemos [Crear un objeto de clase `Mesh` como se narra allí](/3d/es/python-net/create-3d-mesh-and-scene/) y luego apuntar el nodo a la geometría de malla por [Creación de una escena 3D](/3d/es/net/create-3d-mesh-and-scene/).

{{% /alert %}}
##  **Crear vectores normales**
Para tener un buen aspecto visual en la iluminación, necesitamos especificar información de normales para cada vértice, para tener mejores detalles, también podemos usar mapa normal y difuso (seguro que puede usar mapa de sombra/especular) para realizar por píxel normal/color. Una información por vértice como el color normal o de vértice se logra mediante `VertexElement`. En Aspose.3D podemos asignar información adicional a los puntos de control/vértice del polígono/borde, una muestra para definir las normales para el vértice:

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

Los 8 vectores normales se asignan a 8 puntos de control directamente, en el siguiente ejemplo, demostraremos un escenario un poco más complejo.
##  **Crear coordenadas UV**
Aquí, solo definimos 4 coordenadas UV, pero las aplicamos a 24 vértices poligonales (6 caras * 4 vértices por polígono) mediante el uso de índices.
Aspose.3D proporciona 5 modos de asignación:

- `CONTROL_POINT` -cada dato se asigna al punto de control de la geometría.
- `POLYGON_VERTEX` -los datos se asignan al vértice del polígono.
- `POLYGON` -los datos se asignan al polígono.
- `EDGE` -los datos se asignan al borde.
- `ALL_SAME` -un dato asignado a toda la geometría.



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
##  **Agregar materiales a objetos 3D**
Aspose.3D for Python via .NET permite a los desarrolladores utilizar el algoritmo de sombreado para un sombreado y resaltados precisos. El Phong tiene varias entradas de mapa que podemos usar para enmascarar el efecto al nodo. Physically Based Rendering (PBR) tiene en cuenta algunas propiedades físicas de los objetos, tal enfoque proporciona la apariencia de los materiales como en el mundo real.
###  **Material Phong con textura para cubo**
Cuando las coordenadas UV están listas para usar, podemos aplicar una textura en la superficie de la malla utilizando material. Solo el color de los vértices no puede describir los detalles de la superficie, para eso se utilizaron los materiales. Aquí hay un ejemplo para adjuntar un material Phong al nodo del cubo:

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

Especificamos el mapeo de textura difusa y un color especular con un parámetro de brillo.
###  **Aplicar material de rendering basado en la física (PBR) a una caja**
PBR juega un papel clave para las imágenes del motor del juego, con su representación eficiente y realista de las interacciones entre la luz y la superficie a través de la atenuación del brillo y la dispersión de la luz reflejada. Los desarrolladores pueden usar Aspose.3D API para aplicar material de PBR a objetos 3D en una escena. En este ejemplo de código se muestra cómo crear un objeto Box y, a continuación, aplicar el material PBR.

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
