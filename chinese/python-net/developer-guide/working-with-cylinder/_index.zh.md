---
title: 与气缸一起工作
type: docs
weight: 130
url: /zh/python-net/working-with-cylinder/
description: Aspose.3D for Python via .NET 允许自定义圆柱体的偏移顶部。为了使用此功能，可以使用Cylinder类的Offset属性。
---
#  **自定义偏移顶部**
Aspose.3D for Python via .NET 允许自定义圆柱体的偏移顶部。为了使用此功能，您可以使用 `Cylinder` 类的 `offset` 属性。以下代码段显示了如何自定义偏移顶部:



{{< highlight "python" >}}
from aspose.threed import FileFormat, Scene
from aspose.threed.entities import Cylinder
from aspose.threed.utilities import Vector3

#  Create a scene
scene = Scene()
#  Initialize cylinder
cylinder1 = Cylinder()
cylinder1.radius_bottom = 2.0
cylinder1.radius_top = 2.0
cylinder1.height = 10.0
cylinder1.radial_segments = 20
cylinder1.height_segments = 1
#  Set OffsetTop
cylinder1.offset_top = Vector3(5.0, 3.0, 0.0)
#  Create ChildNode
scene.root_node.create_child_node(cylinder1).transform.translation = Vector3(10.0, 0.0, 0.0)
#  Initialize second cylinder without customized OffsetTop
cylinder2 = Cylinder()
cylinder2.radius_bottom = 2.0
cylinder2.radius_top = 2.0
cylinder2.height = 10.0
cylinder2.radial_segments = 20
cylinder2.height_segments = 1
#  Create ChildNode
scene.root_node.create_child_node(cylinder2)
#  Save
scene.save("CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONT_OBJ)
{{< /highlight >}}

![todo: 图像 _ alt_text](working-with-cylinder_1.png)

左边的 `offset_top` 设置为 (5，3，0)，很容易看到顶帽已经移动，整个躯干也受到影响。
#  **自定义剪切底部**
Aspose.3D for Python via .NET 允许自定义圆柱体的剪切底部。为了使用此功能，您可以使用 `Cylinder` 类的 `shear_bottom` 属性。以下代码段显示了如何自定义剪切底部:



{{< highlight "python" >}}
from aspose.threed import FileFormat, Scene
from aspose.threed.entities import Cylinder
from aspose.threed.utilities import Vector2, Vector3

#  Create a scene
scene = Scene()
#  Create cylinder 1
cylinder1 = Cylinder()
cylinder1.radius_bottom = 2.0
cylinder1.radius_top = 2.0
cylinder1.height = 10.0
cylinder1.radial_segments = 20
cylinder1.height_segments = 1
#  Customized shear bottom for cylinder 1
cylinder1.shear_bottom = Vector2(0.0, 0.83)
#  Add cylinder 1 to scene
scene.root_node.create_child_node(cylinder1).transform.translation = Vector3(10.0, 0.0, 0.0)
#  Create cylinder 2
cylinder2 = Cylinder()
cylinder2.radius_bottom = 2.0
cylinder2.radius_top = 2.0
cylinder2.height = 10.0
cylinder2.radial_segments = 20
cylinder2.height_segments = 1
#  Add cylinder to without a ShearBottom to the scene
scene.root_node.create_child_node(cylinder2)
#  Save scene
scene.save("CustomizedShearBottomCylinder.obj", FileFormat.WAVEFRONT_OBJ)
{{< /highlight >}}

![todo: 图像 _ alt_text](working-with-cylinder_2.png)

左侧圆柱体有 `shear_bottom` 到 (0，0.83)，而右侧圆柱体是一个有序圆柱体。
#  **创建风扇气缸**
Aspose.3D for Python via .NET 允许创建一个风扇圆柱体。为了使用此功能，您可以将 `Cylinder` 类的 `generate_fan_cylinder` 属性设置为 `True`。以下代码段显示了如何使用此功能:



{{< highlight "python" >}}
from aspose.threed import FileFormat, Scene
from aspose.threed.entities import Cylinder
from aspose.threed.utilities import MathUtils, Vector3

#  Create a Scene
scene = Scene()
#  Create a cylinder
fan = Cylinder()
fan.radius_bottom = 2.0
fan.radius_top = 2.0
fan.height = 10.0
fan.radial_segments = 20
fan.height_segments = 1
#  Set GenerateGanCylinder to True
fan.generate_fan_cylinder = True
#  Set ThetaLength
fan.theta_length = MathUtils.to_radian(270.0)
#  Create ChildNode
scene.root_node.create_child_node(fan).transform.translation = Vector3(10.0, 0.0, 0.0)
#  Create a cylinder without a fan
nonfan = Cylinder()
nonfan.radius_bottom = 2.0
nonfan.radius_top = 2.0
nonfan.height = 10.0
nonfan.radial_segments = 20
nonfan.height_segments = 1
#  Set GenerateGanCylinder to False
nonfan.generate_fan_cylinder = False
#  Set ThetaLengeth
nonfan.theta_length = MathUtils.to_radian(270.0)
#  Create ChildNode
scene.root_node.create_child_node(nonfan)
#  Save scene
scene.save("CreateFanCylinder.obj", FileFormat.WAVEFRONT_OBJ)
{{< /highlight >}}

![todo: 图像 _ alt_text](working-with-cylinder_3.png)

左侧气缸有 `generate_fan_cylinder = False`，右侧气缸有 `generate_fan_cylinder = True`。
