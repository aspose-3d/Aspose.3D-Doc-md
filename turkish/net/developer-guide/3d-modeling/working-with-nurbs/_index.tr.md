---
title: NURBS ile çalışma
type: docs
weight: 46
url: /tr/net/working-with-nurbs/
description: "Aspose.3D for .NET, NURBS eğrileri ve yüzeyleri oluşturmanızı — tekdüze olmayan rasyonel B-spline'lar — ve bir NURBS yüzeyini dışa aktarma için poligon bir ağa tessellate etmenizi sağlar."
---

# **NURBS ile çalışma**

NURBS'ler (tekdüze olmayan rasyonel B-spline'lar), CAD sistemlerinin eğrisel geometriyi temsil etmesinin standart yoludur. Aspose.3D bunları `NurbsCurve` ve `NurbsSurface` varlıklarıyla modeller — kontrol noktaları, yön başına bir düğüm vektörü ve bir derece — ve yalnızca üçgen depolayan formatlar için bir NURBS yüzeyini poligon bir ağa tessellate edebilir.

## **Bir NURBS yüzeyi oluşturma**

Bir yüzey iki yöne ihtiyaç duyar (`U` ve `V`), her biri bir derece, bir kontrol noktası sayısı ve bir düğüm vektörü ile, artı satır bazında depolanan bir kontrol noktası ızgarası. Bu örnek, ortası bir tepe oluşturacak şekilde yükseltilmiş 3×3'lük bir ızgara oluşturur:

{{< highlight "csharp" >}}
NurbsSurface surface = new NurbsSurface();
surface.U.Degree = 2;
surface.U.Count = 3;
foreach (var k in new double[] { 0, 0, 0, 1, 1, 1 }) surface.U.KnotVectors.Add(k);
surface.V.Degree = 2;
surface.V.Count = 3;
foreach (var k in new double[] { 0, 0, 0, 1, 1, 1 }) surface.V.KnotVectors.Add(k);

// The 3x3 control point grid, raised in the middle to form a hill
for (int i = 0; i < 3; i++)
    for (int j = 0; j < 3; j++)
        surface.ControlPoints.Add(new Vector4(i * 4 - 4, (i == 1 && j == 1) ? 3 : 0, j * 4 - 4, 1));
{{< /highlight >}}

{{% alert color="primary" %}}

Knot vektörünü **genişletilmiş biçimde** sağlayın (tekrar başına bir giriş, uzunluk = kontrol noktası sayısı + derece). Benzersiz düğüm + çoğulluk depolama biçimi — STEP/IFC dosyaları tarafından kullanılır — şu anda otomatik olarak genişlemek yerine `ToMesh()`'i çökertiyor.

{{% /alert %}}

## **Bir NURBS yüzeyini ağa tessellate etme**

`ToMesh`, yüzeyi geçerli düğüm etki alanı üzerinden örnekler ve poligon bir ağ üretir — sonuç herhangi bir poligon formatına dışa aktarılır:

{{< highlight "csharp" >}}
Mesh mesh = surface.ToMesh();
Console.WriteLine("mesh: {0} control points, {1} polygons", mesh.ControlPoints.Count, mesh.Polygons.Count);
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.Save("nurbs.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}

Sahne, `NurbsSurface` varlığının kendisini de korur — NURBS'i anlayan formatlar (FBX gibi) kesin eğrisel yüzeyi depolar.

## **NURBS eğrileri**

`NurbsCurve`, tek boyutlu geometri için aynı deseni izler — kontrol noktaları, bir derece ve bir düğüm vektörü. Eğriler FBX üzerinden gidiş-dönüş yapar:

{{< highlight "csharp" >}}
NurbsCurve curve = new NurbsCurve();
curve.Degree = 2;
for (int i = 0; i < 4; i++)
    curve.ControlPoints.Add(new Vector4(i * 3, Math.Sin(i * Math.PI / 3), 0, 1));
foreach (var k in new double[] { 0, 0, 0, 1, 1, 1, 2, 2, 2 }) curve.KnotVectors.Add(k);

var scene = new Scene(curve);
scene.Save("nurbs-curve.fbx", FileFormat.FBX7400ASCII);

// the curve reloads as a NurbsCurve, not as a tessellated mesh
var back = Scene.FromFile("nurbs-curve.fbx");
Console.WriteLine(back.RootNode.ChildNodes[0].Entity.GetType().Name); // NurbsCurve
{{< /highlight >}}
