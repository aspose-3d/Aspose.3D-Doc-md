---
title: "Esempio di metadati strutturali glTF"
type: docs
linkTitle: "Metadati strutturali glTF"
description: "Questa pagina mostra come leggere metadati strutturali da un file glTF con Aspose.3D for .NET."
weight: 11
url: /it/net/gltf-structural-metadata/
---

# Leggere metadati strutturali dai file glTF

Questo esempio mostra come leggere metadati strutturali da un file glTF contenente l'estensione EXT_structural_metadata usando l'API Aspose.3D.

## Spiegazione del codice

Il seguente codice C# carica una scena glTF con metadati strutturali, poi legge e visualizza informazioni sulle tabelle delle proprietà e sulle loro proprietà:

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

Per il campione `ComplexTypes.gltf` — che esercita i tipi di proprietà array, booleano, stringa ed enum dell'estensione — stampa:

```
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : System.Byte[] = System.Byte[][]
example_fixed_length_ARRAY_BOOLEAN : System.Boolean[] = System.Boolean[][]
example_variable_length_ARRAY_STRING : System.String[] = System.String[][]
example_fixed_length_ARRAY_ENUM : System.Enum[] = Aspose.ThreeD.Formats.GLTF.StructuralMetadata+EnumValue[][]
```

## Concetti chiave

### Metadati strutturali
- La classe `StructuralMetadata` (in `Aspose.ThreeD.Formats.GLTF`) dà accesso ai metadati definiti dall'estensione EXT_structural_metadata
- `StructuralMetadata.From(scene)` legge i dati dell'estensione allegati a una scena caricata; `Attach(scene)` li riscrive
- L'estensione espone anche i dizionari di schema `Classes` e `Enums` del file

### Tabelle delle proprietà
- Rappresentate dalla classe `PropertyTable`
- Ogni tabella ha:
  - Un nome
  - Una meta-classe che definisce la struttura
  - Un dizionario `Values` contenente i dati delle proprietà effettivi

### Meta-classi
- Definite dalla classe `ClassType`
- Descrivono la struttura di una tabella delle proprietà
- Contengono una collezione di definizioni di proprietà
- Ogni definizione specifica:
  - Il nome della proprietà
  - Il tipo della proprietà
  - Altri attributi dei metadati

### Accesso alle proprietà
- Le proprietà si accedono tramite il dizionario `Values` di una tabella delle proprietà
- La chiave è il nome della proprietà definito nella meta-classe
- I valori sono consegnati come array tipizzati (byte, bool, string, enum) per le proprietà di tipo array

Questo esempio mostra come Aspose.3D può leggere ed elaborare metadati strutturali dai file glTF, permettendo agli sviluppatori di accedere a ricche informazioni semantiche memorizzate insieme alla geometria 3D.
