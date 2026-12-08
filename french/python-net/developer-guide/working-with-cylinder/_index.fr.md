---
title: Travailler avec le cylindre
type: docs
weight: 130
url: /fr/python-net/working-with-cylinder/
description: Aspose.3D for Python via .NET permet de personnaliser Offset Top d'un cylindre. Pour utiliser cette fonctionnalité, vous pouvez utiliser la propriété Offset de la classe Cylinder.
---
#  **Personnaliser le haut offset**
Aspose.3D for Python via .NET permet de personnaliser Offset Top d'un cylindre. Pour utiliser cette fonctionnalité, vous pouvez utiliser la propriété `offset` de la classe `Cylinder`. L'extrait de code suivant montre comment personnaliser Offset Top:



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

! [Tout le monde: image_alt_text](working-with-cylinder_1.png)

Celui de gauche a `offset_top` réglé sur (5, 3, 0), il est facile de voir que le capuchon supérieur a été déplacé et que tout le torse est également affecté.
#  **Personnaliser ShearBottom**
Aspose.3D for Python via .NET permet de personnaliser le fond de cisaillement d'un cylindre. Pour utiliser cette fonctionnalité, vous pouvez utiliser la propriété `shear_bottom` de la classe `Cylinder`. L'extrait de code suivant montre comment personnaliser Shear Bottom:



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

! [Tout le monde: image_alt_text](working-with-cylinder_2.png)

Le cylindre de gauche a `shear_bottom` à (0, 0.83) tandis que celui de droite est un cylindre ordinal.
#  **Créer un ventilateur-cylindre**
Aspose.3D for Python via .NET permet de créer un cylindre de ventilateur. Pour utiliser cette fonctionnalité, vous pouvez définir la propriété `generate_fan_cylinder` de la classe `Cylinder` à `True`. L'extrait de code suivant montre comment utiliser cette fonctionnalité:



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

! [Tout le monde: image_alt_text](working-with-cylinder_3.png)

Le cylindre de gauche a `generate_fan_cylinder = False` et le droit a `generate_fan_cylinder = True`.
