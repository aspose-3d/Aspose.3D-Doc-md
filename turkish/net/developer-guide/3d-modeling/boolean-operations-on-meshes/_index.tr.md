---
title: Mesh'lerde Boolean işlemleri
type: docs
weight: 20
url: /tr/net/boolean-operations-on-meshes/
description: "Aspose.3D for .NET mesh'lerde Boolean işlemleri gerçekleştirebilir — birleşim, kesişim ve fark — ve mesh'leri yarım uzaylarla kesebilir."
---

{% alert color="primary" %}

Bu özellik 25.3 veya daha yeni sürümlerde desteklenir.

{% /alert %}
# **Mesh'lerde Boolean işlemleri**
Aspose.3D for .NET, `BooleanOperator` sınıfı aracılığıyla mesh'lere Boolean işlemleri uygamanıza olanak tanır. Desteklenen işlem türleri `BooleanOperation` enum'u ile tanımlanır:

- `ADD` — iki mesh'in birleşimi
- `INTERSECT` — iki mesh'in paylaşılan hacmi
- `SUB` — birinci mesh eksi ikinci mesh

Bir Boolean işleminin her işleneni bir `Node` örneği, `IMeshConvertible` uygulayan herhangi bir varlık (ör. `Mesh`) veya bir `HalfSpace` olabilir. İki düz mesh için `Mesh.DoBoolean` statik yöntemi işlemi doğrudan uygular ve her işlenen için bir dönüşüm matrisi kabul eder.

{% alert color="primary" %}

Boolean işlemleri manifold mesh'ler gerektirir. İşlemi uygulamadan önce `Mesh.IsManifold()` yöntemiyle mesh'i kontrol edebilirsiniz, bkz. [mesh'leri doğrulama ve оптимизация](/3d/tr/net/validate-and-optimize-meshes/).

{% /alert %}
# **İki çakışan mesh'in birleşimi**
Bu kod örneği, çakışan iki kutu mesh'in birleşimini hesaplar:

{{< highlight "csharp" >}}
// Create two overlapping box meshes
var a = new Box(1, 1, 1).ToMesh();
var b = new Box(1, 1, 1).ToMesh();
// Translate the second box by (0.25, 0, 0) so the two boxes overlap
var transform = new Matrix4(
    1, 0, 0, 0,
    0, 1, 0, 0,
    0, 0, 1, 0,
    0.25, 0, 0, 1);
// Union of the two boxes
var union = Mesh.DoBoolean(BooleanOperation.Add, a, transform, b, null);
Console.WriteLine("The union mesh has {0} polygons", union.PolygonCount);
{{< /highlight >}}

# **Bir mesh'i yarım uzayla kesmek**
`HalfSpace`, bir düzlemle bölünmüş sonsuz bir uzayı temsil eder ve `Normal` ile düzlem üzerindeki bir `Position` ile tanımlanır. Bir mesh'i yarım uzayla kesmek, mesh'in düzlemin pozitif tarafındaki — normalin işaret ettiği taraf — kısmını korur. `HalfSpace` işleneni ile `BooleanOperation.Sub` işlemini kullanın:

{{< highlight "csharp" >}}
// Create a scene with a box mesh
var scene = new Scene();
var boxNode = scene.RootNode.CreateChildNode("box", new Box(2, 2, 2).ToMesh());
// Define a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
var halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));
// Cut the box, this keeps the part of the box above z = 0.5
var op = new BooleanOperator();
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh cut = op.ToMesh();
Console.WriteLine("The cut mesh has {0} polygons", cut.PolygonCount);
{{< /highlight >}}
