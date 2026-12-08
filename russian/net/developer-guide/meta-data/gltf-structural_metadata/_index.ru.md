---
title: "Пример структурных метаданных glTF"
type: docs
linkTitle: "Структурные метаданные glTF"
description: "Эта страница демонстрирует, как читать структурные метаданные из glTF-файла с помощью Aspose.3D for .NET."
weight: 11
url: /ru/net/gltf-structural-metadata/
---

# Чтение структурных метаданных из glTF-файлов

Этот пример демонстрирует, как читать структурные метаданные из glTF-файла, содержащего расширение EXT_structural_metadata, с помощью API Aspose.3D.

## Пояснение кода

Следующий код C# загружает glTF-сцену со структурными метаданными, затем читает и отображает информацию о таблицах свойств и их свойствах:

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

Для образца `ComplexTypes.gltf` — использующего типы свойств массив, логическое значение, строку и перечисление расширения — вывод такой:

```
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : System.Byte[] = System.Byte[][]
example_fixed_length_ARRAY_BOOLEAN : System.Boolean[] = System.Boolean[][]
example_variable_length_ARRAY_STRING : System.String[] = System.String[][]
example_fixed_length_ARRAY_ENUM : System.Enum[] = Aspose.ThreeD.Formats.GLTF.StructuralMetadata+EnumValue[][]
```

## Ключевые понятия

### Структурные метаданные
- Класс `StructuralMetadata` (в `Aspose.ThreeD.Formats.GLTF`) даёт доступ к метаданным, определённым расширением EXT_structural_metadata
- `StructuralMetadata.From(scene)` читает данные расширения, прикреплённые к загруженной сцене; `Attach(scene)` записывает их обратно
- Расширение также раскрывает схемы `Classes` и `Enums` файла

### Таблицы свойств
- Представлены классом `PropertyTable`
- Каждая таблица имеет:
  - Имя
  - Мета-класс, определяющий структуру
  - Словарь `Values`, содержащий фактические данные свойств

### Мета-классы
- Определяются классом `ClassType`
- Описывают структуру таблицы свойств
- Содержат коллекцию определений свойств
- Каждое определение указывает:
  - Имя свойства
  - Тип свойства
  - Другие атрибуты метаданных

### Доступ к свойствам
- Свойства доступны через словарь `Values` таблицы свойств
- Ключ — имя свойства, определённое в мета-классе
- Значения доставляются как типизированные массивы (byte, bool, string, enum) для свойств-массивов

Этот пример показывает, как Aspose.3D может читать и обрабатывать структурные метаданные из glTF-файлов, позволяя разработчикам получать доступ к богатой семантической информации, хранящейся вместе с 3D-геометрией.
