---
title: "العمل مع TriMesh"
type: docs
weight: 60
url: /ar/python-net/working-with-trimesh/
description: "TriMesh هو شبكة مثلثات فعالة من حيث الذاكرة بتخطيط رؤوس ثابت — حوّل Mesh إلى TriMesh، واقرأ الرؤوس مرة أخرى أو أفرغها في تدفق."
---

# **العمل مع TriMesh**

يخزّن `Mesh` نقاط التحكم وقوائم المضلعات — مرن، لكن مع كتبَة محاسبية مكلفة في التخصيص. `TriMesh` هو البديل للهندسة المثلثية فقط: الرؤوس تسكن في **مخزن بايتات بتخطيط ثابت** موصوف بواسطة `VertexDeclaration`، دون كائنات لكل رأس ودون إعادة تخصيص عند النمو. إنه الهيكل المناسب للشبكات الثابتة الكبيرة وللبث الهندسة إلى كود الرسم أو الشبكات.

## **تحويل Mesh إلى TriMesh**

يقوم `TriMesh.from_mesh` بتثليث الشبكة المصدر في مخزن رؤوس مسطّح. مع `use_float` تُخزَّن المواقع كأعداد عائمة 32 بت:

{{< highlight "python" >}}
from aspose.threed.entities import Box, TriMesh

src_mesh = Box().to_mesh()
tri = TriMesh.from_mesh(src_mesh, True)
print(tri.vertices_count, "vertices,", tri.indices_count, "indices,", tri.vertices_size_in_bytes, "bytes per vertex")
{{< /highlight >}}

## **قراءة الرؤوس مرة أخرى**

تُقرأ الرؤوس حقلاً بحقل. يُبحث عن الحقل في `vertex_declaration` حسب دلالته:

{{< highlight "python" >}}
from aspose.threed.utilities import VertexFieldSemantic

position_field = None
for field in tri.vertex_declaration:
    if field.semantic == VertexFieldSemantic.POSITION:
        position_field = field
        break

for vtx in tri:
    position = vtx.read_vector4(position_field)
    print("vertex at", position)
    break  # read the first vertex only in this example

# or dump the raw vertex buffer into any stream
import io

buf = io.BytesIO()
tri.write_vertices_to(buf)
print(len(buf.getvalue()), "raw bytes")
{{< /highlight >}}

{{% alert color="primary" %}}

`TriMesh` غير قابل للتغيير بمجرد بنائه — لا يمكنه النمو مثل `Mesh`. استخدمه بعد اكتمال الهندسة (عادةً قبل التصدير أو الرسم مباشرة)، وأبقِ `Mesh` أثناء تعديل الطوبولوجيا.

{{% /alert %}}

## **إعادة البناء من المخازن الخام**

`write_vertices_to` و`indices_to_array` يصدّران المخازن الخام لـ TriMesh؛ و`TriMesh.from_raw_data` يعيد بناءه من تلك المخازن مع إعلان رؤوس — المسار السريع لبث الهندسة أو تخزينها مؤقتًا دون لمس الفئة `Mesh`:

{{< highlight "python" >}}
import io
from aspose.threed import Scene

# Tessellate a box into a TriMesh
tri = TriMesh.from_mesh(Box().to_mesh(), True)

# Export the raw vertex and index buffers
buf = io.BytesIO()
tri.write_vertices_to(buf)
vertices = buf.getvalue()
holder = []
tri.indices_to_array(holder)
indices = list(holder[0])
print(len(vertices), "vertex bytes,", len(indices), "indices")

# Rebuild the TriMesh from the raw buffers, using the same vertex declaration
rebuilt = TriMesh.from_raw_data(tri.vertex_declaration, vertices, indices, False)
print("rebuilt:", rebuilt.vertices_count, "vertices,", rebuilt.indices_count, "indices")
# rebuilt: 24 vertices, 36 indices

# The rebuilt mesh is a full entity - it saves like any other
Scene(rebuilt).save("rebuilt.obj")
{{< /highlight >}}
