---
title: "Aspose.3D'de Mesh'i HalfSpace ile Bölme"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Aspose.3D'de HalfSpace düzlemleri kullanarak 3D mesh'leri nasıl böleceğinizi öğrenin"
url: /tr/python-net/split-mesh-by-halfspace/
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

Boolean işlemleri lisans gerektiren bir özelliktir — geçerli bir lisans olmadan işlem `TrialException` fırlatır. [Lisanslama](https://docs.aspose.com/3d/python-net/licensing/) sayfasına bakın.

{{% /alert %}}

## Kod örneği: HalfSpace ile mesh bölme

Aşağıdaki kod, basit bir kutu mesh'i oluşturmayı ve bir HalfSpace düzlemiyle bölmeyi gösterir:

{{< highlight "python" >}}
from aspose.threed import License, Scene, FileFormat
from aspose.threed.entities import Box, HalfSpace, BooleanOperation, BooleanOperator, BooleanOperand
from aspose.threed.utilities import Vector3

scene = Scene()

# Create a box mesh
box_mesh = Box(2.0, 2.0, 2.0).to_mesh()
box_node = scene.root_node.create_child_node("Box", box_mesh)

# Create a half space whose plane passes through (0, 0, 0.5)
# and whose normal points to +Z
half_space = HalfSpace(Vector3(0.0, 0.0, 1.0), Vector3(0.0, 0.0, 0.5))

# Cut the box with the half space, this keeps the part of the box
# on the positive side of the plane - the part above z = 0.5
op = BooleanOperator()
op.operator = BooleanOperation.SUB
op.first = BooleanOperand.of(box_node)
op.second = BooleanOperand.of(half_space)
split_result = op.to_mesh()

# Add the result to the scene and save
scene.root_node.create_child_node("SplitResult", split_result)
scene.save("halfspace_split_result.obj", FileFormat.WAVEFRONT_OBJ)

print("Mesh split using HalfSpace completed successfully.")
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

{{< highlight "python" >}}
half_space.normal = Vector3(0.0, 0.0, -1.0)
{{< /highlight >}}

### Kesim düzlemini ayarlama

Farklı bir yönelim — XZ düzleminde 45 derecelik eğik kesim:

{{< highlight "python" >}}
half_space.normal = Vector3(0.7071, 0.0, 0.7071)
half_space.position = Vector3(0.0, 0.0, 1.0)
{{< /highlight >}}

Bu uygulama, Aspose.3D'nin HalfSpace düzlemlerini kullanarak gerçekleştirdiği mesh bölme yeteneklerinin temel işlevselliğini göstermekte olup, uzamsal kriterlere göre 3D geometrinin hassas şekilde çıkarılmasını sağlar.
