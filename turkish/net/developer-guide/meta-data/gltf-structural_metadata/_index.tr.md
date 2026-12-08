---
title: "glTF yapısal meta veri örneği"
type: docs
linkTitle: "glTF yapısal meta veri"
description: "Bu belgelendirme sayfası, Aspose.3D for .NET ile bir glTF dosyasından yapısal meta verileri okumayı gösterir."
weight: 11
url: /tr/net/gltf-structural-metadata/
---

# glTF dosyalarından yapısal meta verileri okuma

Bu örnek, Aspose.3D API'sini kullanarak EXT_structural_metadata uzantısını içeren bir glTF dosyasından yapısal meta verileri okumayı gösterir.

## Kod açıklaması

Aşağıdaki C# kodu, yapısal meta verilerle bir glTF sahnesi yükler, sonra özellik tabloları ve bunların özellikleri hakkındaki bilgileri okur ve görüntüler:

{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Formats.GLTF;

// Load glTF scene with EXT_structural_metadata from file
var scene = Scene.FromFile("ComplexTypes.gltf");

// Load structural metadata from scene
var metadata = StructuralMetadata.From(scene);
Console.WriteLine("Dumping structural metadata from input glTF file:");

// Iterate through all property tables in the metadata
foreach (var propTable in metadata.PropertyTables)
{
    // Get the meta class of the property table
    Console.WriteLine($"Property Table {propTable.Name}, type name : {propTable.MetaClass.Name}");

    // Iterate through all properties defined in the meta class
    foreach (var propertyDefinition in propTable.MetaClass.Properties)
    {
        // Get the property data defined in EXT_structural_metadata
        object property = propTable.Values.ContainsKey(propertyDefinition.Name)
            ? propTable.Values[propertyDefinition.Name] : null;

        // Dump the property name, type and value
        Console.WriteLine($"{propertyDefinition.Name} : {propertyDefinition.Type} = {property}");
    }
}
{{< /highlight >}}

Uzantının dizi, boole, dize ve enum özellik türlerini kullanan `ComplexTypes.gltf` örneği için bu şunu yazdırır:

```
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : System.Byte[] = System.Byte[][]
example_fixed_length_ARRAY_BOOLEAN : System.Boolean[] = System.Boolean[][]
example_variable_length_ARRAY_STRING : System.String[] = System.String[][]
example_fixed_length_ARRAY_ENUM : System.Enum[] = Aspose.ThreeD.Formats.GLTF.StructuralMetadata+EnumValue[][]
```

## Temel kavramlar

### Yapısal meta veriler
- `StructuralMetadata` sınıfı (`Aspose.ThreeD.Formats.GLTF` içinde), EXT_structural_metadata uzantısıyla tanımlanan meta verilere erişim sağlar
- `StructuralMetadata.From(scene)`, yüklenmiş bir sahneye eklenen uzantı verilerini okur; `Attach(scene)` geri yazar
- Uzantı ayrıca dosyanın `Classes` ve `Enums` şema sözlüklerini ortaya koyar

### Özellik tabloları
- `PropertyTable` sınıfıyla temsil edilir
- Her tabloda şunlar vardır:
  - Bir ad
  - Yapıyı tanımlayan bir meta sınıf
  - Gerçek özellik verilerini içeren bir `Values` sözlüğü

### Meta sınıflar
- `ClassType` sınıfıyla tanımlanır
- Bir özellik tablosunun yapısını tanımlar
- Bir özellik tanımları koleksiyonu içerir
- Her tanım şunları belirtir:
  - Özelliğin adı
  - Özelliğin türü
  - Diğer meta veri öznitelikleri

### Özellik erişimi
- Özelliklere, bir özellik tablosunun `Values` sözlüğü üzerinden erişilir
- Anahtar, meta sınıfta tanımlanan özellik adıdır
- Dizi tipindeki özellikler için değerler, tip atanmış diziler (byte, bool, string, enum) olarak teslim edilir

Bu örnek, Aspose.3D'nin glTF dosyalarından yapısal meta verileri nasıl okuyup işleyebildiğini gösterir; bu sayede geliştiriciler 3B geometriyle birlikte depolanan zengin semantik bilgilere erişebilir.
