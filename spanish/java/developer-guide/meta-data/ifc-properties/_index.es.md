---
title: "Compatibilidad con propiedades IFC"
type: docs
linkTitle: "Compatibilidad con propiedades IFC"
description: "Esta página de documentación demuestra cómo leer propiedades de un archivo IFC usando Aspose.3D for Java."
weight: 15
url: /es/java/ifc-properties/
---

## Descripción general

La compatibilidad con propiedades IFC es una característica de Aspose.3D que permite a los desarrolladores leer los conjuntos de propiedades y las cantidades de elementos definidas en los archivos IFC. Estas propiedades se almacenan en las entidades `IFCPROPERTYSET` y `IFCELEMENTQUANTITY` y se puede acceder a ellas mediante el método `A3DObject.getProperty`.

## ¿Qué es la compatibilidad con propiedades IFC?

En el esquema IFC, los elementos de construcción pueden tener conjuntos de propiedades asociados (`IFCPROPERTYSET`) y cantidades de elementos (`IFCELEMENTQUANTITY`). Aspose.3D los mapea a una interfaz de propiedades genérica, expuesta mediante `A3DObject.getProperty(String propertyName)`. Esto permite recuperar valores como la resistencia al fuego, la transmitancia térmica o las cantidades de material directamente desde el modelo 3D.

## ¿Por qué usar la compatibilidad con propiedades IFC?

* Acceder a datos semánticos ricos sin analizar el archivo IFC manualmente.
* Habilitar procesos posteriores como la estimación de costos, la verificación de cumplimiento o la exportación de datos.
* Combinar información geométrica y no geométrica en un único flujo de trabajo.

## Lectura de propiedades IFC

Cargue el archivo IFC, recorra la jerarquía de nodos y lea las propiedades de un elemento:

{{< highlight "java" >}}
Scene scene = Scene.fromFile("sample.ifc");

// Collect the nodes and inspect their properties
java.util.Deque<Node> stack = new java.util.ArrayDeque<>();
stack.push(scene.getRootNode());
while (!stack.isEmpty()) {
    Node node = stack.pop();
    for (Node child : node.getChildNodes())
        stack.push(child);

    for (Property property : node.getProperties()) {
        if (property.getName().startsWith("ifc:"))
            System.out.println(node.getName() + ": " + property.getName() + " = " + property.getValue());
    }
}
{{< /highlight >}}

Para el archivo de ejemplo esto imprime, por ejemplo:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

Los elementos estructurales también llevan propiedades de dimensiones — por ejemplo, `ifc:Length` se lee como `82.5` en una viga de este ejemplo.

### Leer una propiedad por nombre

`getProperty` devuelve directamente el valor de la propiedad, o `null` cuando la propiedad no existe. Para comprobar primero la existencia, use la colección de propiedades:

{{< highlight "java" >}}
// Any node loaded from the IFC file - here the first node carrying ifc:Length
Node beam = /* pick a node from the walk above */;

// Get a property value by name, or null when absent
Object length = beam.getProperty("ifc:Length"); // 82.5 on this sample

// Or check existence first, then read the value
Property prop = beam.getProperties().findProperty("ifc:Length");
if (prop != null)
    System.out.println("Length: " + prop.getValue()); // Length: 82.5
{{< /highlight >}}

### Notas

* Los nombres de propiedades definidos en un archivo IFC llevan el prefijo `ifc:` para evitar conflictos con las propiedades nativas.
* Los nombres de propiedades distinguen mayúsculas y minúsculas y deben coincidir exactamente con los nombres definidos en el archivo IFC.
* `getProperty` devuelve un `Object`; conviértalo al tipo apropiado (por ejemplo, `Double`, `String`) según sea necesario.
* Este código de ejemplo demuestra la recuperación de propiedades desde `Node`; sin embargo, cualquier descendiente de `A3DObject` puede usar `getProperty`.
