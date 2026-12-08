---
title: Работа с цилиндром
type: docs
weight: 130
url: /ru/python-net/working-with-cylinder/
description: Aspose.3D for Python via .NET позволяет настроить Offset Top цилиндра. Для того, чтобы использовать эту функциональность, вы можете использовать свойство Offset класса Cylinder.
---
#  **Настроить офсетный топ**
Aspose.3D for Python via .NET позволяет настроить Offset Top цилиндра. Чтобы использовать эту функциональность, вы можете использовать свойство `offset` класса `Cylinder`. Следующий фрагмент кода показывает, как настроить Offset Top:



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

! [Для: имаге_альт_текст](working-with-cylinder_1.png)

На левой стороне `offset_top` установлено значение (5, 3, 0), легко увидеть, что верхняя крышка сдвинулась, и все туловище также пострадало.
#  **Настроить ShearBottom**
Aspose.3D for Python via .NET позволяет настраивать срезное дно цилиндра. Чтобы использовать эту функциональность, вы можете использовать свойство `shear_bottom` класса `Cylinder`. Следующий фрагмент кода показывает, как настроить дно сдвига:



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

! [Для: имаге_альт_текст](working-with-cylinder_2.png)

Левый цилиндр имеет от `shear_bottom` до (0, 0,83), а правый-порядковый цилиндр.
#  **Создать вентилятор-цилиндр**
Aspose.3D for Python via .NET позволяет создать цилиндр вентилятора. Чтобы использовать эту функцию, вы можете установить свойство `generate_fan_cylinder` класса `Cylinder` на `True`. Следующий фрагмент кода показывает, как использовать эту функциональность:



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

! [Для: имаге_альт_текст](working-with-cylinder_3.png)

Левый цилиндр имеет `generate_fan_cylinder = False`, а правый-`generate_fan_cylinder = True`.
