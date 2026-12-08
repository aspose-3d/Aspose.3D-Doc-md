---
title: "Compatibilidad con grupos IFC"
type: docs
linkTitle: "Compatibilidad con grupos IFC"
description: "Esta página de documentación demuestra cómo leer la jerarquía semántica de un archivo IFC usando Aspose.3D for Java."
weight: 14
url: /es/java/ifc-group/
---

# Compatibilidad con grupos IFC

## Descripción general

Los grupos IFC son una característica de Aspose.3D que permite a los desarrolladores trabajar con los grupos semánticos definidos en los archivos IFC. A diferencia de la jerarquía geométrica tradicional, los grupos IFC ofrecen una forma de representar elementos de construcción con una agrupación significativa, permitiendo una extracción y manipulación de datos más rica.

## ¿Qué es un grupo IFC?

En el formato IFC (Industry Foundation Classes) los grupos se usan para crear una jerarquía basada en la semántica que agrupa entidades relacionadas (por ejemplo, muros, puertas) bajo un identificador común. Aspose.3D expone estos grupos a través de la clase `Group`, permitiendo acceder al nombre del grupo, a su información semántica y a sus nodos hijos.

## ¿Por qué usar grupos IFC?

El uso de grupos IFC añade contexto semántico al grafo de escena, que de otro modo sería puramente geométrico, facilitando consultar, filtrar y procesar elementos de construcción según su significado en el mundo real. Simplifica tareas como extraer componentes de construcción específicos, aplicar sustituciones de materiales o generar informes detallados.

## Acceder a la información de los grupos

Los grupos se almacenan en la `Library` de la escena después de cargar el archivo IFC — recórrala e inspeccione el nombre de cada grupo, sus subgrupos y sus nodos asociados:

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

## Código de ejemplo

El siguiente ejemplo de extremo a extremo carga un archivo IFC e imprime la jerarquía semántica — primero los grupos de nivel superior, luego sus subgrupos anidados. El método de impresión recursivo es un método de su clase:

{{< highlight "java" >}}
Scene scene = Scene.fromFile("IFC4_sample_project_rvt_2022.ifc");

for (A3DObject obj : scene.getLibrary()) {
    if (obj instanceof Group && ((Group) obj).getParent() == null) {
        printGroup((Group) obj, "");
    }
}
{{< /highlight >}}

con el método de impresión recursivo definido junto a él:

{{< highlight "java" >}}
void printGroup(Group group, String indent) {
    System.out.println(indent + group.getName() + " (nodes: " + group.getNodes().size() + ")");
    for (Group child : group.getGroups()) {
        printGroup(child, indent + "  ");
    }
}
{{< /highlight >}}

Para un proyecto de ejemplo exportado desde Revit esto imprime la estructura de grupos del modelo, por ejemplo:

```
Model Group:Array Group 2:800393 (nodes: 0)
  Model Group:Array Group 1:800382 (nodes: 1)
  Model Group:Array Group 1:800384 (nodes: 1)
Model Group:Array Group 3:988384 (nodes: 1)
...
```

{{% alert color="primary" %}}

Cargar archivos IFC requiere una licencia válida — bajo la restricción de prueba el cargador lanza una `TrialException`.

{{% /alert %}}
