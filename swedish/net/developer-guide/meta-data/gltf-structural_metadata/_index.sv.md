---
title: "Exempel på glTF-strukturerade metadata"
type: docs
linkTitle: "glTF-strukturerade metadata"
description: "Denna dokumentationssida visar hur man läser strukturerade metadata från en glTF-fil med Aspose.3D for .NET."
weight: 11
url: /sv/net/gltf-structural-metadata/
---

# Läsa strukturerade metadata från glTF-filer

Detta exempel visar hur man läser strukturerade metadata från en glTF-fil som innehåller tillägget EXT_structural_metadata med Aspose.3D-API:et.

## Kodförklaring

Följande C#-kod läser in en glTF-scen med strukturerade metadata och läser sedan och visar information om egenskapstabellerna och deras egenskaper:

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

För sampeln `ComplexTypes.gltf` — som övar extensionens array-, bool-, sträng- och enum-egenskapstyper — skriver detta ut:

```
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : System.Byte[] = System.Byte[][]
example_fixed_length_ARRAY_BOOLEAN : System.Boolean[] = System.Boolean[][]
example_variable_length_ARRAY_STRING : System.String[] = System.String[][]
example_fixed_length_ARRAY_ENUM : System.Enum[] = Aspose.ThreeD.Formats.GLTF.StructuralMetadata+EnumValue[][]
```

## Nyckelkoncept

### Strukturerade metadata
- Klassen `StructuralMetadata` (i `Aspose.ThreeD.Formats.GLTF`) ger tillgång till metadata definierade av tillägget EXT_structural_metadata
- `StructuralMetadata.From(scene)` läser tilläggets data som bifogats en inläst scen; `Attach(scene)` skriver tillbaka den
- Tillägget exponerar också filens schemadictionary `Classes` och `Enums`

### Egenskapstabeller
- Representerade av klassen `PropertyTable`
- Varje tabell har:
  - Ett namn
  - En metaklass som definierar strukturen
  - En `Values`-ordlista som innehåller faktiska egenskapsdata

### Metaklasser
- Definierade av klassen `ClassType`
- Beskriver strukturen på en egenskapstabell
- Innehåller en samling egenskapsdefinitioner
- Varje definition specificerar:
  - Egenskapens namn
  - Egenskapens typ
  - Andra metadataattribut

### Egenskapsåtkomst
- Egenskaper nås via en egenskapstabells `Values`-ordlista
- Nyckeln är egenskapsnamnet definierat i metaklassen
- Värden levereras som typiserade arrayer (byte, bool, string, enum) för array-typade egenskaper

Detta exempel visar hur Aspose.3D kan läsa och bearbeta strukturerade metadata från glTF-filer, vilket låter utvecklare komma åt rik semantisk information som lagras tillsammans med 3D-geometrin.
