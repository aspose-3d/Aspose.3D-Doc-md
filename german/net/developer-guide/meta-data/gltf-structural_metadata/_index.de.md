---
title: "Beispiel für glTF-strukturierte Metadaten"
type: docs
linkTitle: "glTF-strukturierte Metadaten"
description: "Diese Dokumentationsseite zeigt, wie man strukturierte Metadaten aus einer glTF-Datei mit Aspose.3D for .NET liest."
weight: 11
url: /de/net/gltf-structural-metadata/
---

# Strukturierte Metadaten aus glTF-Dateien lesen

Dieses Beispiel zeigt, wie man mit der Aspose.3D-API strukturierte Metadaten aus einer glTF-Datei liest, die die Erweiterung EXT_structural_metadata enthält.

## Codeerklärung

Der folgende C#-Code lädt eine glTF-Szene mit strukturierten Metadaten und liest dann Informationen über die Eigenschaftstabellen und ihre Eigenschaften aus:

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

Für das Beispiel `ComplexTypes.gltf` — das die Array-, Bool-, String- und Enum-Eigenschaftstypen der Erweiterung übt — gibt dies aus:

```
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : System.Byte[] = System.Byte[][]
example_fixed_length_ARRAY_BOOLEAN : System.Boolean[] = System.Boolean[][]
example_variable_length_ARRAY_STRING : System.String[] = System.String[][]
example_fixed_length_ARRAY_ENUM : System.Enum[] = Aspose.ThreeD.Formats.GLTF.StructuralMetadata+EnumValue[][]
```

## Schlüsselkonzepte

### Strukturierte Metadaten
- Die Klasse `StructuralMetadata` (in `Aspose.ThreeD.Formats.GLTF`) bietet Zugriff auf die von der Erweiterung EXT_structural_metadata definierten Metadaten
- `StructuralMetadata.From(scene)` liest die an eine geladene Szene angehängten Erweiterungsdaten; `Attach(scene)` schreibt sie zurück
- Die Erweiterung legt auch die Schema-Wörterbücher `Classes` und `Enums` der Datei offen

### Eigenschaftstabellen
- Repräsentiert durch die Klasse `PropertyTable`
- Jede Tabelle hat:
  - Einen Namen
  - Eine Meta-Klasse, die die Struktur definiert
  - Ein `Values`-Wörterbuch mit den eigentlichen Eigenschaftsdaten

### Meta-Klassen
- Definiert durch die Klasse `ClassType`
- Beschreiben die Struktur einer Eigenschaftstabelle
- Enthalten eine Sammlung von Eigenschaftsdefinitionen
- Jede Definition spezifiziert:
  - Den Namen der Eigenschaft
  - Den Typ der Eigenschaft
  - Weitere Metadatenattribute

### Eigenschaftszugriff
- Eigenschaften werden über das `Values`-Wörterbuch einer Eigenschaftstabelle abgerufen
- Der Schlüssel ist der in der Meta-Klasse definierte Eigenschaftsname
- Werte werden als typisierte Arrays (byte, bool, string, enum) für Array-Eigenschaften geliefert

Dieses Beispiel zeigt, wie Aspose.3D strukturierte Metadaten aus glTF-Dateien lesen und verarbeiten kann, sodass Entwickler auf reichhaltige semantische Informationen zugreifen können, die zusammen mit der 3D-Geometrie gespeichert sind.
