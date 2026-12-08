---
title: Lancer et recevoir des ombres sur les géométries 3D
type: docs
weight: 10
url: /fr/python-net/cast-and-receive-shadows-on-3d-geometries/
description: Généralement, certains formats de fichiers 3D peuvent stocker des paramètres liés à l'ombre dans la géométrie comme FBX. En utilisant Aspose.3D for Python via .NET, les développeurs peuvent rendre une image en cartographiant les ombres du point de vue d'une source de lumière. La qualité d'image dépend de la source lumineuse, de l'angle d'élévation et de la distance entre la caméra et les objets géométriques.
---
{{% alert color="warning" %}}

**Limitation de la roue Python :** le rendu vers un fichier image nécessite la `libSkiaSharp` native, que la roue Python Linux ne livre pas actuellement — la dernière étape d'encodage de l'image échoue avec `DllNotFoundException` (voir la note de la page [données de pixels](/3d/python-net/access-pixel-data-in-texturedata/)). Le rendu dans une `TextureData` fonctionne par le chemin en mémoire.

{{% /alert %}}

{{% alert color="primary" %}}

Généralement, certains formats de fichiers 3D peuvent stocker des paramètres liés à l'ombre dans la géométrie comme FBX. En utilisant [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/), les développeurs peuvent rendre une image en cartographiant les ombres du point de vue d'une source de lumière. La qualité d'image dépend de la source lumineuse, de l'angle d'élévation et de la distance entre la caméra et les objets géométriques.

{{% /alert %}}
##  **Cast et recevoir de l'ombre**
Par défaut, tous les objets de la scène projettent des ombres à partir d'une source lumineuse. Les développeurs peuvent également recevoir des ombres par objet dans la surface de l'objet. Cet exemple de code révèle comment définir la position de la lumière et des objets de l'appareil photo. Il crée également un plan et place trois objets avec des couleurs et des paramètres d'ombre différents.

Toutes les géométries ont `cast_shadows = True` et `receive_shadows = True`, les ombres de la boîte rouge et du tore coulées sur le plan, la boîte rouge ne recevra pas d'ombres et la boîte bleue ne jettera pas d'ombres.
###  **Échantillon de programmation**
Cet exemple de code jette et reçoit des ombres sur les géométries 3D.

{{< highlight "python" >}}
from aspose.threed import Scene, ImageRenderOptions
from aspose.threed.entities import Camera, Light, Mesh, Plane, Torus, Box
from aspose.threed.shading import PhongMaterial
from aspose.threed.utilities import Vector2, Vector3

scene = Scene()
camera = Camera()
camera.near_plane = 0.1
scene.root_node.create_child_node("camera", camera)
light = Light()
light.near_plane = 0.1
light.cast_shadows = True
light.color = Vector3(1.0, 1.0, 1.0)
light_node = scene.root_node.create_child_node("light", light)
light_node.transform.translation = Vector3(9.4785, 5.0, 3.18)
light.look_at = Vector3(0.0, 0.0, 0.0)
light.falloff = 90.0

# Create a plane
plane_material = PhongMaterial()
plane_material.diffuse_color = Vector3(1.0, 0.549, 0.039)
plane = scene.root_node.create_child_node("plane", Plane(20.0, 20.0))
plane.material = plane_material
plane.transform.translation = Vector3(0.0, 0.0, 0.0)

# Create a torus for casting shadows
torus_material = PhongMaterial()
torus_material.diffuse_color = Vector3(1.0, 0.973, 0.863)
torus_mesh = Torus().to_mesh()
torus = scene.root_node.create_child_node("torus", torus_mesh)
torus.material = torus_material
torus.transform.translation = Vector3(2.0, 1.0, 1.0)

# Create a blue box that won't cast shadows
blue_material = PhongMaterial()
blue_material.diffuse_color = Vector3(0.0, 0.0, 1.0)
blue_mesh = Box().to_mesh()
blue_mesh.cast_shadows = False
blue_box = scene.root_node.create_child_node("blue box", blue_mesh)
blue_box.material = blue_material
blue_box.transform.translation = Vector3(2.0, 1.0, -1.0)

# Create a red box that won't receive shadows but casts them
red_material = PhongMaterial()
red_material.diffuse_color = Vector3(1.0, 0.0, 0.0)
red_mesh = Box().to_mesh()
red_mesh.receive_shadows = False
red_box = scene.root_node.create_child_node("red box", red_mesh)
red_box.material = red_material
red_box.transform.translation = Vector3(-2.0, 1.0, 1.0)

camera.parent_node.transform.translation = Vector3(10.0, 10.0, 10.0)
camera.look_at = Vector3(0.0, 0.0, 0.0)
opt = ImageRenderOptions()
opt.enable_shadows = True
# Render the scene into an image with shadows enabled
scene.render(camera, "CastAndReceiveShadow_out.png", Vector2(1024.0, 1024.0), "png", opt)
{{< /highlight >}}


**Render Résultat**

! [Tout le monde: image_alt_text](cast-and-receive-shadows-on-3d-geometries_1.png)
