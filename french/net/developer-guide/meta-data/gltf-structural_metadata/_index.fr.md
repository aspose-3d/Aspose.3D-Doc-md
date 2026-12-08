---
title: "Exemple de métadonnées structurées glTF"
type: docs
linkTitle: "Métadonnées structurées glTF"
description: "Cette page de documentation montre comment lire des métadonnées structurées depuis un fichier glTF avec Aspose.3D for .NET."
weight: 11
url: /fr/net/gltf-structural-metadata/
---

# Lire les métadonnées structurées depuis des fichiers glTF

Cet exemple montre comment lire des métadonnées structurées depuis un fichier glTF contenant l'extension EXT_structural_metadata avec l'API Aspose.3D.

## Explication du code

Le code C# suivant charge une scène glTF avec des métadonnées structurées, puis lit et affiche des informations sur les tables de propriétés et leurs propriétés :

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

Pour l'échantillon `ComplexTypes.gltf` — qui exerce les types de propriétés tableau, booléen, chaîne et énumération de l'extension — cela imprime :

```
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : System.Byte[] = System.Byte[][]
example_fixed_length_ARRAY_BOOLEAN : System.Boolean[] = System.Boolean[][]
example_variable_length_ARRAY_STRING : System.String[] = System.String[][]
example_fixed_length_ARRAY_ENUM : System.Enum[] = Aspose.ThreeD.Formats.GLTF.StructuralMetadata+EnumValue[][]
```

## Concepts clés

### Métadonnées structurées
- La classe `StructuralMetadata` (dans `Aspose.ThreeD.Formats.GLTF`) donne accès aux métadonnées définies par l'extension EXT_structural_metadata
- `StructuralMetadata.From(scene)` lit les données d'extension attachées à une scène chargée ; `Attach(scene)` les réécrit
- L'extension expose aussi les dictionnaires de schéma `Classes` et `Enums` du fichier

### Tables de propriétés
- Représentées par la classe `PropertyTable`
- Chaque table a :
  - Un nom
  - Une méta-classe qui définit la structure
  - Un dictionnaire `Values` contenant les données de propriétés réelles

### Méta-classes
- Définies par la classe `ClassType`
- Décrivent la structure d'une table de propriétés
- Contiennent une collection de définitions de propriétés
- Chaque définition spécifie :
  - Le nom de la propriété
  - Le type de la propriété
  - D'autres attributs de métadonnées

### Accès aux propriétés
- Les propriétés se consultent via le dictionnaire `Values` d'une table de propriétés
- La clé est le nom de la propriété défini dans la méta-classe
- Les valeurs sont livrées comme tableaux typés (byte, bool, string, enum) pour les propriétés de type tableau

Cet exemple montre comment Aspose.3D peut lire et traiter les métadonnées structurées des fichiers glTF, permettant aux développeurs d'accéder à des informations sémantiques riches stockées aux côtés de la géométrie 3D.
