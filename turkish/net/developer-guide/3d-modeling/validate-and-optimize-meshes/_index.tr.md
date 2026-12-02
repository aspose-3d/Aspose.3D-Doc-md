---
title: Mesh'leri doğrulama ve оптимизация
type: docs
weight: 30
url: /tr/net/validate-and-optimize-meshes/
description: "Aspose.3D for .NET bir mesh'in manifold olup olmadığını kontrol edebilir ve kopyalı kontrol noktalarını ortadan kaldırarak mesh'in bellek kullanımını iyileştirebilir."
---

# **Bir mesh'in manifold olup olmadığını kontrol etmek**
Her kenar tam olarak iki poligon tarafından paylaşıldığında mesh manifold'tur — mesh kapalı, su geçirmez bir yüzey oluşturur. Boolean işlemleri gibi birçok işlem işlenen olarak manifold mesh'ler gerektirir. `Mesh.IsManifold()` yöntemi bunu kontrol eder; sonuç önbelleğe alınmaz, her çağrı yeniden hesaplar:

{{< highlight "csharp" >}}
// Check if a mesh is manifold
var box = new Box(1, 1, 1).ToMesh();
Console.WriteLine("The box mesh is manifold: {0}", box.IsManifold());
{{< /highlight >}}

# **Mesh'in bellek kullanımını iyileştirmek**
CAD veya DCC araçlarından dışa aktarılan gerçek modeller genellikle kopyalı kontrol noktaları içerir — birden fazla kez saklanan aynı vertex konumları. `Mesh.Optimize()` yöntemi kopyalı kontrol noktalarını ortadan kaldırarak mesh'in bellek kullanımını azaltır:

{{< highlight "csharp" >}}
var box = new Box(1, 1, 1).ToMesh();
// Eliminate duplicated control points to reduce memory usage
var optimized = box.Optimize(true);
Console.WriteLine("The optimized mesh is manifold: {0}", optimized.IsManifold());

// Fine-tune the tolerances used when comparing control points
var fineTuned = box.Optimize(true, 1e-8f, 1e-9f, 1e-8f);
Console.WriteLine("Control points: {0}", fineTuned.ControlPoints.Count);
{{< /highlight >}}

Dört parametreli aşırı yükleme, kontrol noktalarını, normalleri ve UV koordinatlarını karşılaştırırken kullanılan toleransları belirtmenize olanak tanır — toleranstan daha yakın olan vertexler özdeş sayılır ve birleştirilir.
