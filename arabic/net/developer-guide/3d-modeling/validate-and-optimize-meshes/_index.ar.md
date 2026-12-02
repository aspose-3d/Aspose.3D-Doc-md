---
title: التحقق من الشبكات وتحسينها
type: docs
weight: 30
url: /ar/net/validate-and-optimize-meshes/
description: "يمكن لـ Aspose.3D for .NET فحص ما إذا كانت الشبكة manifold وتحسين استخدام ذاكرة الشبكة عن طريق إزالة نقاط التحكم المكررة."
---

# **فحص ما إذا كانت الشبكة manifold**
تكون الشبكة manifold عندما يشاركها كل حرف (Edge) بواسطة مضلعين بالضبط — فتشكل الشبكة سطحًا مغلقًا محكمًا. عدة عمليات مثل العمليات المنطقية تتطلب شبكات manifold كمعاملات. يفحص الأسلوب `Mesh.IsManifold()` ذلك، والنتيجة لا تُخزَّن مؤقتًا بل يُعاد حسابها في كل استدعاء:

{{< highlight "csharp" >}}
// Check if a mesh is manifold
var box = new Box(1, 1, 1).ToMesh();
Console.WriteLine("The box mesh is manifold: {0}", box.IsManifold());
{{< /highlight >}}

# **تحسين استخدام ذاكرة الشبكة**
النماذج الحقيقية المصدَّرة من أدوات CAD أو DCC تحتوي غالبًا على نقاط تحكم مكررة — مواضع رؤوس متطابقة مخزنة عدة مرات. يزيل الأسلوب `Mesh.Optimize()` نقاط التحكم المكررة لتقليل استخدام ذاكرة الشبكة:

{{< highlight "csharp" >}}
var box = new Box(1, 1, 1).ToMesh();
// Eliminate duplicated control points to reduce memory usage
var optimized = box.Optimize(true);
Console.WriteLine("The optimized mesh is manifold: {0}", optimized.IsManifold());

// Fine-tune the tolerances used when comparing control points
var fineTuned = box.Optimize(true, 1e-8f, 1e-9f, 1e-8f);
Console.WriteLine("Control points: {0}", fineTuned.ControlPoints.Count);
{{< /highlight >}}

النسخة ذات أربعة معاملات تتيح تحديد التفاوتات المستخدمة عند مقارنة نقاط التحكم والنقاط العمودية وإحداثيات UV — الرؤوس الأقرب من التفاوت تعتبر متطابقة وتُدمج.
