---
title: Validar y optimizar mallas
type: docs
weight: 30
url: /es/net/validate-and-optimize-meshes/
description: "Aspose.3D for .NET puede comprobar si una malla es manifold y optimizar el uso de memoria de la malla eliminando puntos de control duplicados."
---

# **Comprobar si una malla es manifold**
Una malla es manifold cuando cada arista es compartida exactamente por dos polígonos: la malla forma una superficie cerrada y estanca. Varias operaciones, como las booleanas, requieren mallas manifold como operandos. El método `Mesh.IsManifold()` lo comprueba; el resultado no se almacena en caché, cada llamada lo recalcula:

{{< highlight "csharp" >}}
// Check if a mesh is manifold
var box = new Box(1, 1, 1).ToMesh();
Console.WriteLine("The box mesh is manifold: {0}", box.IsManifold());
{{< /highlight >}}

# **Optimizar el uso de memoria de la malla**
Los modelos reales exportados desde herramientas CAD o DCC suelen contener puntos de control duplicados: posiciones de vértices idénticas almacenadas varias veces. El método `Mesh.Optimize()` elimina los puntos de control duplicados para reducir el uso de memoria de la malla:

{{< highlight "csharp" >}}
var box = new Box(1, 1, 1).ToMesh();
// Eliminate duplicated control points to reduce memory usage
var optimized = box.Optimize(true);
Console.WriteLine("The optimized mesh is manifold: {0}", optimized.IsManifold());

// Fine-tune the tolerances used when comparing control points
var fineTuned = box.Optimize(true, 1e-8f, 1e-9f, 1e-8f);
Console.WriteLine("Control points: {0}", fineTuned.ControlPoints.Count);
{{< /highlight >}}

La sobrecarga con cuatro parámetros permite especificar las tolerancias usadas al comparar puntos de control, normales y coordenadas UV: los vértices más cercanos que la tolerancia se consideran idénticos y se fusionan.
