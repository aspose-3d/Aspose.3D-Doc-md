---
title: Преобразование сетки в треугольную сетку и примитивной формы в сетку
type: docs
weight: 30
url: /ru/python-net/convert-mesh-to-triangle-mesh-and-primitive-shape-to-mesh/
description: Aspose.3D for Python via .NET API позволяет разработчикам преобразовать любой объект сетки в треугольную сетку с пользовательским расположением памяти вершины. Пользовательская компоновка памяти Vertex определяется с помощью Struct или динамически классом VertexDeclaration в примерах кода.
---
##  **Преобразуйте сетку в треугольную сетку с пользовательской компоновкой памяти вертекса**
[Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) API позволяет разработчикам преобразовать любой объект сетки в треугольную сетку с пользовательским расположением памяти вершины. Пользовательская компоновка памяти Vertex определяется с помощью Struct или динамически классом [`VertexDeclaration`](http://www.aspose.com/api/net/3d/aspose.threed.utilities/vertexdeclaration) в примерах кода.

{{% alert color="primary" %}}

Этот раздел справки создает сетки из коробки и сферы, чтобы код был исчерпывающим и коротким. Разработчики могут создавать сетку вручную, как рассказывают в этой теме справки: [Создайте сетку-куб 3D](/3d/ru/python-net/create-3d-mesh-and-scene/).

{{% /alert %}}

Эти примеры показывают, как:

- [Преобразование сферы в треугольную сетку с настраиваемой компоновкой памяти вершины (определена в Struct)](/3d/ru/python-net/convert-mesh-to-triangle-mesh-and-primitive-shape-to-mesh/).
- [Преобразуйте коробку в треугольную сетку с пользовательским расположением памяти вершины (определяется классом VertexDeclaration)](/3d/ru/python-net/convert-mesh-to-triangle-mesh-and-primitive-shape-to-mesh/).
###  **Конвертируйте сетку**
Разработчики могут преобразовывать сетку в треугольную сетку, потому что любая сложная (поверхностная) структура может быть представлена в виде группы треугольников. Треугольник-самая атомарная геометрия. Таким образом, он используется как база практически для чего угодно.
###  **Вершины доступа треугольной сетки**
Разработчики могут получить доступ к индексам, фактическим вершинам, вершинам до слияния и общему количеству байтов вершин в памяти.

Ниже примера преобразует Sphere в треугольную сетку с пользовательским макетом памяти.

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




Ниже примера преобразует Box в треугольную сетку с пользовательским макетом памяти.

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
##  **Конвертировать Primitive в Meshe**
Используя Aspose.3D for Python via .NET, разработчики могут преобразовать любой примитивный объект в сетку. Примитивы включают в себя многие из самых основных и наиболее часто используемых объектов, таких как коробка, сфера, плоскость, цилиндр и тор.

{{% alert color="primary" %}}

Любой класс, реализующий интерфейс IMESHConvertible, может быть преобразован в mesh при экспорте в любой формат файла 3D.

{{% /alert %}}
###  **Конвертировать "Sphere" в "Meshe"**
Сфера-это идеально круглый геометрический объект в трехмерном пространстве, который появляется повсюду, от спортивных мячей до планет в космосе. Давайте использовать примитив Sphere для создания сетки.
Пример кода ниже преобразует Сферу в сетку.

{{< highlight "python" >}}
from aspose.threed.entities import Sphere

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Sphere class
convertible = Sphere()
#  Convert a Sphere to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
###  **Конвертировать «Язо» в «Мешок»**
Коробка описывает различные контейнеры и емкости для постоянного использования в качестве хранилища или для временного использования, часто для транспортировки содержимого. Давайте использовать примитивный ящик для создания сетки. Пример кода ниже преобразует Box в сетку.

{{< highlight "python" >}}
from aspose.threed.entities import Box

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Box class
convertible = Box()
#  Convert a Box to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
###  **Конвертировать "Plane" в "Meshe"**
Плоскость тянется бесконечно без толщины. Примером плоскости является плоскость координат. Давайте использовать примитив Plane для создания сетки. Пример кода ниже преобразует плоскость в сетку.

{{< highlight "python" >}}
from aspose.threed.entities import Plane

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Plane class
convertible = Plane()
#  Convert a Plane to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
###  **Конвертировать «Цилиндр» в «Мешок»**
Цилиндр-одна из самых основных криволинейных геометрических форм, поверхность, образованная точками на фиксированном расстоянии от заданной прямой линии, оси цилиндра. Его можно использовать во многих местах, например, в качестве стойки перед домом или в качестве приводного вала автомобиля. Для создания сетки позволяет использовать примитивный цилиндр. Пример кода ниже преобразует цилиндр в сетку.

{{< highlight "python" >}}
from aspose.threed.entities import Cylinder

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Cylinder class
convertible = Cylinder()
#  Convert a Cylinder to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
###  **Конвертировать Torus в Meshe**
Тор-это поверхность вращения, порожденная вращением окружности в трехмерном пространстве вокруг оси, копланарной окружности. Если ось вращения не касается круга, поверхность имеет форму кольца и называется тор вращения. Давайте использовать примитив Torus для создания сетки. Пример кода ниже преобразует Torus в сетку.

{{< highlight "python" >}}
from aspose.threed.entities import Torus

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Initialize object by Torus class
convertible = Torus()
#  Convert a Torus to Mesh
mesh = convertible.to_mesh()
{{< /highlight >}}
