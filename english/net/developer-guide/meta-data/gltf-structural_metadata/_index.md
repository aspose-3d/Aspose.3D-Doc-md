---
title: "glTF Structural Metadata Example"
type: docs
linkTitle: "glTF Structural Metadata"
description: "This documentation page demonstrates how to read structural metadata from a glTF file using Aspose.3D for .NET."
weight: 11
url: /net/gltf-structural-metadata/
---

# Reading Structural Metadata from glTF Files

This sample demonstrates how to read structural metadata from a glTF file that contains EXT_structural_metadata extension using Aspose.3D API.

## Code Explanation

The following C# code loads a glTF scene with structural metadata, then reads and displays information about property tables and their properties:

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

For the `ComplexTypes.gltf` sample — which exercises the extension's array, boolean, string and enum property types — this prints:

```
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : System.Byte[] = System.Byte[][]
example_fixed_length_ARRAY_BOOLEAN : System.Boolean[] = System.Boolean[][]
example_variable_length_ARRAY_STRING : System.String[] = System.String[][]
example_fixed_length_ARRAY_ENUM : System.Enum[] = Aspose.ThreeD.Formats.GLTF.StructuralMetadata+EnumValue[][]
```

## Key Concepts

### Structural Metadata
- The `StructuralMetadata` class (in `Aspose.ThreeD.Formats.GLTF`) provides access to metadata defined in the EXT_structural_metadata extension
- `StructuralMetadata.From(scene)` reads the extension data attached to a loaded scene; `Attach(scene)` writes it back
- The extension also exposes the file's `Classes` and `Enums` schema dictionaries

### Property Tables
- Represented by the `PropertyTable` class
- Each table has:
  - A name
  - A meta class that defines the structure
  - A `Values` dictionary that contains actual property data

### Meta Classes
- Defined by the `ClassType` class
- Describe the structure of a property table
- Contain a collection of property definitions
- Each definition specifies:
  - Name of the property
  - Type of the property
  - Other metadata attributes

### Property Access
- Properties are accessed through the `Values` dictionary of a property table
- The key is the property name as defined in the meta class
- Values are delivered as typed arrays (byte, bool, string, enum) for array-typed properties

This example demonstrates how Aspose.3D can be used to read and process structural metadata from glTF files, allowing developers to access rich semantic information stored alongside 3D geometry.
