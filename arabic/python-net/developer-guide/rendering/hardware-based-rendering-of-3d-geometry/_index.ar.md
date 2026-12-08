---
title: تقديم قائم على الأجهزة بقيمة 3D هندسة
type: docs
weight: 30
url: /ar/python-net/hardware-based-rendering-of-3d-geometry/
description: Using Aspose.3D for Python via .NET API, developers can program the GPU (graphics processing unit) and setup the graphics hardware for rendering 3D geometry instead of the fixed function pipeline. 
---
{{% alert color="primary" %}}

Using [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) API, developers can program the GPU (graphics processing unit) and setup the graphics hardware for rendering 3D geometry instead of the fixed function pipeline. In this article, we focus on hardware-based rendering using [OpenGL 4.0](https://www.opengl.org/sdk/docs/man/html/glEnable.xhtml), [DirectX 11](https://msdn.microsoft.com/en-us/library/windows/desktop/hh404489\(v=vs.85\).aspx), [DirectX 9](https://msdn.microsoft.com/en-us/library/windows/desktop/bb147327\(v=vs.85\).aspx) and [Vulkan](https://www.khronos.org/registry/vulkan/specs/1.0/xhtml/vkspec.html#VkPipelineRasterizationStateCreateInfo).

{{% /alert %}}
##  **إنشاء الأجهزة وتقديم هندسة 3D**
مطلوب تقديم شكل هندسي 3D ، تظليل ، مخازن وحالة تقديم. لا يمكن لأي منهم العمل دون الآخر.

- **Uuffers**-قوائم riangle Tهي مثلثات فردية محددة في صفيف يشار إليها أحيانا باسم المخزن المؤقت. In قائمة مثلث ، يتم تحديد كل مثلث بشكل فردي. يمكن مشاركة oinللمثلث باستخدام مؤشرات لتقليل كمية البيانات التي يجب تمريرها إلى أجهزة الرسومات.
- **Sهادرز**-It يحدد كيفية تحويل المثلثات من الفضاء العالمي إلى مساحة الشاشة وحساب لون بكسل النهائي في الجانب GPU
- **Render تيتس**-يوفر It المعلمات ل GPraraالمثلثات إلى بكسل.

{{% alert color="primary" %}}

قمنا بإعداد مشروع تجريبي. يرجى الرجوع إلى [هذا تحميل URL](https://github.com/aspose-3d/Aspose.3D-for-.NET/tree/master/HardwareBasedRendering).

{{% /alert %}}

لغة تظليل OpenGL (GLSL) هي لغة تظليل قياسية عالية المستوى لرسومات OpenGL API. هناك ثلاثة أنواع من التظليل شائعة الاستخدام: تظليل الرأس ، تظليل الشظية ، تظليل الهندسة.

فئة [`GLSLSource`](https://reference.aspose.com/3d/net/aspose.threed.render/glslsource) تخبر المستعرض ، رمز المصدر هو لغة تظليل OpenGL ، ويمكن تجميعها إلى فئة [`ShaderProgram`](https://reference.aspose.com/3d/net/aspose.threed.render/shaderprogram). تحدد فئة [`ShaderVariable`](https://reference.aspose.com/3d/net/aspose.threed.render/shadervariable) المتغيرات المستخدمة في التظليل. تُستخدم فئة `VariableSemantic` لتحديد الدلالية لمتغير التظليل ، Aspose. سيقوم المستعرض 3D بإعداد قيم متغير التظليل تلقائيًا بناءً على الدلالات.
###  **Pروغرامينغ ple وافرة ل Shader**
هذا المثال رمز تهيئة العارضين وتظليل للشبكة. يمكنك تنزيل مشروع العمل الكامل لهذا المثال من [هنا](https://github.com/aspose-3d/Aspose.3D-for-.NET/tree/master/HardwareBasedRendering).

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
###  **Pروغرامينغ ple وافرة ل Bأوفر و Render تايت**
Tله رمز المثال يبدأ المخزن المؤقت وتقديم الدولة للشبكة.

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
