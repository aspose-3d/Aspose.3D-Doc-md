---
title: Аппаратный рендеринг геометрии 3D
type: docs
weight: 30
url: /ru/python-net/hardware-based-rendering-of-3d-geometry/
description: Используя Aspose.3D for Python via .NET API, разработчики могут программировать GPU (графический процессор) и настраивать графическое оборудование для рендеринга геометрии 3D вместо фиксированного конвейера функций.
---
{{% alert color="primary" %}}

Используя [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) API, разработчики могут программировать GPU (графический процессор) и настраивать графическое оборудование для рендеринга геометрии 3D вместо фиксированного конвейера функций. В этой статье мы сосредоточимся на аппаратном рендеринге с использованием [OpenGL 4,0](https://www.opengl.org/sdk/docs/man/html/glEnable.xhtml), [DirectX 11](https://msdn.microsoft.com/en-us/library/windows/desktop/hh404489\(v=vs.85\).aspx), [DirectX 9](https://msdn.microsoft.com/en-us/library/windows/desktop/bb147327\(v=vs.85\).aspx) и [Вулкан](https://www.khronos.org/registry/vulkan/specs/1.0/xhtml/vkspec.html#VkPipelineRasterizationStateCreateInfo).

{{% /alert %}}
##  **Создание оборудования и рендеринг геометрии 3D**
Для рендеринга геометрии 3D требуются шейдер, буферы и состояние рендеринга. Никто из них не может работать друг без друга.

- **Буферы**-Треугольные списки-это отдельные треугольники, указанные в массиве, который иногда называют буфером. В списке треугольников каждый треугольник указан индивидуально. Точки треугольника можно совместно использовать с помощью индексов для уменьшения объема данных, которые необходимо передать графическому оборудованию.
- **Шейдеры**-Он определяет, как преобразовать треугольники из мирового пространства в пространство экрана и рассчитать окончательный цвет пикселя на стороне GPU
- **Государства-члены**-Он предоставляет параметры для GPU для растеризации треугольников в пиксели.

{{% alert color="primary" %}}

Мы подготовили демо-проект. См. [Этот URL-адрес загрузки](https://github.com/aspose-3d/Aspose.3D-for-.NET/tree/master/HardwareBasedRendering).

{{% /alert %}}

Язык затенения OpenGL (GLSL) является стандартным языком затенения высокого уровня для графики OpenGL API. Обычно используются три типа шейдеров: шейдеры вершин, шейдеры фрагмента и шейдеры геометрии.

Класс [`GLSLSource`](https://reference.aspose.com/3d/net/aspose.threed.render/glslsource) сообщает рендеру, что исходный код предназначен для языка затенения OpenGL, он может быть скомпилирован в класс [`ShaderProgram`](https://reference.aspose.com/3d/net/aspose.threed.render/shaderprogram). Класс [`ShaderVariable`](https://reference.aspose.com/3d/net/aspose.threed.render/shadervariable) определяет переменные, используемые в шейдере. Класс `VariableSemantic` используется для определения семантики переменной шейдера, Aspose.3D рендерер автоматически подготовит значения переменной шейдера в зависимости от семантики.
###  **Образец программирования для Shader**
Этот пример кода инициализирует рендерер и шейдер для сетки. Вы можете скачать полный рабочий проект этого примера из [Здесь](https://github.com/aspose-3d/Aspose.3D-for-.NET/tree/master/HardwareBasedRendering).

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.render import Renderer, RenderParameters
from aspose.threed.entities import Camera, Box
from aspose.threed.utilities import Vector3, RelativeRectangle

# Create a scene with a cube
scene = Scene()
cube = scene.root_node.create_child_node("cube", Box().to_mesh())

# Create a camera
camera = Camera()
scene.root_node.create_child_node("camera", camera)
camera.parent_node.transform.translation = Vector3(5.0, 5.0, 5.0)
camera.look_at = Vector3(0.0, 0.0, 0.0)

# Create the hardware renderer, the renderer uses the Vulkan API
renderer = Renderer.create_renderer()

# Create a render texture as the render target
render_parameters = RenderParameters(True, 32, 24, 8)
render_texture = renderer.render_factory.create_render_texture(render_parameters, 1024, 1024)
# Create a viewport that renders the scene from the camera's perspective
viewport = render_texture.create_viewport(camera, RelativeRectangle(0, 0, 1024, 1024))
# Render the scene into the render texture
renderer.render(render_texture)
{{< /highlight >}}
###  **Образец программирования для состояния буфера и Рендера**
Этот пример кода инициализирует буфер и состояние рендеринга для сетки.

{{< highlight "python" >}}
from aspose.threed.render import Renderer, SPIRVSource, RenderState, DrawOperation, PolygonMode
from aspose.threed.utilities import VertexDeclaration, VertexFieldDataType, VertexFieldSemantic

# Create the renderer
renderer = Renderer.create_renderer()

# The GLSL sources must be compiled to SPIR-V binaries first, e.g. with glslangValidator:
#   glslangValidator -V grid.vert -o grid.vert.spv
#   glslangValidator -V grid.frag -o grid.frag.spv
#
# grid.vert:
#   #version 450 core
#   layout (location = 0) in vec3 position;
#   layout(set = 0, binding = 0) uniform Matrices { mat4 mat_world_view_proj; };
#   void main()
#   {
#       gl_Position = mat_world_view_proj * vec4(position, 1.0f);
#   }
#
# grid.frag:
#   #version 450 core
#   layout(location = 0) out vec4 color;
#   void main()
#   {
#       color = vec4(1.0, 1.0, 1.0, 1.0);
#   }

# Load the compiled SPIR-V binaries
spirv = SPIRVSource()
with open("grid.vert.spv", "rb") as f:
    spirv.vertex_shader = f.read()
with open("grid.frag.spv", "rb") as f:
    spirv.fragment_shader = f.read()

# Define the input format used by the vertex shader
fd = VertexDeclaration()
fd.add_field(VertexFieldDataType.F_VECTOR3, VertexFieldSemantic.POSITION, -1, "position")
# Compile the shader
grid_shader = renderer.render_factory.create_shader_program(spirv)

# Render state for the grid
render_state = renderer.render_factory.create_render_state()
render_state.cull_mode = PolygonMode.NONE
render_state.depth_test = True
render_state.depth_mask = True

# Create a preconfigured graphics pipeline with the shader, render state,
# vertex declaration and draw operation
pipeline = renderer.render_factory.create_pipeline(grid_shader, render_state, fd, DrawOperation.LINES)
{{< /highlight >}}
