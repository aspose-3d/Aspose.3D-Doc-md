---
title: "Aspose.3D'de Mesh'i HalfSpace ile Bölme"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Aspose.3D'de HalfSpace düzlemleri kullanarak 3D mesh'leri nasıl böleceğinizi öğrenin"
url: /tr/java/split-mesh-by-halfspace/
weight: 10
---

# Aspose.3D'de Mesh'leri HalfSpace ile Bölme

Bu eğitimde, Aspose.3D kullanarak HalfSpace düzlemleriyle mesh bölme işlemlerinin nasıl yapılacağı gösterilmektedir. Bu teknik, bir 3D modelin belirli bölümlerini uzamsal kriterlere göre çıkarmak için kullanışlıdır.

## HalfSpace İşlemlerini Anlama

Bir HalfSpace (yarım uzay), bir düzlemle bölünmüş sonsuz bir uzayı temsil eder. Aspose.3D'nin boolean işlemleriyle birleştirildiğinde, tanımlanan düzlemin bir tarafında kalan mesh bölümlerini çıkarmanızı sağlar.

### Temel kavramlar:
- **HalfSpace**: bir düzlemle bölünmüş sonsuz bir uzayı temsil eder; düzlemin `normal` (normali) ve düzlem üzerindeki bir `position` (konum) ile tanımlanır
- **Boolean işlemleri**: HalfSpace'e göre mesh bölümlerini çıkarmak için kullanılır
- **Pozitif taraf**: düzlemin normalinin işaret ettiği uzay bölümü

{{% alert color="primary" %}}

Boolean işlemleri lisans gerektiren bir özelliktir — geçerli bir lisans olmadan işlem `TrialException` fırlatır. [Lisanslama](https://docs.aspose.com/3d/java/licensing/) sayfasına bakın.

{{% /alert %}}

## Kod örneği: HalfSpace ile mesh bölme

Aşağıdaki kod, basit bir kutu mesh'i oluşturmayı ve bir HalfSpace düzlemiyle bölmeyi gösterir:

{{< highlight "java" >}}
Scene scene = new Scene();

// Create a box mesh
Mesh boxMesh = new Box(2, 2, 2).toMesh();
Node boxNode = scene.getRootNode().createChildNode("Box", boxMesh);

// Create a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
HalfSpace halfSpace = new HalfSpace();
halfSpace.setNormal(new Vector3(0, 0, 1));
halfSpace.setPosition(new Vector3(0, 0, 0.5));

// Cut the box with the half space, this keeps the part of the box
// on the positive side of the plane - the part above z = 0.5
BooleanOperator op = new BooleanOperator();
op.setOperator(BooleanOperation.SUB);
op.setFirst(BooleanOperand.of(boxNode));
op.setSecond(BooleanOperand.of(halfSpace));
Mesh splitResult = op.toMesh();

// Add the result to the scene and save
scene.getRootNode().createChildNode("SplitResult", splitResult);
scene.save("halfspace_split_result.obj", FileFormat.WAVEFRONTOBJ);

System.out.println("Mesh split using HalfSpace completed successfully.");
{{< /highlight >}}

### Kesim düzleminin tanımlanması
- Düzlemin normali `(0, 0, 1)`, +Z yönünü işaret eder
- Konum, düzlem üzerindeki bir noktadır, dolayısıyla düzlem `z = 0.5`'tir
- Düzlemin pozitif tarafı `z > 0.5` olan bölgedir

### İşlemin gerçekleştirilmesi
- `HalfSpace` işleneniyle `SUB` işlemi, mesh'in düzlemin pozitif tarafında kalan bölümünü döndürür
- Yalnızca tutulan parça yeni bir mesh olarak döndürülür, orijinal mesh değiştirilmez

### Sonucun kaydedilmesi
- Desteklenen formatlar arasında OBJ, STL, FBX, glTF ve daha fazlası bulunur

## İleri düzey kullanım

### Kesimin diğer tarafını elde etme

Bunun yerine `z = 0.5` altındaki kısmı tutmak için düzlemin normalini ters çevirin:

{{< highlight "java" >}}
halfSpace.setNormal(new Vector3(0, 0, -1));
{{< /highlight >}}

### Kesim düzlemini ayarlama

Farklı bir yönelim — XZ düzleminde 45 derecelik eğik kesim:

{{< highlight "java" >}}
halfSpace.setNormal(new Vector3(0.7071, 0, 0.7071));
halfSpace.setPosition(new Vector3(0, 0, 1));
{{< /highlight >}}

Bu uygulama, Aspose.3D'nin HalfSpace düzlemlerini kullanarak gerçekleştirdiği mesh bölme yeteneklerinin temel işlevselliğini göstermekte olup, uzamsal kriterlere göre 3D geometrinin hassas şekilde çıkarılmasını sağlar.
