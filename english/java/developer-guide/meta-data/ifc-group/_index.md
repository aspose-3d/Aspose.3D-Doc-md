---
title: "IFC Group Support"
type: docs
linkTitle: "IFC Group Support"
description: "This documentation page demonstrates how to read semantic hierarchy from an IFC file using Aspose.3D for Java."
weight: 14
url: /java/ifc-group/
---

# IFC Group Support

## Overview

IFC Group is a feature in Aspose.3D that enables developers to work with semantic groups defined in IFC files. Unlike the traditional geometric hierarchy, IFC Group provides a way to represent building elements with meaningful grouping, allowing richer data extraction and manipulation.

## What is IFC Group?

In the IFC (Industry Foundation Classes) format, groups are used to create a semantic-based hierarchy that groups related entities (e.g., walls, doors) under a common identifier. Aspose.3D exposes these groups through the `Group` class, allowing access to the group's name, semantic information, and child nodes.

## Why Use IFC Group?

Using IFC Group adds semantic context to the otherwise purely geometric scene graph, making it easier to query, filter, and process building elements based on their real-world meaning. It simplifies tasks such as extracting specific building components, applying material overrides, or generating detailed reports.

## Accessing Group Information

Groups are stored in the scene's `Library` after the IFC file is loaded — iterate it and inspect each group's name, sub groups and associated nodes:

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

## Sample Code

The following end-to-end example loads an IFC file and prints the semantic hierarchy — top-level groups first, then their nested sub groups. The recursive printer is a method of your class:

{{< highlight "java" >}}
Scene scene = Scene.fromFile("IFC4_sample_project_rvt_2022.ifc");

for (A3DObject obj : scene.getLibrary()) {
    if (obj instanceof Group && ((Group) obj).getParent() == null) {
        printGroup((Group) obj, "");
    }
}
{{< /highlight >}}

with the recursive printer defined alongside it:

{{< highlight "java" >}}
void printGroup(Group group, String indent) {
    System.out.println(indent + group.getName() + " (nodes: " + group.getNodes().size() + ")");
    for (Group child : group.getGroups()) {
        printGroup(child, indent + "  ");
    }
}
{{< /highlight >}}

For a Revit-exported sample project this prints the model group structure, for example:

```
Model Group:Array Group 2:800393 (nodes: 0)
  Model Group:Array Group 1:800382 (nodes: 1)
  Model Group:Array Group 1:800384 (nodes: 1)
Model Group:Array Group 3:988384 (nodes: 1)
...
```

{{% alert color="primary" %}}

Loading IFC files requires a valid license — under the trial restriction the loader throws `TrialException`.

{{% /alert %}}
