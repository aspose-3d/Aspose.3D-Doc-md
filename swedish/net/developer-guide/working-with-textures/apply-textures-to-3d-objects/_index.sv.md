---
title: Applicera texturer på 3D-objekt
type: docs
weight: 10
url: /sv/net/apply-textures-to-3d-objects/
description: "Aspose.3D for .NET låter dig binda texturbilder till materialplatser — en textur refererar till en extern bildfil och glTF 2.0-export kan bädda in alla externa tillgångar i en enda självtillräcklig fil."
---

# **Applicera texturer på 3D-objekt**

Ett material definierar hur en yta reagerar på ljus, och texturerna bundna till materialens platser tillhandahåller de faktiska bilderna — diffus färg, spekularhöjdpunkter, normal maps osv. Aspose.3D representerar en texturbild med klassen `Texture`; den refererar till en extern bildfil och geometrin hänvisar till texturen via materialet den är bunden till.

## **Tilldela en diffus textur**

Detta kodexempel skapar en låda, tilldelar den ett texturerat `LambertMaterial` och sparar scenen som FBX:

{{< highlight "csharp" >}}
Scene scene = new Scene();
var box = scene.RootNode.CreateChildNode("box", new Box());

// Create the material and the texture, the texture references an external image file
LambertMaterial mat = new LambertMaterial();
Texture tex = new Texture();
tex.Name = "crate";
tex.FileName = "crate.png";
// Assign the texture to the diffuse slot of the material
mat.SetTexture(Material.MapDiffuse, tex);

// Bind the material to the node's entity
box.Material = mat;

// Save the scene, the FBX file references the image file
scene.Save("textured.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

`Material.MapDiffuse` är ett av de fördefinierade platsnamnen — klassen definierar även `MapSpecular`, `MapEmissive`, `MapAmbient` och `MapNormal`. Platser som ett format saknar inbyggd representation för översätts eller släpps av exportören vid sparande.

## **Läsa en materials texturplatser**

En `Material` kan itereras för att inspektera de bundna texturplatserna — varje `TextureSlot` exponerar platsnamnet och texturen:

{{< highlight "csharp" >}}
foreach (var slot in (LambertMaterial)box.Material)
{
    Console.WriteLine("Slot {0}: {1}", slot.SlotName, slot.Texture.Name);
}
{{< /highlight >}}

Exempelmaterialet skriver ut sin diffusplats:

```
Slot DiffuseColor: crate
```

`Material.GetTexture(slotName)` returnerar texturen för en enskild plats direkt.

## **Bädda in texturer i en enda glTF-fil**

glTF 2.0-export kan bädda in alla externa tillgångar som base64-data-URI:er och producera en enda självtillräcklig fil — ställ in `EmbedAssets` på `GltfSaveOptions`:

{{< highlight "csharp" >}}
var gltfOpt = new GltfSaveOptions(FileFormat.GLTF2);
gltfOpt.EmbedAssets = true;
scene.Save("textured.gltf", gltfOpt);
{{< /highlight >}}
