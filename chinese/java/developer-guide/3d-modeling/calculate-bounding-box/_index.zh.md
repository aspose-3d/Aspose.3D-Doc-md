---
title: 计算包围盒
type: docs
weight: 45
url: /zh/java/calculate-bounding-box/
description: "Aspose.3D for Java 允许您计算节点或实体的包围盒——框住几何体的轴对齐范围,可用于取景相机、剔除和测量模型。"
---

# **计算包围盒**

包围盒是框住一段几何体的轴对齐范围。Aspose.3D 通过 `getBoundingBox` 从实体的真实几何体计算它,`Entity` 和 `Node` 都暴露了该方法——可用于相机自动取景、视锥剔除或测量模型:

{{< highlight "java" >}}
Scene scene = new Scene(new Box(4, 6, 8).toMesh());
Node node = scene.getRootNode().getChildNodes().get(0);

BoundingBox bbox = node.getBoundingBox();
System.out.println("minimum : " + bbox.getMinimum());
System.out.println("maximum : " + bbox.getMaximum());
System.out.println("center  : " + bbox.getCenter());
System.out.println("size    : " + bbox.getSize());
{{< /highlight >}}

对 `Node` 调用 `getBoundingBox` 会包含节点自身的变换评估,因此缩放或平移节点会相应移动其包围盒——对场景根节点调用则得到整个场景的范围:

{{< highlight "java" >}}
BoundingBox sceneBox = scene.getRootNode().getBoundingBox();
System.out.println("scene center: " + sceneBox.getCenter() + ", scene size: " + sceneBox.getSize());
{{< /highlight >}}

`BoundingBox` 结构体还暴露 `scale`(所包含点的绝对最大坐标值)和 `extent` 标志,后者报告包围盒是空(无几何体)还是无限。
