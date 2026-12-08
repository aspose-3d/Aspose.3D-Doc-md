---
title: "Esempio di metadati strutturali glTF"
type: docs
linkTitle: "Metadati strutturali glTF"
description: "Questa pagina di documentazione mostra come leggere i metadati strutturali da un file glTF usando Aspose.3D for Java."
weight: 11
url: /it/java/gltf-structural-metadata/
---

# Leggere i metadati strutturali dai file glTF

Questo esempio mostra come leggere i metadati strutturali da un file glTF che contiene l'estensione EXT_structural_metadata usando l'API Aspose.3D.

## Spiegazione del codice

Il seguente codice Java carica una scena glTF con metadati strutturali, poi legge e mostra informazioni sulle tabelle di proprietà e sulle loro proprietà:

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

Per il campione `ComplexTypes.gltf` — che esercita i tipi di proprietà dell'estensione: array, booleano, stringa ed enum — viene stampato:

```
property tables: 1
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : class [B = [B@...
example_fixed_length_ARRAY_BOOLEAN : class [Z = [Z@...
example_variable_length_ARRAY_STRING : class [Ljava.lang.String; = [...
example_fixed_length_ARRAY_ENUM : class [Ljava.lang.Enum; = [...
```

## Concetti chiave

### Metadati strutturali
- La classe `StructuralMetadata` fornisce accesso ai metadati definiti nell'estensione EXT_structural_metadata
- `StructuralMetadata.from(scene)` legge i dati dell'estensione allegati a una scena caricata; `attach(scene)` li riscrive
- L'estensione espone anche le mappe dello schema `getClasses()` e `getEnums()` del file

### Tabelle di proprietà
- Rappresentate dalla classe `StructuralMetadata.PropertyTable`
- Ogni tabella ha:
  - un nome
  - una metaclasse che definisce la struttura
  - una mappa `getValues()` che contiene i dati effettivi delle proprietà

### Metaclassi
- Definite dalla classe `StructuralMetadata.ClassType`
- Descrivono la struttura di una tabella di proprietà
- Contengono una collezione di definizioni di proprietà
- Ogni definizione specifica:
  - il nome della proprietà
  - il tipo della proprietà
  - altri attributi dei metadati

### Accesso alle proprietà
- Le proprietà si raggiungono tramite la mappa `getValues()` di una tabella di proprietà
- La chiave è il nome della proprietà così come definito nella metaclasse
- I valori vengono consegnati come array Java tipizzati (byte[], boolean[], String[], EnumValue[]) per le proprietà di tipo array

Questo esempio mostra come Aspose.3D possa essere usato per leggere ed elaborare metadati strutturali dai file glTF, permettendo agli sviluppatori di accedere alle ricche informazioni semantiche memorizzate insieme alla geometria 3D.
