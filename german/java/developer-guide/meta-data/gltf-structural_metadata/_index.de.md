---
title: "Beispiel für strukturelle glTF-Metadaten"
type: docs
linkTitle: "Strukturelle glTF-Metadaten"
description: "Diese Dokumentationsseite zeigt, wie man mit Aspose.3D for Java strukturelle Metadaten aus einer glTF-Datei liest."
weight: 11
url: /de/java/gltf-structural-metadata/
---

# Strukturelle Metadaten aus glTF-Dateien lesen

Dieses Beispiel zeigt, wie man mit der Aspose.3D-API strukturelle Metadaten aus einer glTF-Datei liest, die die Erweiterung EXT_structural_metadata enthält.

## Codeerklärung

Der folgende Java-Code lädt eine glTF-Szene mit strukturellen Metadaten und liest dann Informationen über die Eigenschaftstabellen und deren Eigenschaften aus:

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

Für das Beispiel `ComplexTypes.gltf` — das die Array-, Boolean-, String- und Enum-Eigenschaftstypen der Erweiterung ausübt — wird ausgegeben:

```
property tables: 1
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : class [B = [B@...
example_fixed_length_ARRAY_BOOLEAN : class [Z = [Z@...
example_variable_length_ARRAY_STRING : class [Ljava.lang.String; = [...
example_fixed_length_ARRAY_ENUM : class [Ljava.lang.Enum; = [...
```

## Schlüsselkonzepte

### Strukturelle Metadaten
- Die Klasse `StructuralMetadata` bietet Zugriff auf die in der Erweiterung EXT_structural_metadata definierten Metadaten
- `StructuralMetadata.from(scene)` liest die an eine geladene Szene angehängten Erweiterungsdaten; `attach(scene)` schreibt sie zurück
- Die Erweiterung legt außerdem die Schema-Maps `getClasses()` und `getEnums()` der Datei offen

### Eigenschaftstabellen
- Repräsentiert durch die Klasse `StructuralMetadata.PropertyTable`
- Jede Tabelle hat:
  - einen Namen
  - eine Metaklasse, die die Struktur definiert
  - eine `getValues()`-Map, die die tatsächlichen Eigenschaftsdaten enthält

### Metaklassen
- Definiert durch die Klasse `StructuralMetadata.ClassType`
- Beschreiben die Struktur einer Eigenschaftstabelle
- Enthalten eine Sammlung von Eigenschaftsdefinitionen
- Jede Definition spezifiziert:
  - den Namen der Eigenschaft
  - den Typ der Eigenschaft
  - weitere Metadaten-Attribute

### Eigenschaftszugriff
- Eigenschaften werden über die `getValues()`-Map einer Eigenschaftstabelle zugegriffen
- Der Schlüssel ist der Eigenschaftsname, wie er in der Metaklasse definiert ist
- Werte werden als typisierte Java-Arrays (byte[], boolean[], String[], EnumValue[]) für Array-typisierte Eigenschaften geliefert

Dieses Beispiel zeigt, wie Aspose.3D zum Lesen und Verarbeiten struktureller Metadaten aus glTF-Dateien verwendet werden kann, sodass Entwickler auf die reichhaltigen semantischen Informationen zugreifen können, die neben der 3D-Geometrie gespeichert sind.
