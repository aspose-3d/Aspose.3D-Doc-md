---
title: Working with VRML Format
type: docs
weight: 120
url: /python-net/working-with-vrml-format/
description: Aspose.3D for Python via .NET allows working with VRML version 1.0. VRML file format has been added to the FileFormat class. Aspose.3D can auto detect the format, so the FileFormat is usually ignored in Open method. The following code snippet shows how open VRML file format.
---

{{% alert color="warning" %}}

**Python wheel limitation:** the VRML importer is not currently registered in the Python wheel — opening a `.wrl` file fails with `Can't handle this file format` from Python (the .NET/Java APIs open it fine).

{{% /alert %}}

{{% alert color="primary" %}} 

This feature is supported by version 19.4 or greater.

{{% /alert %}} 
# **Open VRML File Format**
Aspose.3D for Python via .NET allows working with VRML version 1.0. `VRML` file format has been added to the `FileFormat` class. Aspose.3D can auto detect the format, so to `FileFormat` is usually ignored in `open` method. The following code snippet shows how open VRML file format.

{{< highlight "python" >}}
from aspose.threed import Scene

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Create a Scene
scene = Scene()
#  Open Virtual Reality Modeling Language (VRML) file format
scene.open("test.wrl")
{{< /highlight >}}
