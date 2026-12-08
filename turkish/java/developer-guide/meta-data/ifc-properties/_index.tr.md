---
title: "IFC Özellik Desteği"
type: docs
linkTitle: "IFC Özellik Desteği"
description: "Bu dokümantasyon sayfası, Aspose.3D for Java kullanarak bir IFC dosyasından özelliklerin nasıl okunacağını gösterir."
weight: 15
url: /tr/java/ifc-properties/
---

## Genel Bakış

IFC Özellik Desteği, geliştiricilerin IFC dosyalarında tanımlanan özellik setlerini ve eleman miktarlarını okumasını sağlayan bir Aspose.3D özelliğidir. Bu özellikler `IFCPROPERTYSET` ve `IFCELEMENTQUANTITY` varlıklarında saklanır ve `A3DObject.getProperty` metodu üzerinden erişilebilir.

## IFC Özellik Desteği nedir?

IFC şemasında yapı elemanları, ilişkili özellik setlerine (`IFCPROPERTYSET`) ve eleman miktarlarına (`IFCELEMENTQUANTITY`) sahip olabilir. Aspose.3D bunları genel bir özellik arayüzüne eşler ve `A3DObject.getProperty(String propertyName)` üzerinden sunar. Bu, yangın dayanım sınıfı, ısı geçirgenliği veya malzeme miktarları gibi değerlerin 3D modelden doğrudan alınmasını mümkün kılar.

## Neden IFC Özellik Desteği kullanılır?

* IFC dosyasını elle ayrıştırmadan zengin semantik verilere erişim.
* Maliyet tahmini, uyumluluk kontrolü veya veri dışa aktarma gibi sonraki süreçleri etkinleştirme.
* Geometrik ve geometrik olmayan bilgileri tek bir iş akışında birleştirme.

## IFC özelliklerini okuma

IFC dosyasını yükleyin, düğüm hiyerarşisinde gezinin ve bir elemanın özelliklerini okuyun:

{{< highlight "java" >}}
Scene scene = Scene.fromFile("sample.ifc");

// Collect the nodes and inspect their properties
java.util.Deque<Node> stack = new java.util.ArrayDeque<>();
stack.push(scene.getRootNode());
while (!stack.isEmpty()) {
    Node node = stack.pop();
    for (Node child : node.getChildNodes())
        stack.push(child);

    for (Property property : node.getProperties()) {
        if (property.getName().startsWith("ifc:"))
            System.out.println(node.getName() + ": " + property.getName() + " = " + property.getValue());
    }
}
{{< /highlight >}}

Örnek dosya için bu, örneğin şunu yazdırır:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

Yapısal elemanlar ayrıca boyut özellikleri taşır — örneğin bu örnekteki bir kirişte `ifc:Length`, `82.5` olarak okunur.

### Ada göre bir özellik okuma

`getProperty`, özelliğin değerini doğrudan döndürür; özellik mevcut değilse `null` döndürür. Önce varlığını kontrol etmek için özellik koleksiyonunu kullanın:

{{< highlight "java" >}}
// Any node loaded from the IFC file - here the first node carrying ifc:Length
Node beam = /* pick a node from the walk above */;

// Get a property value by name, or null when absent
Object length = beam.getProperty("ifc:Length"); // 82.5 on this sample

// Or check existence first, then read the value
Property prop = beam.getProperties().findProperty("ifc:Length");
if (prop != null)
    System.out.println("Length: " + prop.getValue()); // Length: 82.5
{{< /highlight >}}

### Notlar

* IFC dosyasında tanımlanan özellik adları, yerel özelliklerle çakışmayı önlemek için `ifc:` öneki taşır.
* Özellik adları büyük/küçük harfe duyarlıdır ve IFC dosyasında tanımlanan adlarla birebir eşleşmelidir.
* `getProperty` bir `Object` döndürür; gerektiğinde uygun tipe dönüştürün (ör. `Double`, `String`).
* Bu örnek kod, `Node` üzerinden özellik almayı gösterir; ancak `A3DObject`'un herhangi bir alt sınıfı `getProperty` kullanabilir.
