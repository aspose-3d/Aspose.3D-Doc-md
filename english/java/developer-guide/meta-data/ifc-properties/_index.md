---
title: "IFC Property Support"
type: docs
linkTitle: "IFC Property Support"
description: "This documentation page demonstrates how to read properties from an IFC file using Aspose.3D for Java."
weight: 15
url: /java/ifc-properties/
---

## Overview

IFC Property Support is a feature in Aspose.3D that allows developers to read property sets and element quantities defined in IFC files. These properties are stored in `IFCPROPERTYSET` and `IFCELEMENTQUANTITY` entities and can be accessed through the `A3DObject.getProperty` method.

## What is IFC Property Support?

In the IFC schema, building elements can have associated property sets (`IFCPROPERTYSET`) and element quantities (`IFCELEMENTQUANTITY`). Aspose.3D maps these to a generic property interface, exposing them via `A3DObject.getProperty(String propertyName)`. This enables retrieval of values such as fire rating, thermal transmittance, or material quantities directly from the 3D model.

## Why Use IFC Property Support?

* Access rich semantic data without parsing the IFC file manually.
* Enable downstream processes such as cost estimation, compliance checking, or data export.
* Combine geometric and non-geometric information in a single workflow.

## Reading IFC Properties

Load the IFC file, walk the node hierarchy and read the properties of an element:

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

For the sample file this prints, for example:

```
a33: ifc:Surface treatment = Red oxide
a34: ifc:Surface treatment = Red oxide
rb2: ifc:Surface treatment = Red oxide
a32: ifc:Surface treatment = Red oxide
a6: ifc:Surface treatment = Red oxide
...
```

Structural members also carry dimension properties — for example `ifc:Length` reads back as `82.5` on one beam of this sample.

### Reading a Property by Name

`getProperty` returns the property's value directly, or `null` when the property does not exist. To check for existence first, use the property collection:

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

### Notes

* Property names defined in an IFC file are prefixed with `ifc:` to avoid conflicts with native properties.
* Property names are case-sensitive and must match the names defined in the IFC file.
* `getProperty` returns an `Object`; cast to the appropriate type (e.g., `Double`, `String`) as needed.
* This sample code demonstrates retrieving properties from `Node`; however, any descendant of `A3DObject` can use `getProperty`.
