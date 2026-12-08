---
title: "Prise en charge des groupes IFC"
type: docs
linkTitle: "Prise en charge des groupes IFC"
description: "Cette page de documentation montre comment lire la hiérarchie sémantique d'un fichier IFC avec Aspose.3D for Java."
weight: 14
url: /fr/java/ifc-group/
---

# Prise en charge des groupes IFC

## Aperçu

Les groupes IFC sont une fonctionnalité d'Aspose.3D qui permet aux développeurs de travailler avec les groupes sémantiques définis dans les fichiers IFC. Contrairement à la hiérarchie géométrique traditionnelle, les groupes IFC offrent un moyen de représenter des éléments de bâtiment avec un regroupement significatif, permettant une extraction et une manipulation de données plus riches.

## Qu'est-ce qu'un groupe IFC ?

Dans le format IFC (Industry Foundation Classes), les groupes servent à créer une hiérarchie basée sur la sémantique qui rassemble des entités liées (par exemple murs, portes) sous un identifiant commun. Aspose.3D expose ces groupes via la classe `Group`, permettant d'accéder au nom du groupe, à ses informations sémantiques et à ses nœuds enfants.

## Pourquoi utiliser les groupes IFC ?

L'utilisation des groupes IFC ajoute un contexte sémantique au graphe de scène autrement purement géométrique, ce qui facilite l'interrogation, le filtrage et le traitement des éléments de bâtiment selon leur signification réelle. Cela simplifie des tâches comme l'extraction de composants de bâtiment spécifiques, l'application de substitutions de matériaux ou la génération de rapports détaillés.

## Accéder aux informations de groupe

Les groupes sont stockés dans la `Library` de la scène après le chargement du fichier IFC — parcourez-la et examinez le nom de chaque groupe, ses sous-groupes et ses nœuds associés :

{{< highlight "java" >}}
// Load an IFC file
Scene scene = Scene.fromFile("IFC4_sample_project_rvt_2022.ifc");

// Iterate over groups
for (A3DObject obj : scene.getLibrary()) {
    if (obj instanceof Group) {
        Group group = (Group) obj;
        System.out.println("Group Name: " + group.getName());
        System.out.println(" Sub Groups: " + group.getGroups().size());
        System.out.println(" Associated Nodes: " + group.getNodes().size());
    }
}
{{< /highlight >}}

## Exemple de code

L'exemple de bout en bout suivant charge un fichier IFC et imprime la hiérarchie sémantique — les groupes de premier niveau d'abord, puis leurs sous-groupes imbriqués. La méthode d'impression récursive est une méthode de votre classe :

{{< highlight "java" >}}
Scene scene = Scene.fromFile("IFC4_sample_project_rvt_2022.ifc");

for (A3DObject obj : scene.getLibrary()) {
    if (obj instanceof Group && ((Group) obj).getParent() == null) {
        printGroup((Group) obj, "");
    }
}
{{< /highlight >}}

avec la méthode d'impression récursive définie à côté :

{{< highlight "java" >}}
void printGroup(Group group, String indent) {
    System.out.println(indent + group.getName() + " (nodes: " + group.getNodes().size() + ")");
    for (Group child : group.getGroups()) {
        printGroup(child, indent + "  ");
    }
}
{{< /highlight >}}

Pour un exemple de projet exporté depuis Revit, cela imprime la structure des groupes du modèle, par exemple :

```
Model Group:Array Group 2:800393 (nodes: 0)
  Model Group:Array Group 1:800382 (nodes: 1)
  Model Group:Array Group 1:800384 (nodes: 1)
Model Group:Array Group 3:988384 (nodes: 1)
...
```

{{% alert color="primary" %}}

Le chargement de fichiers IFC nécessite une licence valide — sous la restriction d'essai, le chargeur lève une `TrialException`.

{{% /alert %}}
