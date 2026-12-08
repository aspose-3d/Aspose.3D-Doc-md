---
title: Hardware basiertes Rendern von 3D Geometrie
type: docs
weight: 30
url: /de/python-net/hardware-based-rendering-of-3d-geometry/
description: Mit Aspose.3D for Python via .NET API können Entwickler die GPU (Grafik verarbeitung einheit) programmieren und die Grafik hardware zum Rendern von 3D Geometrie anstelle der Pipeline mit festen Funktionen einrichten.
---
{{% alert color="primary" %}}

Mit [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) API können Entwickler die GPU (Grafik verarbeitung einheit) programmieren und die Grafik hardware zum Rendern von 3D Geometrie anstelle der Pipeline mit festen Funktionen einrichten. In diesem Artikel konzentrieren wir uns auf hardware basiertes Rendering mit [OpenGL 4.0](https://www.opengl.org/sdk/docs/man/html/glEnable.xhtml), [DirectX 11](https://msdn.microsoft.com/en-us/library/windows/desktop/hh404489\(v=vs.85\).aspx), [DirectX 9](https://msdn.microsoft.com/en-us/library/windows/desktop/bb147327\(v=vs.85\).aspx) und [Vulkan](https://www.khronos.org/registry/vulkan/specs/1.0/xhtml/vkspec.html#VkPipelineRasterizationStateCreateInfo).

{{% /alert %}}
##  **Hardware erstellen und eine 3D-Geometrie auszahlen**
Um eine 3D-Geometrie zu rendern, sind ein Shader, Puffer und ein Render zustand erforderlich. Keiner von ihnen kann ohne einander arbeiten.

- **Puffer**-Dreiecks listen sind einzelne Dreiecke, die in einem Array angegeben sind, das manchmal als Puffer bezeichnet wird. In einer Dreiecks liste wird jedes Dreieck einzeln angegeben. Punkte eines Dreiecks können mithilfe von Indizes gemeinsam genutzt werden, um die Datenmenge zu reduzieren, die an die Grafik hardware übergeben werden muss.
- **Shader**-Es definiert, wie man die Dreiecke aus dem Weltall in den Bildschirm raum transform iert und die endgültige Pixel farbe in der GPU-Seite berechnet
- **Render Staaten**-Es bietet Parameter für die GPU, um die Dreiecke in Pixel zu rastern.

{{% alert color="primary" %}}

Wir haben ein Demo-Projekt vorbereitet. Bitte beziehen Sie sich auf [Diese Download-URL](https://github.com/aspose-3d/Aspose.3D-for-.NET/tree/master/HardwareBasedRendering).

{{% /alert %}}

Die OpenGL Shading Language (GLSL) ist die Standard-Schattierung sprache auf hoher Ebene für die OpenGL-Grafik API. Es werden häufig drei Shader-Typen verwendet: Vertex-Shader, Fragment-Shader und Geometry-Shader.

Die [`GLSLSource`](https://reference.aspose.com/3d/net/aspose.threed.render/glslsource)-Klasse teilt dem Renderer mit, dass der Quellcode für die OpenGL-Shading-Sprache gilt und zu einer [`ShaderProgram`](https://reference.aspose.com/3d/net/aspose.threed.render/shaderprogram)-Klasse kompiliert werden kann. Die [`ShaderVariable`](https://reference.aspose.com/3d/net/aspose.threed.render/shadervariable)-Klasse definiert die im Shader verwendeten Variablen. Die `VariableSemantic`-Klasse wird verwendet, um die semantische Aspose der Shader-Variable zu identifizieren. 3D Renderer bereitet automatisch Shader-Variablen werte vor, die von der Semantik abhängen.
###  **Programmier probe für Shader**
Dieses Code beispiel initial isiert Renderer und Shader für das Raster. Sie können das komplette Arbeits projekt dieses Beispiels von [Hier](https://github.com/aspose-3d/Aspose.3D-for-.NET/tree/master/HardwareBasedRendering) herunter laden.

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
###  **Programmier probe für den Puffer-und Render zustand**
Dieses Code beispiel initial isiert den Puffer-und Render zustand für das Raster.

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
