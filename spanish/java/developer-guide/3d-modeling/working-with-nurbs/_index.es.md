---
title: "Trabajar con NURBS"
type: docs
weight: 46
url: /es/java/working-with-nurbs/
description: "Aspose.3D for Java permite construir curvas y superficies NURBS — B-splines racionales no uniformes — y teselar una superficie NURBS en una malla poligonal para exportarla."
---

# **Trabajar con NURBS**

Las NURBS (B-splines racionales no uniformes) son la forma estándar en que los sistemas CAD representan la geometría curva. Aspose.3D las modela con las entidades `NurbsCurve` y `NurbsSurface` — puntos de control, un vector de nodos y un grado por dirección — y puede teselar una superficie NURBS en una malla poligonal para los formatos que solo almacenan triángulos.

## **Construir una superficie NURBS**

Una superficie necesita dos direcciones (`U` y `V`), cada una con un grado, un número de puntos de control y un vector de nodos, además de una cuadrícula de puntos de control almacenada por filas. Este ejemplo construye una cuadrícula de 3×3 cuyo punto central se eleva para formar una colina:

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

Proporcione el vector de nodos en **forma expandida** (una entrada por repetición, longitud = número de puntos de control + grado). La forma de almacenamiento nodo único + multiplicidad — usada por los archivos STEP/IFC — actualmente hace que `toMesh()` falle en lugar de expandirse automáticamente.

{{% /alert %}}

## **Teselar una superficie NURBS en una malla**

`toMesh` muestrea la superficie sobre su dominio de nodos válido y produce una malla poligonal — el resultado se exporta a cualquier formato poligonal:

{{< highlight "java" >}}
Mesh mesh = surface.toMesh();
System.out.println("mesh: " + mesh.getControlPoints().size() + " control points, "
        + mesh.getPolygons().size() + " polygons");
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.save("nurbs.obj", FileFormat.WAVEFRONTOBJ);
{{< /highlight >}}

La escena conserva también la entidad `NurbsSurface` en sí — los formatos que entienden NURBS (como FBX) almacenan la superficie curva exacta.

## **Curvas NURBS**

`NurbsCurve` sigue el mismo patrón para la geometría unidimensional — puntos de control, un grado y un vector de nodos. Las curvas hacen ida y vuelta a través de FBX:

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
