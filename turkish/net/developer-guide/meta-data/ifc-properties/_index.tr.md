---
title: "IFC özellik desteği"
type: docs
linkTitle: "IFC özellik desteği"
description: "Bu belgelendirme sayfası, Aspose.3D for .NET kullanarak bir IFC dosyasından özellikleri okumayı gösterir."
weight: 15
url: /tr/net/ifc-properties/
---

## Genel bakış

IFC özellik desteği, geliştiricilerin IFC dosyalarında tanımlanan özellik setlerini ve element miktarlarını okumasını sağlayan bir Aspose.3D özelliğidir. Bu özellikler `IFCPROPERTYSET` ve `IFCELEMENTQUANTITY` varlıklarında saklanır ve `A3DObject.GetProperty` yöntemiyle erişilir.

## IFC özellik desteği nedir?

IFC şemasında yapı elemanları, ilişkili özellik setlerine (`IFCPROPERTYSET`) ve element miktarlarına (`IFCELEMENTQUANTITY`) sahip olabilir. Aspose.3D bunları genel bir özellik arayüzüne eşler ve `A3DObject.GetProperty(string propertyName)` üzerinden ortaya koyar. Bu, yangın dayanımı, ısı geçişi veya malzeme miktarları gibi değerlerin doğrudan 3D modelden okunmasını sağlar.

## Neden IFC özellik desteği kullanılır?

* IFC dosyasını elle ayrıştırmadan zengin semantik verilere erişim.
* Maliyet tahmini, uygunluk kontrolü veya veri dışa aktarma gibi sonraki süreçleri etkinleştirme.
* Geometrik ve geometrik olmayan bilgileri tek bir iş akışında birleştirme.

## IFC özelliklerini okuma

IFC dosyasını yükleyin, düğüm hiyerarşisini dolaşın ve bir elementin özelliklerini okuyun:

{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Utilities;

var scene = Scene.FromFile("sample.ifc");

// Collect the nodes and inspect their properties
var nodes = new System.Collections.Generic.Stack<Node>();
nodes.Push(scene.RootNode);
while (nodes.Count > 0)
{
    var node = nodes.Pop();
    foreach (Node child in node.ChildNodes)
        nodes.Push(child);

    foreach (var property in node.Properties)
    {
        if (property.Name.StartsWith("ifc:"))
            Console.WriteLine("{0}: {1} = {2}", node.Name, property.Name, property.Value);
    }
}
{{< /highlight >}}

Örnek dosya için çıktı örneğin şöyledir:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

Taşıyıcı elementler ayrıca boyut özellikleri taşır — örneğin bu örnekteki bir kirişin `ifc:Length` değeri `82.5` olarak okunur.

### Bir özelliği ada göre okuma

`GetProperty`, özelliğin değerini doğrudan döndürür; özellik mevcut değilse `null` döndürür. Önce varlığı kontrol etmek için özellik koleksiyonunu kullanın:

{{< highlight "csharp" >}}
// Any node loaded from the IFC file - here the first node carrying ifc:Length
Node beam = /* pick a node from the walk above */;

// Get a property value by name, or null when absent
var length = beam.GetProperty("ifc:Length"); // 82.5 on this sample

// Or check existence first, then read the value
Property prop = beam.Properties.FindProperty("ifc:Length");
if (prop != null)
    Console.WriteLine($"Length: {prop.Value}"); // Length: 82.5
{{< /highlight >}}

### Notlar

* IFC dosyasında tanımlanan özellik adları, yerel özelliklerle çakışmayı önlemek için `ifc:` önekini taşır.
* Özellik adları büyük/küçük harfe duyarlıdır ve IFC dosyasında tanımlanan adlarla eşleşmelidir.
* `GetProperty` bir `object` döndürür; gerektiğinde uygun türe (ör. `double`, `string`) dönüştürün.
* Bu örnek özelliklerin `Node`'dan okunmasını gösterir; ancak `A3DObject`'un herhangi bir alt öğesi `GetProperty` kullanabilir.
