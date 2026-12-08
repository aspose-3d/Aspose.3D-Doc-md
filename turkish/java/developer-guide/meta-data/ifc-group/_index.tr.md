---
title: "IFC Grup Desteği"
type: docs
linkTitle: "IFC Grup Desteği"
description: "Bu dokümantasyon sayfası, Aspose.3D for Java kullanarak bir IFC dosyasından semantik hiyerarşinin nasıl okunacağını gösterir."
weight: 14
url: /tr/java/ifc-group/
---

# IFC Grup Desteği

## Genel Bakış

IFC Grupları, geliştiricilerin IFC dosyalarında tanımlanan semantik gruplarla çalışmasını sağlayan bir Aspose.3D özelliğidir. Geleneksel geometrik hiyerarşinin aksine, IFC Grupları yapı elemanlarını anlamlı bir gruplama ile temsil etmenin bir yolunu sunarak daha zengin veri çıkarma ve işlemeye imkân tanır.

## IFC Grubu nedir?

IFC (Industry Foundation Classes) formatında gruplar, ilgili varlıkları (ör. duvarlar, kapılar) ortak bir tanımlayıcı altında toplayan semantik tabanlı bir hiyerarşi oluşturmak için kullanılır. Aspose.3D bu grupları `Group` sınıfı aracılığıyla sunar; grubun adına, semantik bilgilerine ve alt düğümlerine erişim sağlar.

## Neden IFC Grupları kullanılır?

IFC Grupları kullanımı, aksi halde tamamen geometrik olan sahne grafiğine semantik bağlam ekler; yapı elemanlarını gerçek dünya anlamlarına göre sorgulamayı, filtrelemeyi ve işlemeyi kolaylaştırır. Belirli yapı bileşenlerini çıkarma, materyal geçersiz kılmaları uygulama veya detaylı raporlar oluşturma gibi görevleri basitleştirir.

## Grup bilgisine erişim

IFC dosyası yüklendikten sonra gruplar sahnenin `Library`'sinde saklanır — üzerinde gezinin ve her grubun adını, alt gruplarını ve ilişkili düğümlerini inceleyin:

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

## Örnek Kod

Aşağıdaki uçtan uca örnek bir IFC dosyası yükler ve semantik hiyerarşiyi yazdırır — önce üst düzey gruplar, sonra bunların iç içe alt grupları. Özyinelemeli yazıcı metodu sizin sınıfınızın bir metodudur:

{{< highlight "java" >}}
Scene scene = Scene.fromFile("IFC4_sample_project_rvt_2022.ifc");

for (A3DObject obj : scene.getLibrary()) {
    if (obj instanceof Group && ((Group) obj).getParent() == null) {
        printGroup((Group) obj, "");
    }
}
{{< /highlight >}}

yanında tanımlı özyinelemeli yazıcı metoduyla birlikte:

{{< highlight "java" >}}
void printGroup(Group group, String indent) {
    System.out.println(indent + group.getName() + " (nodes: " + group.getNodes().size() + ")");
    for (Group child : group.getGroups()) {
        printGroup(child, indent + "  ");
    }
}
{{< /highlight >}}

Revit'ten dışa aktarılan bir örnek proje için bu, modelin grup yapısını yazdırır, örneğin:

```
Model Group:Array Group 2:800393 (nodes: 0)
  Model Group:Array Group 1:800382 (nodes: 1)
  Model Group:Array Group 1:800384 (nodes: 1)
Model Group:Array Group 3:988384 (nodes: 1)
...
```

{{% alert color="primary" %}}

IFC dosyalarını yüklemek geçerli bir lisans gerektirir — deneme kısıtlaması altında yükleyici `TrialException` fırlatır.

{{% /alert %}}
