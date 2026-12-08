---
title: "Пример структурных метаданных glTF"
type: docs
linkTitle: "Структурные метаданные glTF"
description: "Эта страница документации демонстрирует, как читать структурные метаданные из glTF-файла с помощью Aspose.3D for Java."
weight: 11
url: /ru/java/gltf-structural-metadata/
---

# Чтение структурных метаданных из glTF-файлов

Этот пример демонстрирует, как с помощью Aspose.3D API читать структурные метаданные из glTF-файла, содержащего расширение EXT_structural_metadata.

## Объяснение кода

Следующий код на Java загружает glTF-сцену со структурными метаданными, затем читает и отображает информацию о таблицах свойств и их свойствах:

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

Для примера `ComplexTypes.gltf` — который задействует типы свойств расширения: массив, булев, строка и перечисление — печатается:

```
property tables: 1
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : class [B = [B@...
example_fixed_length_ARRAY_BOOLEAN : class [Z = [Z@...
example_variable_length_ARRAY_STRING : class [Ljava.lang.String; = [...
example_fixed_length_ARRAY_ENUM : class [Ljava.lang.Enum; = [...
```

## Ключевые концепции

### Структурные метаданные
- Класс `StructuralMetadata` предоставляет доступ к метаданным, определенным в расширении EXT_structural_metadata
- `StructuralMetadata.from(scene)` читает данные расширения, прикрепленные к загруженной сцене; `attach(scene)` записывает их обратно
- Расширение также раскрывает схемы-карты `getClasses()` и `getEnums()` файла

### Таблицы свойств
- Представлены классом `StructuralMetadata.PropertyTable`
- Каждая таблица имеет:
  - имя
  - метакласс, определяющий структуру
  - карту `getValues()`, содержащую фактические данные свойств

### Метаклассы
- Определяются классом `StructuralMetadata.ClassType`
- Описывают структуру таблицы свойств
- Содержат коллекцию определений свойств
- Каждое определение указывает:
  - имя свойства
  - тип свойства
  - другие атрибуты метаданных

### Доступ к свойствам
- Свойства доступны через карту `getValues()` таблицы свойств
- Ключ — имя свойства, как оно определено в метаклассе
- Значения доставляются как типизированные Java-массивы (byte[], boolean[], String[], EnumValue[]) для свойств массивных типов

Этот пример демонстрирует, как Aspose.3D можно использовать для чтения и обработки структурных метаданных из glTF-файлов, позволяя разработчикам получать доступ к богатой семантической информации, хранящейся вместе с 3D-геометрией.
