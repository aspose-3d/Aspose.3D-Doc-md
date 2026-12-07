---
title: "glTF Structural Metadata Example"
type: docs
linkTitle: "glTF Structural Metadata"
description: "This documentation page demonstrates how to read structural metadata from a glTF file using Aspose.3D for Java."
weight: 11
url: /java/gltf-structural-metadata/
---

# Reading Structural Metadata from glTF Files

This sample demonstrates how to read structural metadata from a glTF file that contains EXT_structural_metadata extension using Aspose.3D API.

## Code Explanation

The following Java code loads a glTF scene with structural metadata, then reads and displays information about property tables and their properties:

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

For the `ComplexTypes.gltf` sample — which exercises the extension's array, boolean, string and enum property types — this prints:

```
property tables: 1
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : class [B = [B@...
example_fixed_length_ARRAY_BOOLEAN : class [Z = [Z@...
example_variable_length_ARRAY_STRING : class [Ljava.lang.String; = [...
example_fixed_length_ARRAY_ENUM : class [Ljava.lang.Enum; = [...
```

## Key Concepts

### Structural Metadata
- The `StructuralMetadata` class provides access to metadata defined in the EXT_structural_metadata extension
- `StructuralMetadata.from(scene)` reads the extension data attached to a loaded scene; `attach(scene)` writes it back
- The extension also exposes the file's `getClasses()` and `getEnums()` schema maps

### Property Tables
- Represented by the `StructuralMetadata.PropertyTable` class
- Each table has:
  - A name
  - A meta class that defines the structure
  - A `getValues()` map that contains actual property data

### Meta Classes
- Defined by the `StructuralMetadata.ClassType` class
- Describe the structure of a property table
- Contain a collection of property definitions
- Each definition specifies:
  - Name of the property
  - Type of the property
  - Other metadata attributes

### Property Access
- Properties are accessed through the `getValues()` map of a property table
- The key is the property name as defined in the meta class
- Values are delivered as typed Java arrays (byte[], boolean[], String[], EnumValue[]) for array-typed properties

This example demonstrates how Aspose.3D can be used to read and process structural metadata from glTF files, allowing developers to access rich semantic information stored alongside 3D geometry.
