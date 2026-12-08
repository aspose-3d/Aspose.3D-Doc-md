---
title: "NURBS ile Çalışma"
type: docs
weight: 46
url: /tr/java/working-with-nurbs/
description: "Aspose.3D for Java, NURBS eğrileri ve yüzeyleri oluşturmanızı — düzensiz rasyonel B-spline'lar — ve bir NURBS yüzeyini dışa aktarma için poligon bir mesh'e tessellate etmenizi sağlar."
---

# **NURBS ile Çalışma**

NURBS (Non-Uniform Rational B-Splines), CAD sistemlerinin eğrisel geometriyi temsil etmesinin standart yoludur. Aspose.3D bunları `NurbsCurve` ve `NurbsSurface` varlıklarıyla modeller — kontrol noktaları, bir düğüm vektörü ve her yön için bir derece — ve yalnızca üçgen depolayan formatlar için bir NURBS yüzeyini poligon bir mesh'e tessellate edebilir.

## **Bir NURBS Yüzeyi Oluşturma**

Bir yüzey iki yöne ihtiyaç duyar (`U` ve `V`), her biri bir derece, bir kontrol noktası sayısı ve bir düğüm vektörüyle, ayrıca satır bazında saklanan bir kontrol noktası ızgarasıyla. Bu örnek, ortadaki noktası tepe oluşturacak şekilde yükseltilmiş bir 3×3 ızgara oluşturur:

{{< highlight "java" >}}
NurbsSurface surface = new NurbsSurface();
surface.getU().setDegree(2);
surface.getU().setCount(3);
for (double k : new double[]{0, 0, 0, 1, 1, 1}) surface.getU().getKnotVectors().add(k);
surface.getV().setDegree(2);
surface.getV().setCount(3);
for (double k : new double[]{0, 0, 0, 1, 1, 1}) surface.getV().getKnotVectors().add(k);

// The 3x3 control point grid, raised in the middle to form a hill
for (int i = 0; i < 3; i++)
    for (int j = 0; j < 3; j++)
        surface.getControlPoints().add(new Vector4(i * 4 - 4, (i == 1 && j == 1) ? 3 : 0, j * 4 - 4, 1));
{{< /highlight >}}

{{% alert color="primary" %}}

Düğüm vektörünü **genişletilmiş biçimde** sağlayın (her tekrar için bir giriş, uzunluk = kontrol noktası sayısı + derece). BENZERSIZ düğüm + çokluk depolama biçimi — STEP/IFC dosyalarının kullandığı biçim — şu anda otomatik genişletme yerine `toMesh()` metodunun çökmesine neden oluyor.

{{% /alert %}}

## **Bir NURBS Yüzeyini Mesh'e Tessellate Etme**

`toMesh`, yüzeyi geçerli düğüm alanı üzerinden örnekler ve poligon bir mesh üretir — sonuç herhangi bir poligon formatına dışa aktarılabilir:

{{< highlight "java" >}}
Mesh mesh = surface.toMesh();
System.out.println("mesh: " + mesh.getControlPoints().size() + " control points, "
        + mesh.getPolygons().size() + " polygons");
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.save("nurbs.obj", FileFormat.WAVEFRONTOBJ);
{{< /highlight >}}

Sahne ayrıca `NurbsSurface` varlığının kendisini de korur — NURBS'i anlayan formatlar (FBX gibi) tam eğrisel yüzeyi saklar.

## **NURBS Eğrileri**

`NurbsCurve`, tek boyutlu geometri için aynı deseni izler — kontrol noktaları, bir derece ve bir düğüm vektörü. Eğriler FBX üzerinden gidiş-dönüş yapar:

{{< highlight "java" >}}
NurbsCurve curve = new NurbsCurve();
curve.setDegree(2);
for (int i = 0; i < 4; i++)
    curve.getControlPoints().add(new Vector4(i * 3, Math.sin(i * Math.PI / 3), 0, 1));
for (double k : new double[]{0, 0, 0, 1, 1, 1, 2, 2, 2}) curve.getKnotVectors().add(k);

Scene scene = new Scene(curve);
scene.save("nurbs-curve.fbx", FileFormat.FBX7400ASCII);

// the curve reloads as a NurbsCurve, not as a tessellated mesh
Scene back = Scene.fromFile("nurbs-curve.fbx");
System.out.println(back.getRootNode().getChildNodes().get(0).getEntity().getClass().getName()); // NurbsCurve
{{< /highlight >}}
