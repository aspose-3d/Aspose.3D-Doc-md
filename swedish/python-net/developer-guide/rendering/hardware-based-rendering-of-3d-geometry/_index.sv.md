---
title: Hårdvarubaserad hyllning av 3D Geometria
type: docs
weight: 30
url: /sv/python-net/hardware-based-rendering-of-3d-geometry/
description: Genom att använda Aspose.3D for Python via .NET API, kan utvecklare programmera GPU (grafikbehandlingsenheten) och ställa in grafik hårdvara för att visa 3D geometri istället för den fasta funktionspipelinen
---
{{% alert color="primary" %}}

Genom att använda [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) API, kan utvecklare programmera GPU (grafikbehandlingsenheten) och ställa in grafik hårdvara för att visa 3D geometri istället för den fasta funktionspipelinen I den här artikeln fokuserar vi på hårdvarabaserad rendering med [OpenGL 4. 0](https://www.opengl.org/sdk/docs/man/html/glEnable.xhtml), [DirectX 11](https://msdn.microsoft.com/en-us/library/windows/desktop/hh404489\(v=vs.85\). aspx), [DirectX 9](https://msdn.microsoft.com/en-us/library/windows/desktop/bb147327\(v=vs.85\). aspx) och [Vulkan Ordförande](https://www.khronos.org/registry/vulkan/specs/1.0/xhtml/vkspec.html#VkPipelineRasterizationStateCreateInfo).

{{% /alert %}}
##  **Skapa hårdvara och renter a 3D Geometria**
För att visa en 3D- geometri krävs en skuggar, buffertar och renderingstillstånd. Ingen av dem kan arbeta utan varandra.

- **Buffertar**- Triangellistor är enskilda trianglar som anges i ett matris som ibland kallas buffert. I en triangellista, varje triangel anges individuellt. Punkter i en triangel kan delas genom att använda index för att minska mängden data som måste skickas till grafik maskinvaran.
- **Skuggar**- Det definierar hur man omvandlar trianglar från världsutrymme till skärm och beräknar den slutliga pixelfärgen i GPU sidan
- **Render stater**- Det ger parametrar för GPU att rasterisera trianglarna i pixlar.

{{% alert color="primary" %}}

Vi har förberett ett demoprojekt. Se [Den här webbadressen för nedladdning](https://github.com/aspose-3d/Aspose.3D-for-.NET/tree/master/HardwareBasedRendering).

{{% /alert %}}

OpenGL-skuggande språk (GLSL) är det standardiserade språket på hög nivå för OpenGL-grafiken API. Det finns tre skugga typer som vanligen används: Vertex Shaders, Fragment Shaders och Geometri Shaders.

[`GLSLSource`](https://reference.aspose.com/3d/net/aspose.threed.render/glslsource) klassen talar om för renderare, källkoden är för OpenGL- skuggningsspråk, den kan kompileras till [`ShaderProgram`](https://reference.aspose.com/3d/net/aspose.threed.render/shaderprogram) klass. [`ShaderVariable`](https://reference.aspose.com/3d/net/aspose.threed.render/shadervariable)-klassen definierar de variabler som används i skuggarn. Klassen `VariableSemantic` används för att identifiera skuggarvariablens semantiska, Aspose. 3D renderare förbereder automatiskt skuggarvariabelvärden beror på semantiken.
###  **Programmeringsprov för skuggar**
Det här kodexemplet initierar renderare och Shader för rutnätet. Du kan ladda ner komplett arbetsprojekt med detta exempel från [Här](https://github.com/aspose-3d/Aspose.3D-for-.NET/tree/master/HardwareBasedRendering).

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
###  **Programmeringsprov för buffert- och rendertillstånden**
Det här kodexemplet initierar bufferten och renderingstillståndet för rutnätet.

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
