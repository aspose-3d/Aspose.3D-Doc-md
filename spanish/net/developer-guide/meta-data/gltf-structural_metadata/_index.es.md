---
title: "Ejemplo de metadatos estructurales glTF"
type: docs
linkTitle: "Metadatos estructurales glTF"
description: "Esta página de documentación demuestra cómo leer metadatos estructurales de un archivo glTF con Aspose.3D for .NET."
weight: 11
url: /es/net/gltf-structural-metadata/
---

# Leer metadatos estructurales de archivos glTF

Este ejemplo demuestra cómo leer metadatos estructurales de un archivo glTF que contiene la extensión EXT_structural_metadata usando la API de Aspose.3D.

## Explicación del código

El siguiente código C# carga una escena glTF con metadatos estructurales, luego lee y muestra información sobre las tablas de propiedades y sus propiedades:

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

Para la muestra `ComplexTypes.gltf` — que ejercita los tipos de propiedad matriz, booleano, cadena y enumeración de la extensión — esto imprime:

```
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : System.Byte[] = System.Byte[][]
example_fixed_length_ARRAY_BOOLEAN : System.Boolean[] = System.Boolean[][]
example_variable_length_ARRAY_STRING : System.String[] = System.String[][]
example_fixed_length_ARRAY_ENUM : System.Enum[] = Aspose.ThreeD.Formats.GLTF.StructuralMetadata+EnumValue[][]
```

## Conceptos clave

### Metadatos estructurales
- La clase `StructuralMetadata` (en `Aspose.ThreeD.Formats.GLTF`) da acceso a los metadatos definidos por la extensión EXT_structural_metadata
- `StructuralMetadata.From(scene)` lee los datos de la extensión adjuntos a una escena cargada; `Attach(scene)` los vuelve a escribir
- La extensión también expone los diccionarios de esquema `Classes` y `Enums` del archivo

### Tablas de propiedades
- Representadas por la clase `PropertyTable`
- Cada tabla tiene:
  - Un nombre
  - Una metaclase que define la estructura
  - Un diccionario `Values` que contiene los datos de propiedades reales

### Metaclases
- Definidas por la clase `ClassType`
- Describen la estructura de una tabla de propiedades
- Contienen una colección de definiciones de propiedades
- Cada definición especifica:
  - El nombre de la propiedad
  - El tipo de la propiedad
  - Otros atributos de metadatos

### Acceso a las propiedades
- Las propiedades se acceden mediante el diccionario `Values` de una tabla de propiedades
- La clave es el nombre de la propiedad definido en la metaclase
- Los valores se entregan como matrices tipadas (byte, bool, string, enum) para las propiedades de tipo matriz

Este ejemplo demuestra cómo Aspose.3D puede leer y procesar metadatos estructurales de archivos glTF, permitiendo a los desarrolladores acceder a rica información semántica almacenada junto a la geometría 3D.
