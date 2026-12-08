---
title: "glTF Yapısal Meta Veri Örneği"
type: docs
linkTitle: "glTF Yapısal Meta Verisi"
description: "Bu dokümantasyon sayfası, Aspose.3D for Java kullanarak bir glTF dosyasından yapısal meta verilerin nasıl okunacağını gösterir."
weight: 11
url: /tr/java/gltf-structural-metadata/
---

# glTF Dosyalarından Yapısal Meta Veri Okuma

Bu örnek, EXT_structural_metadata uzantısını içeren bir glTF dosyasından Aspose.3D API'sini kullanarak yapısal meta verilerin nasıl okunacağını gösterir.

## Kod açıklaması

Aşağıdaki Java kodu, yapısal meta verilerle bir glTF sahnesi yükler, ardından özellik tabloları ve bunların özellikleri hakkında bilgi okur ve görüntüler:

{{< highlight "java" >}}
// Load glTF scene with EXT_structural_metadata from file
Scene scene = Scene.fromFile("ComplexTypes.gltf");

// Load structural metadata from scene
StructuralMetadata metadata = StructuralMetadata.from(scene);
System.out.println("Dumping structural metadata from input glTF file:");

// Iterate through all property tables in the metadata
for (StructuralMetadata.PropertyTable propTable : metadata.getPropertyTables()) {
    // Get the meta class of the property table
    System.out.println("Property Table " + propTable.getName() + ", type name : "
            + propTable.getMetaClass().getName());

    // Iterate through all properties defined in the meta class
    for (StructuralMetadata.Property propertyDefinition : propTable.getMetaClass().getProperties()) {
        // Get the property data defined in EXT_structural_metadata
        Object property = propTable.getValues().containsKey(propertyDefinition.getName())
                ? propTable.getValues().get(propertyDefinition.getName()) : null;

        // Dump the property name, type and value
        System.out.println(propertyDefinition.getName() + " : " + propertyDefinition.getType() + " = " + property);
    }
}
{{< /highlight >}}

`ComplexTypes.gltf` örneği için — uzantının dizi, boolean, string ve enum özellik türlerini kullanır — şu yazdırılır:

```
property tables: 1
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : class [B = [B@...
example_fixed_length_ARRAY_BOOLEAN : class [Z = [Z@...
example_variable_length_ARRAY_STRING : class [Ljava.lang.String; = [...
example_fixed_length_ARRAY_ENUM : class [Ljava.lang.Enum; = [...
```

## Temel kavramlar

### Yapısal meta veriler
- `StructuralMetadata` sınıfı, EXT_structural_metadata uzantısında tanımlanan meta verilere erişim sağlar
- `StructuralMetadata.from(scene)`, yüklenmiş bir sahneye eklenen uzantı verisini okur; `attach(scene)` onu geri yazar
- Uzantı ayrıca dosyanın `getClasses()` ve `getEnums()` şema haritalarını da sunar

### Özellik tabloları
- `StructuralMetadata.PropertyTable` sınıfıyla temsil edilir
- Her tabloda şunlar bulunur:
  - bir ad
  - yapıyı tanımlayan bir meta sınıf
  - özelliklerin gerçek verilerini içeren bir `getValues()` haritası

### Meta sınıflar
- `StructuralMetadata.ClassType` sınıfıyla tanımlanır
- Bir özellik tablosunun yapısını tanımlar
- Bir özellik tanımı koleksiyonu içerir
- Her tanım şunları belirtir:
  - özelliğin adı
  - özelliğin türü
  - diğer meta veri öznitelikleri

### Özellik erişimi
- Özelliklere, bir özellik tablosunun `getValues()` haritası üzerinden erişilir
- Anahtar, meta sınıfta tanımlandığı şekliyle özellik adıdır
- Değerler, dizi türündeki özellikler için tip ataması yapılmış Java dizileri (byte[], boolean[], String[], EnumValue[]) olarak teslim edilir

Bu örnek, Aspose.3D'nin glTF dosyalarından yapısal meta verileri okumak ve işlemek için nasıl kullanılabileceğini gösterir; geliştiricilerin 3D geometriyle birlikte saklanan zengin semantik bilgilere erişmesini sağlar.
