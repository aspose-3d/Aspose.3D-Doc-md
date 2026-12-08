---
title: Arbeiten mit Zylinder
type: docs
weight: 130
url: /de/python-net/working-with-cylinder/
description: Aspose.3D for Python via .NET ermöglicht das Anpassen von Offset Top eines Zylinders. Um diese Funktional ität zu nutzen, können Sie die Offset-Eigenschaft der Cylinder-Klasse verwenden.
---
#  **Offset-Top anpassen**
Aspose.3D for Python via .NET ermöglicht das Anpassen von Offset Top eines Zylinders. Um diese Funktional ität nutzen zu können, können Sie die Eigenschaft `offset` der `Cylinder`-Klasse verwenden. Das folgende Code-Snippet zeigt, wie Offset Top angepasst wird:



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

! [Todo: image_alt_text](working-with-cylinder_1.png)

Der linke hat `offset_top` auf (5, 3, 0). Es ist leicht zu sehen, dass sich die obere Kappe bewegt hat und auch der gesamte Torso betroffen ist.
#  **Shear Bottom anpassen**
Aspose.3D for Python via .NET ermöglicht die Anpassung des Scher bodens eines Zylinders. Um diese Funktional ität nutzen zu können, können Sie die Eigenschaft `shear_bottom` der `Cylinder`-Klasse verwenden. Das folgende Code-Snippet zeigt, wie Shear Bottom angepasst wird:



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

! [Todo: image_alt_text](working-with-cylinder_2.png)

Der linke Zylinder hat `shear_bottom` bis (0, 0.83), während der rechte ein Ordnungszylinder ist.
#  **Lüfter zylinder erstellen**
Aspose.3D for Python via .NET ermöglicht die Erstellung eines Lüfter zylinders. Um diese Funktional ität nutzen zu können, können Sie die Eigenschaft `generate_fan_cylinder` der Klasse `Cylinder` auf `True` festlegen. Das folgende Code-Snippet zeigt, wie diese Funktional ität verwendet wird:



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

! [Todo: image_alt_text](working-with-cylinder_3.png)

Der linke Zylinder hat `generate_fan_cylinder = False` und der rechte hat `generate_fan_cylinder = True`.
