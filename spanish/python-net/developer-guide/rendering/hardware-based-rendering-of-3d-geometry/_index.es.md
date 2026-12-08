---
title: Renderización basada en hardware de geometría 3D
type: docs
weight: 30
url: /es/python-net/hardware-based-rendering-of-3d-geometry/
description: Usando Aspose.3D for Python via .NET API, los desarrolladores pueden programar la GPU (unidad de procesamiento de gráficos) y configurar el hardware de gráficos para renderizar la geometría 3D en lugar de la canalización de función fija.
---
{{% alert color="primary" %}}

Usando [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) API, los desarrolladores pueden programar la GPU (unidad de procesamiento de gráficos) y configurar el hardware de gráficos para renderizar la geometría 3D en lugar de la canalización de función fija. En este artículo, nos centramos en la representación basada en hardware utilizando [OpenGL 4,0](https://www.opengl.org/sdk/docs/man/html/glEnable.xhtml), [DirectX 11](https://msdn.microsoft.com/en-us/library/windows/desktop/hh404489\(v=vs.85\).aspx), [DirectX 9](https://msdn.microsoft.com/en-us/library/windows/desktop/bb147327\(v=vs.85\).aspx y [Vulkan](https://www.khronos.org/registry/vulkan/specs/1.0/xhtml/vkspec.html#VkPipelineRasterizationStateCreateInfo).

{{% /alert %}}
##  **Crear hardware y render una geometría 3D**
Para renderizar una geometría 3D, se requiere un shader, buffers y un estado de render. Ninguno de ellos puede trabajar el uno sin el otro.

- **Tampones**-Las listas de triángulos son triángulos individuales especificados en una matriz que a veces se denomina búfer. En una lista de triángulos, cada triángulo se especifica individualmente. Los puntos de un triángulo se pueden compartir mediante índices para reducir la cantidad de datos que se deben pasar al hardware gráfico.
- **Shaders**-Define cómo transformar los triángulos del espacio del mundo en el espacio de la pantalla y calcular el color del píxel final en el lado de la GPU
- **Estados de render**-Proporciona parámetros para que la GPU rasterice los triángulos en píxeles.

{{% alert color="primary" %}}

Hemos preparado un proyecto de demostración. Por favor refiérase a [Esta URL de descarga](https://github.com/aspose-3d/Aspose.3D-for-.NET/tree/master/HardwareBasedRendering).

{{% /alert %}}

El Lenguaje de Sombreado OpenGL (GLSL) es el lenguaje estándar de sombreado de alto nivel para los gráficos OpenGL API. Hay tres tipos de sombreadores comúnmente utilizados: Vertex Shaders, Fragment Shaders y Geometry Shaders.

La clase [`GLSLSource`](https://reference.aspose.com/3d/net/aspose.threed.render/glslsource) le dice al renderizador, el código fuente es para el lenguaje de sombreado OpenGL, se puede compilar a la clase [`ShaderProgram`](https://reference.aspose.com/3d/net/aspose.threed.render/shaderprogram). La clase [`ShaderVariable`](https://reference.aspose.com/3d/net/aspose.threed.render/shadervariable) define las variables utilizadas en el shader. La clase `VariableSemantic` se usa para identificar la semántica de la variable de sombreado, Aspose.3D El renderizador preparará automáticamente los valores de la variable de sombreado según la semántica.
###  **Muestra de programación para Shader**
Este ejemplo de código inicializa el renderizador y el sombreador para la cuadrícula. Puede descargar el proyecto de trabajo completo de este ejemplo desde [Aquí](https://github.com/aspose-3d/Aspose.3D-for-.NET/tree/master/HardwareBasedRendering).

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
###  **Muestra de programación para el búfer y el estado de renderización**
Este ejemplo de código inicializa el búfer y el estado de procesamiento para la cuadrícula.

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
