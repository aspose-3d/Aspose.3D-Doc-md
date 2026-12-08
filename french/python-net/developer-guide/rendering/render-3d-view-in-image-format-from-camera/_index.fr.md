---
title: "Rendre une vue 3D au format image depuis une caméra"
type: docs
weight: 50
url: /fr/python-net/render-3d-view-in-image-format-from-camera/
description: "Avec Aspose.3D for Python via .NET, les développeurs peuvent effectuer le rendu d'une image pour voir une image réaliste du modèle 3D — avec ou sans arrière-plan amélioré, textures et ombres — et ajuster la taille de l'image."
---

{{% alert color="warning" %}}

**Limitation de la roue Python :** le rendu vers un fichier image nécessite la `libSkiaSharp` native, que la roue Python Linux ne livre pas actuellement — la dernière étape d'encodage de l'image échoue avec `DllNotFoundException` (voir la note de la page [données de pixels](/3d/fr/python-net/access-pixel-data-in-texturedata/)). Le rendu dans une `TextureData` fonctionne par le chemin en mémoire.

{{% /alert %}}

{{% alert color="primary" %}}

Avec [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/), les développeurs peuvent effectuer le rendu d'une image pour voir une image réaliste du modèle 3D — avec ou sans arrière-plan amélioré, textures et ombres — et ajuster la taille de l'image.

{{% /alert %}}
##  **Prendre une photo du modèle 3D depuis la caméra**
La méthode `render` exposée par la classe [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) permet de prendre une photo depuis la caméra active. Les développeurs peuvent également utiliser plusieurs moyens différents pour naviguer et positionner la caméra dans la scène. Dans cet exemple de code, nous créons une caméra en position (10,10,10) dans une scène 3D existante, orientée vers le point d'origine pour le rendu.

Les options de rendu acceptent la couleur d'arrière-plan sous forme de `Vector3` avec des composantes RVB dans la plage 0..1, la taille de sortie sous forme de `Vector2`, et le format d'image sous forme de chaîne comme `"png"` :

{{< highlight "python" >}}
from aspose.threed import ImageRenderOptions, Scene
from aspose.threed.entities import Camera
from aspose.threed.utilities import Vector2, Vector3

# Load scene from file
scene = Scene.from_file("camera.usdz")
# Create a camera at (10,10,10) and look at the origin point for rendering,
# It must be attached to the scene before render
camera = Camera()
scene.root_node.create_child_node("camera", camera)
camera.parent_node.transform.translation = Vector3(10.0, 10.0, 10.0)
camera.look_at = Vector3(0.0, 0.0, 0.0)
# Specify the image render option
opt = ImageRenderOptions()
# Set the background color, RGB components in the 0..1 range
opt.background_color = Vector3(0.941, 0.973, 1.0)
# Tells renderer where the it can find textures
opt.asset_directories.append("textures")
# Turn on shadow
opt.enable_shadows = True
# Render the scene in given camera's perspective into specified png file with size 1024x1024
scene.render(camera, "Render3DModelImageFromCamera.png", Vector2(1024.0, 1024.0), "png", opt)
{{< /highlight >}}

Vous pouvez également effectuer le rendu dans une `TextureData` en mémoire plutôt que dans un fichier, ce qui permet de post-traiter ou d'intégrer l'image rendue sans toucher au disque :

{{< highlight "python" >}}
from aspose.threed.render import PixelFormat, TextureData

# Render into a TextureData with the R8G8B8A8 pixel format
bitmap = TextureData(1024, 1024, PixelFormat.R8G8B8A8)
scene.render(camera, bitmap, opt)
{{< /highlight >}}

{{% alert color="primary" %}}

Le rendu utilise l'API graphique Vulkan — un pilote Vulkan fonctionnel doit être disponible sur la machine où le rendu s'exécute.

{{% /alert %}}
