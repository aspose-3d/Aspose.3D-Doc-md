---
title: "Exemple de métadonnées structurelles glTF"
type: docs
linkTitle: "Métadonnées structurelles glTF"
description: "Cette page de documentation montre comment lire des métadonnées structurelles depuis un fichier glTF avec Aspose.3D for Java."
weight: 11
url: /fr/java/gltf-structural-metadata/
---

# Lire les métadonnées structurelles des fichiers glTF

Cet exemple montre comment lire des métadonnées structurelles depuis un fichier glTF contenant l'extension EXT_structural_metadata à l'aide de l'API Aspose.3D.

## Explication du code

Le code Java suivant charge une scène glTF avec des métadonnées structurelles, puis lit et affiche des informations sur les tables de propriétés et leurs propriétés :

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

Pour l'échantillon `ComplexTypes.gltf` — qui exerce les types de propriétés de l'extension : tableau, booléen, chaîne et énumération — cela imprime :

```
property tables: 1
Property Table Example property table, type name : exampleMetadataClass
example_variable_length_ARRAY_normalized_UINT8 : class [B = [B@...
example_fixed_length_ARRAY_BOOLEAN : class [Z = [Z@...
example_variable_length_ARRAY_STRING : class [Ljava.lang.String; = [...
example_fixed_length_ARRAY_ENUM : class [Ljava.lang.Enum; = [...
```

## Concepts clés

### Métadonnées structurelles
- La classe `StructuralMetadata` donne accès aux métadonnées définies dans l'extension EXT_structural_metadata
- `StructuralMetadata.from(scene)` lit les données d'extension attachées à une scène chargée ; `attach(scene)` les réécrit
- L'extension expose également les cartes de schéma `getClasses()` et `getEnums()` du fichier

### Tables de propriétés
- Représentées par la classe `StructuralMetadata.PropertyTable`
- Chaque table possède :
  - un nom
  - une métaclasse qui définit la structure
  - une carte `getValues()` contenant les données réelles des propriétés

### Métaclasses
- Définies par la classe `StructuralMetadata.ClassType`
- Décrivent la structure d'une table de propriétés
- Contiennent une collection de définitions de propriétés
- Chaque définition précise :
  - le nom de la propriété
  - le type de la propriété
  - d'autres attributs de métadonnées

### Accès aux propriétés
- Les propriétés sont accessibles via la carte `getValues()` d'une table de propriétés
- La clé est le nom de la propriété tel que défini dans la métaclasse
- Les valeurs sont livrées sous forme de tableaux Java typés (byte[], boolean[], String[], EnumValue[]) pour les propriétés de type tableau

Cet exemple montre comment Aspose.3D peut être utilisé pour lire et traiter des métadonnées structurelles de fichiers glTF, permettant aux développeurs d'accéder aux informations sémantiques riches stockées aux côtés de la géométrie 3D.
