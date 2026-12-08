---
title: "Exempel på strukturella glTF-metadata"
type: docs
linkTitle: "Strukturella glTF-metadata"
description: "Denna dokumentationssida visar hur man läser strukturella metadata från en glTF-fil med Aspose.3D for Java."
weight: 11
url: /sv/java/gltf-structural-metadata/
---

# Läsa strukturella metadata från glTF-filer

Detta exempel visar hur man läser strukturella metadata från en glTF-fil som innehåller tillägget EXT_structural_metadata med Aspose.3D-API:et.

## Kodförklaring

Följande Java-kod läser in en glTF-scen med strukturella metadata och läser sedan ut och visar information om egenskapstabellerna och deras egenskaper:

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

För exempelfilen `ComplexTypes.gltf` — som övar på utökningens egenskapstyper: array, boolesk, sträng och uppräkning — skrivs detta ut:

```
property tables: 1
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : class [B = [B@...
example_fixed_length_ARRAY_BOOLEAN : class [Z = [Z@...
example_variable_length_ARRAY_STRING : class [Ljava.lang.String; = [...
example_fixed_length_ARRAY_ENUM : class [Ljava.lang.Enum; = [...
```

## Nyckelkoncept

### Strukturella metadata
- Klassen `StructuralMetadata` ger tillgång till de metadata som definieras i tillägget EXT_structural_metadata
- `StructuralMetadata.from(scene)` läser tilläggsdata som är fästa vid en inläst scen; `attach(scene)` skriver tillbaka den
- Tillägget exponerar även filens schemakartor `getClasses()` och `getEnums()`

### Egenskapstabeller
- Representerade av klassen `StructuralMetadata.PropertyTable`
- Varje tabell har:
  - ett namn
  - en metaklass som definierar strukturen
  - en karta `getValues()` som innehåller egenskapernas faktiska data

### Metaklasser
- Definieras av klassen `StructuralMetadata.ClassType`
- Beskriver strukturen på en egenskapstabell
- Innehåller en samling egenskapsdefinitioner
- Varje definition specificerar:
  - egenskapens namn
  - egenskapens typ
  - andra metadataattribut

### Egenskapsåtkomst
- Egenskaper nås via en egenskapstabells karta `getValues()`
- Nyckeln är egenskapsnamnet såsom det är definierat i metaklassen
- Värden levereras som typade Java-arrayer (byte[], boolean[], String[], EnumValue[]) för array-typade egenskaper

Detta exempel visar hur Aspose.3D kan användas för att läsa och bearbeta strukturella metadata från glTF-filer, vilket låter utvecklare komma åt den rika semantiska information som lagras tillsammans med 3D-geometrin.
