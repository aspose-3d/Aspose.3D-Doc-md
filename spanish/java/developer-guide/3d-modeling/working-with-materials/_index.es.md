---
title: "Trabajar con materiales"
type: docs
weight: 40
url: /es/java/working-with-materials/
description: "Aspose.3D for Java permite adjuntar a los nodos de la escena materiales Lambert, Phong y de renderizado físico (PBR), convertir materiales clásicos a PBR y guardarlos en formatos compatibles con PBR como glTF 2.0."
---

# **Trabajar con materiales**

Un material define cómo reacciona una superficie a la luz. Aspose.3D incluye dos materiales de sombreado clásicos — `LambertMaterial` (solo difusa) y `PhongMaterial` (añade brillos especulares y brillo) — además de un material físico `PbrMaterial` usado por formatos modernos como glTF 2.0.

Los materiales se adjuntan al nodo que porta la geometría:

{{< highlight "java" >}}
Scene scene = new Scene();
Node box = scene.getRootNode().createChildNode("box", new Box());

// A Phong material, the diffuse color components are in the 0..1 range
PhongMaterial phong = new PhongMaterial();
phong.setDiffuseColor(new Vector3(1, 0.549, 0.039));
phong.setSpecularColor(new Vector3(0.2, 0.2, 0.2));
phong.setShininess(32);
box.setMaterial(phong);

scene.save("phong.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

## **Materiales de renderizado físico (PBR)**

`PbrMaterial` sigue el modelo metallic-roughness: un color base `Albedo`, un `MetallicFactor` (0 = dieléctrico, 1 = metal) y un `RoughnessFactor` (0 = espejo, 1 = totalmente rugoso). Cada una de las conocidas ranuras de texturas PBR — albedo, normal, occlusion, emissive, metallic-roughness — se expone como propiedad:

{{< highlight "java" >}}
Scene scene = new Scene();
Node box = scene.getRootNode().createChildNode("box", new Box());

PbrMaterial pbr = new PbrMaterial();
pbr.setAlbedo(new Vector3(1, 0.549, 0.039));
pbr.setMetallicFactor(0.2);
pbr.setRoughnessFactor(0.6);

box.setMaterial(pbr);
// glTF 2.0 is the native format for PBR materials
scene.save("pbr.glb", FileFormat.GLTF2);
{{< /highlight >}}

El archivo glTF exportado contiene la definición de material estándar `pbrMetallicRoughness`, por lo que la escena se renderiza de forma idéntica en cualquier visor compatible con glTF.

## **Convertir un material clásico a PBR**

`PbrMaterial.fromMaterial` convierte un material clásico en un material PBR: el color difuso se convierte en el albedo:

{{< highlight "java" >}}
LambertMaterial lambert = new LambertMaterial();
lambert.setDiffuseColor(new Vector3(0.8, 0.4, 0.2));

PbrMaterial converted = PbrMaterial.fromMaterial(lambert);
Vector3 albedo = converted.getAlbedo();
System.out.println("converted albedo: " + albedo.x + " " + albedo.y + " " + albedo.z); // 0.8 0.4 0.2
{{< /highlight >}}
