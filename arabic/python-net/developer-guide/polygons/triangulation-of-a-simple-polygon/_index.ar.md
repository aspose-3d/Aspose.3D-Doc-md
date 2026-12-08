---
title: Riالشغب من Simple olyأوليغون
type: docs
weight: 30
url: /ar/python-net/triangulation-of-a-simple-polygon/
description: Using Aspose.3D for Python via .NET API, developers can triangulate a simple polygon. Any polygon can be divided into triangles. All of the operations and calculations for triangles can be piecewise applied to the polygon.
---
{{% alert color="primary" %}}

Using [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) API, developers can triangulate a simple polygon. Any polygon can be divided into triangles. All of the operations and calculations for triangles can be piecewise applied to the polygon.

{{% /alert %}}
##  **Riنضارة olyأوليغون**
يمكن للمطورين اختيار رؤوس من منطقة مضلعة ، ثم تشكيل مثلثات عن طريق استدعاء طريقة التثليث لفئة [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier) ، كل شكل من الأشكال V{1} ، V {ip} ، V{i} مع مؤشر i من 3 إلى n. فئات `Vertex` و `PolygonCanvas` في ملف `Triangulate/PolygonCanvas.py` ضمن التطبيق التجريبي (الاسم: التثليث) توضح طريقة تثليث مضلع باستخدام Aspose.3D API.

{{% alert color="primary" %}}

قمنا بإعداد مشروع تجريبي. يرجى الرجوع إلى [هذا URL](https://github.com/aspose-3d/Aspose.3D-for-.NET/tree/master/Demos).

{{% /alert %}}
###  **Pروغرامينغ ple وافرة لتشنج T**
هذا المثال البرمجي يختار الرؤوس من منطقة مضلعة ، ثم تطبيق خوارزمية لإنشاء مثلثات. يمكنك تنزيل مشروع العمل الكامل لهذا المثال من [هنا](https://github.com/aspose-3d/Aspose.3D-for-.NET/).

{{< highlight "python" >}}
from aspose.threed.entities import PolygonModifier
from aspose.threed.utilities import Vector4

# Create the vertices of a simple polygon, a square with a notch
polygon = [
    Vector4(0.0, 0.0, 0.0),
    Vector4(4.0, 0.0, 0.0),
    Vector4(4.0, 1.0, 0.0),
    Vector4(2.0, 1.0, 0.0),
    Vector4(2.0, 2.0, 0.0),
    Vector4(0.0, 2.0, 0.0),
]
# Triangulate the polygon into triangles
triangles = PolygonModifier.triangulate(polygon)
print("The polygon is triangulated into {} triangles".format(len(triangles)))
{{< /highlight >}}
