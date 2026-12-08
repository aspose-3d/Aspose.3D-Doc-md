---
title: "Läsa in och spara 3D-scener med anpassade filsystem"
type: docs
weight: 60
url: /sv/python-net/use-custom-file-systems/
description: "Aspose.3D for Python via .NET löser beroendefiler – externa buffertar, material och texturer – via ett FileSystem. Omdirigera dem till ett ZIP-arkiv, eller undertryck filåtkomst helt."
---

# **Läsa in och spara 3D-scener med anpassade filsystem**

En scen lever sällan ensam: glTF-filer refererar till en extern `buffer.bin` och texturbilder, FBX-filer kan bära texturvideor. Aspose.3D löser alla dessa **beroendefiler via ett `FileSystem`**, som läs- och sparringsalternativen tar emot genom sin egenskap `file_system`. Python-bindningen exponerar dessa fabriker:

| Fabrik | Beteende |
|---------|-----------|
| `FileSystem.create_local_file_system(dir)` | Läser/skriver verkliga filer under `dir` (standard) |
| `FileSystem.create_zip_file_system(fileName)` | Skrivskyddad åtkomst till posterna i ett ZIP-arkiv |
| `FileSystem.create_dummy_file_system()` | Saknade filer ignoreras tyst – inget läses eller skrivs |

{{% alert color="primary" %}}

Huvudscenfilen själv öppnas/sparas alltid på sökvägen du skickar till `open`/`save` – `FileSystem` täcker **beroende**filerna som laddare och exportörer läser eller skriver på vägen.

{{% /alert %}}

## **Lösa beroendefiler från ett ZIP-arkiv**

`create_zip_file_system` får ett ZIP-arkiv att fungera som beroendelager. Här ligger `.gltf`-filen på disk medan dess `buffer.bin` medföljer i `model.zip`:

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.formats import GltfLoadOptions
from aspose.threed.utilities import FileSystem

opt = GltfLoadOptions()
opt.file_system = FileSystem.create_zip_file_system("model.zip")
scene = Scene()
scene.open("model.gltf", opt)
# the buffer was read from the archive, not from disk
print(len(scene.root_node.child_nodes), "entities loaded")
{{< /highlight >}}

## **Undertrycka all filåtkomst**

I servermiljöer får inläsning av en opålitlig scen inte kunna läsa godtyckliga sökvägar. Det dummy-filsystemet gör att varje beroendesökning misslyckas harmlöst – en sparning som skulle ha producerat externa filer skriver bara huvudfilen:

{{< highlight "python" >}}
from aspose.threed import Scene, FileFormat
from aspose.threed.entities import Box
from aspose.threed.formats import GltfSaveOptions
from aspose.threed.utilities import FileSystem

save_opt = GltfSaveOptions(FileFormat.GLTF2)
save_opt.file_system = FileSystem.create_dummy_file_system()
scene = Scene(Box().to_mesh())
scene.save("probe.gltf", save_opt)  # buffer.bin is not written anywhere
{{< /highlight >}}
