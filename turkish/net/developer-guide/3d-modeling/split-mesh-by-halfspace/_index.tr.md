---
title: "Aspose.3D'de Mesh'i HalfSpace ile Bölme"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Aspose.3D'de HalfSpace düzlemleri kullanarak 3D mesh'leri nasıl böleceğinizi öğrenin"
url: /tr/net/split-mesh-by-halfspace/
weight: 10
---

# Aspose.3D'de Mesh'leri HalfSpace ile Bölme

Bu eğitimde, Aspose.3D kullanarak HalfSpace düzlemleriyle mesh bölme işlemlerinin nasıl yapılacağı gösterilmektedir. Bu teknik, bir 3D modelin belirli bölümlerini uzamsal kriterlere göre çıkarmak için kullanışlıdır.

## HalfSpace İşlemlerini Anlama

Bir HalfSpace (yarım uzay), bir düzlemle bölünmüş sonsuz bir uzayı temsil eder. Aspose.3D'nin boolean işlemleriyle birleştirildiğinde, tanımlanan düzlemin bir tarafında kalan mesh bölümlerini çıkarmanızı sağlar.

### Temel kavramlar:
- **HalfSpace**: bir düzlemle bölünmüş sonsuz bir uzayı temsil eder; düzlemin `Normal` (normali) ve düzlem üzerindeki bir `Position` (konum) ile tanımlanır
- **Boolean işlemleri**: HalfSpace'e göre mesh bölümlerini çıkarmak için kullanılır
- **Pozitif taraf**: düzlemin normalinin işaret ettiği uzay bölümü

{{% alert color="primary" %}}

Boolean işlemleri lisans gerektiren bir özelliktir — geçerli bir lisans olmadan işlem `TrialException` fırlatır. [Lisanslama](https://docs.aspose.com/3d/net/licensing/) sayfasına bakın.

{{% /alert %}}

## Kod örneği: HalfSpace ile mesh bölme

Aşağıdaki C# kodu, basit bir kutu mesh'i oluşturmayı ve bir HalfSpace düzlemiyle bölmeyi gösterir:

{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Entities;
using Aspose.ThreeD.Utilities;

// Create a new 3D scene
Scene scene = new Scene();

// Create a box mesh
Mesh boxMesh = new Box(2, 2, 2).ToMesh();
Node boxNode = scene.RootNode.CreateChildNode("Box", boxMesh);

// Create a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));

// Cut the box with the half space, this keeps the part of the box
// on the positive side of the plane — the part above z = 0.5
BooleanOperator op = new BooleanOperator();
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh splitResult = op.ToMesh();

// Add the result to the scene and save
scene.RootNode.CreateChildNode("SplitResult", splitResult);
scene.Save("halfspace_split_result.obj", FileFormat.WavefrontOBJ);

Console.WriteLine("Mesh split using HalfSpace completed successfully.");
{{< /highlight >}}

## Kod açıklaması

### Namespace gereksinimleri
{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Entities;  // Contains HalfSpace and BooleanOperator classes
using Aspose.ThreeD.Utilities; // Contains Vector3 utilities
{{< /highlight >}}

### Kesim düzleminin tanımlanması
1. **HalfSpace tanımı**:
   {{< highlight "csharp" >}}
   HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));
   {{< /highlight >}}
   - İlk parametre düzlemin normalidir, `(0, 0, 1)` +Z yönünü işaret eder
   - İkinci parametre düzlem üzerindeki bir noktadır, dolayısıyla düzlem `z = 0.5`'tir
   - Düzlemin pozitif tarafı `z > 0.5` olan bölgedir

### İşlemin gerçekleştirilmesi
{{< highlight "csharp" >}}
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh splitResult = op.ToMesh();
{{< /highlight >}}
- `HalfSpace` işleneniyle `Sub` işlemi, mesh'in düzlemin pozitif tarafında kalan bölümünü döndürür
- Yalnızca tutulan parça yeni bir mesh olarak döndürülür, orijinal mesh değiştirilmez

### Sonucun kaydedilmesi
{{< highlight "csharp" >}}
scene.Save("halfspace_split_result.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}
- Desteklenen formatlar arasında OBJ, STL, FBX, glTF ve daha fazlası bulunur

## İleri düzey kullanım

### Kesimin diğer tarafını elde etme
{{< highlight "csharp" >}}
// Flip the plane normal to keep the part below z = 0.5 instead
HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, -1), new Vector3(0, 0, 0.5));
{{< /highlight >}}

### Kesim düzlemini ayarlama
{{< highlight "csharp" >}}
// Different orientation - angled cut at 45 degrees in the XZ plane
HalfSpace halfSpace = new HalfSpace(new Vector3(0.7071, 0, 0.7071), new Vector3(0, 0, 1));
{{< /highlight >}}

Bu uygulama, Aspose.3D'nin HalfSpace düzlemlerini kullanarak gerçekleştirdiği mesh bölme yeteneklerinin temel işlevselliğini göstermekte olup, uzamsal kriterlere göre 3D geometrinin hassas şekilde çıkarılmasını sağlar.
