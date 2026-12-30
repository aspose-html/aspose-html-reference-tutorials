---
category: general
date: 2026-12-30
description: Aspose.HTML ile HTML kaynak işleme yapılandırmayı öğrenin. İç içe kaynak
  derinliğini sınırlayın ve HtmlSaveOptions kullanarak belgeleri verimli bir şekilde
  kaydedin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- configure HTML resource handling
- resource handling options
- HtmlSaveOptions
- nested resource depth
- HTMLDocument save
language: tr
lastmod: 2026-12-30
og_description: Aspose.HTML'de HTML kaynak işleme yapılandırarak iç içe kaynak derinliğini
  sınırlayın. HTML'yi verimli bir şekilde kaydetmek için bu kapsamlı rehberi izleyin.
og_image_alt: Code view illustrating how to configure HTML resource handling with
  Aspose.HTML
og_title: HTML kaynak yönetimini yapılandırma – Aspose.HTML için adım adım rehber
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn to configure HTML resource handling with Aspose.HTML. Limit nested
    resource depth and save documents efficiently using HtmlSaveOptions.
  headline: How to configure HTML resource handling in Aspose.HTML
  type: TechArticle
- description: Learn to configure HTML resource handling with Aspose.HTML. Limit nested
    resource depth and save documents efficiently using HtmlSaveOptions.
  name: How to configure HTML resource handling in Aspose.HTML
  steps:
  - name: Sets a depth limit of five levels for resource handling.
    text: Sets a depth limit of five levels for resource handling.
  - name: Embeds all allowed resources directly into the output HTML.
    text: Embeds all allowed resources directly into the output HTML.
  - name: Loads `big.html` from the specified directory.
    text: Loads `big.html` from the specified directory.
  - name: Saves the processed file as `out.html`, respecting the depth limit.
    text: Saves the processed file as `out.html`, respecting the depth limit.
  type: HowTo
tags:
- Aspose.HTML
- HTML processing
- .NET
title: Aspose.HTML'de HTML kaynak işleme nasıl yapılandırılır
url: /tr/python/general/how-to-configure-html-resource-handling-in-aspose-html/
---

# Aspose.HTML'de HTML kaynak işleme yapılandırması nasıl yapılır

Büyük web sayfaları için **HTML kaynak işleme** yapılandırmanız gerekiyorsa, bu kılavuz size tam adımları gösterir. İç içe kaynak derinliğini sınırlayarak kontrol dışı indirmeleri önler ve çıktı dosyalarınızın öngörülebilir olmasını sağlarsınız.

Bu öğreticide **ResourceHandlingOptions** nasıl kullanılacağını, **HtmlSaveOptions**'a nasıl ekleyeceğinizi ve sonunda yapılandırılmış sınırlamalarla bir `HTMLDocument`'i nasıl kaydedeceğinizi göreceksiniz. Harici bir araç gerekmez—yalnızca Aspose.HTML for .NET kütüphanesi yeterlidir.

## Önkoşullar

* .NET 6.0 veya daha yeni bir sürüm yüklü  
* Bir lisans veya ücretsiz deneme kopyası **Aspose.HTML for .NET**  
* Visual Studio 2022 gibi bir IDE (C# destekleyen herhangi bir editör çalışır)  

Kod parçacıkları, projenize `Aspose.Html` NuGet paketini eklediğinizi varsayar:

```bash
dotnet add package Aspose.Html
```

## Adım 1: **resource handling options** oluşturun ve yapılandırın

İlk yapmanız gereken, bir `ResourceHandlingOptions` nesnesi oluşturmak ve `MaxHandlingDepth` özelliğini ayarlamaktır. Bu özellik, kaydedicinin durmadan önce kaç seviyedeki bağlı kaynağı (görseller, CSS, betikler vb.) izleyeceğini belirtir.

```csharp
using Aspose.Html;
using Aspose.Html.Saving;

// Step 1 – configure resource handling
var handlingOptions = new ResourceHandlingOptions
{
    // Stop after 5 levels of nested resources.
    MaxHandlingDepth = 5
};
```

*Why this matters:* *Neden önemli:* Büyük HTML sayfaları genellikle başka sayfalara referans verir ve bu sayfalar da daha fazla kaynağa referans verir. Derinlik sınırı olmadan kaydedici tüm web'i tarayabilir, bu da bellek yetersizliği hatalarına veya aşırı büyük çıktı dosyalarına yol açar. `MaxHandlingDepth`'i **5** gibi mantıklı bir sayıya ayarlamak, bütünlük ile performans arasında denge sağlar.

## Adım 2: **HtmlSaveOptions**'a seçenekleri ekleyin

Sonra bir `HtmlSaveOptions` örneği oluşturun ve az önce yapılandırdığınız `ResourceHandlingOptions`'ı atayın. `HtmlSaveOptions`, belgenin diske nasıl yazılacağını kontrol eder; kaynakların gömülü, harici olarak kaydedilmiş veya yok sayılmış olup olmadığını belirler.

```csharp
// Step 2 – attach the handling options to save options
var saveOptions = new HtmlSaveOptions
{
    ResourceHandlingOptions = handlingOptions,
    // Optional: embed all resources into the HTML file.
    EmbedResources = true
};
```

*Why this matters:* *Neden önemli:* `ResourceHandlingOptions`'ı `HtmlSaveOptions`'a bağlayarak, kaydetme işlemi sırasında derinlik sınırının uygulanmasını sağlarsınız. `EmbedResources` bayrağı isteğe bağlıdır ancak tek bir bağımsız HTML dosyasına ihtiyaç duyduğunuzda genellikle faydalıdır.

## Adım 3: Kaynak HTML belgesini yükleyin ve yapılandırılmış seçeneklerle kaydedin

Şimdi `HTMLDocument` ile orijinal HTML dosyasını yükleyin ve `HtmlSaveOptions`'ı geçirerek `Save` metodunu çağırın. Kaydedici, daha önce tanımladığınız maksimum işleme derinliğine uyacaktır.

```csharp
// Step 3 – load and save the document using the configured options
var sourcePath = @"YOUR_DIRECTORY\big.html";
var outputPath = @"YOUR_DIRECTORY\out.html";

var document = new HTMLDocument(sourcePath);
document.Save(outputPath, saveOptions);
```

*Why this matters:* *Neden önemli:* Bu tek çağrı ağır işi yapar—kaynağı ayrıştırır, tanımlı derinliğe kadar bağlı kaynakları indirir ve son HTML'i yazar. **HTML kaynak işleme yapılandırdığınız** için işlem hızlı tamamlanır ve çıktı boyutu kontrol altında kalır.

### Beklenen çıktı

Programı çalıştırdıktan sonra `out.html` şunları içerecek:

* `big.html`'den orijinal işaretleme  
* `EmbedResources` `true` ise, beş seviyeye kadar (görseller, CSS, fontlar vb.) tüm kaynaklar doğrudan gömülür  
* Beşinci seviyenin ötesindeki kaynaklara referanslar yoktur; bu, kırık veya sonsuz indirmeleri önler  

`out.html` dosyasını bir tarayıcıda açarak sayfanın doğru render edildiğini ve daha derin kaynaklar için dış ağ çağrılarının yapılmadığını doğrulayın.

## Yaygın varyasyonlar ve uç durumlar

| Situation | How to adapt the code |
|-----------|-----------------------|
| **Tüm dış kaynakları yok saymak istiyorsunuz** | `saveOptions.EmbedResources = false` olarak ayarlayın ve isteğe bağlı olarak `saveOptions.ResourceSavingMode = ResourceSavingMode.NoResources` kullanın. |
| **Belirli bir proje için farklı derinlik gerekliyse** | `handlingOptions.MaxHandlingDepth` değerini gereken sayıya değiştirin (örneğin, sığ kaydetmeler için `2`). |
| **Dosya yerine bir bellek akışına kaydetmek** | `document.Save(outputPath, saveOptions);` ifadesini `using var stream = new MemoryStream(); document.Save(stream, saveOptions);` ile değiştirin. |
| **Lisans olmadan .NET Core üzerinde çalıştırmak** | Ücretsiz deneme modunu kullanın; API kullanımı aynı kalır. |
| **Bir toplu işlemde birçok HTML dosyasını işlemek** | Üç adımlı mantığı bir `foreach` döngüsü içinde sarın ve aynı `saveOptions` nesnesini yeniden kullanarak gereksiz tahsislerden kaçının. |

**Pro tip:** Kaydetme sonrası eksik görseller fark ederseniz, `MaxHandlingDepth` değerini artırın veya kaynak HTML'yi derin iç içe `<iframe>` veya CSS `@import` ifadeleri için inceleyin; bunlar sınırı aşabilir.

## Tam, çalıştırılabilir örnek

Aşağıda tüm iş akışını gösteren tam bir konsol uygulaması bulunmaktadır. Kodu yeni bir `.csproj` dosyasına kopyalayıp çalıştırın.

```csharp
using System;
using Aspose.Html;
using Aspose.Html.Saving;

namespace HtmlResourceHandlingDemo
{
    class Program
    {
        static void Main()
        {
            // Configure resource handling – stop after 5 levels.
            var handlingOptions = new ResourceHandlingOptions
            {
                MaxHandlingDepth = 5
            };

            // Prepare save options and attach the handling configuration.
            var saveOptions = new HtmlSaveOptions
            {
                ResourceHandlingOptions = handlingOptions,
                EmbedResources = true   // Produce a single self‑contained HTML file.
            };

            // Paths – modify to point to your actual files.
            string sourcePath = @"YOUR_DIRECTORY\big.html";
            string outputPath = @"YOUR_DIRECTORY\out.html";

            // Load the source document.
            var document = new HTMLDocument(sourcePath);

            // Save using the configured options.
            document.Save(outputPath, saveOptions);

            Console.WriteLine($"Document saved to {outputPath} with max handling depth {handlingOptions.MaxHandlingDepth}.");
        }
    }
}
```

**Bu programın yaptığı:**

1. Kaynak işleme için beş seviyelik bir derinlik sınırı ayarlar.  
2. İzin verilen tüm kaynakları doğrudan çıktı HTML'ine gömer.  
3. Belirtilen dizinden `big.html` dosyasını yükler.  
4. İşlenmiş dosyayı `out.html` olarak kaydeder, derinlik sınırına uyar.  

Programı çalıştırın, ardından `out.html` dosyasını herhangi bir tarayıcıda açın. Sayfanın orijinali gibi tam olarak render edildiğini, ancak beş seviyenin ötesindeki kaynaklar için ağ isteği yapılmadığını görmelisiniz.

## Sonuç

Artık Aspose.HTML'de **HTML kaynak işleme** nasıl **yapılandırılır**, iç içe kaynak derinliği nasıl sınırlandırılır ve belgeler nasıl verimli bir şekilde kaydedilir biliyorsunuz. Bir `ResourceHandlingOptions` nesnesi oluşturarak, bunu `HtmlSaveOptions`'a ekleyerek ve `HTMLDocument.Save` çağrısında bu seçenekleri kullanarak dış varlıkların nasıl işlendiği üzerinde tam kontrol elde edersiniz.

Sonra şu konuları keşfedebilirsiniz:

* **Kaynak kaydetme modlarını ince ayarlama** (ör. `ResourceSavingMode.External`)  
* **Gömülü kaynakları sıkıştırma** dosya boyutunu azaltmak için  
* **Birden fazla HTML dosyasını toplu işleme** büyük ölçekli geçişler için paralel çalıştırma  

Farklı `MaxHandlingDepth` değerleri ve gömme stratejileriyle deneyler yaparak projenizin performans ve boyut gereksinimleri için en uygun dengeyi bulun. Kodlamanın tadını çıkarın!

## Sonraki Öğrenmeniz Gerekenler

Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanarak yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olacak adım adım açıklamalı tam çalışan kod örnekleri içerir.

- [Aspose HTML'de Özel Kaynak İşleyici – Akışa Kaydetme Kılavuzu](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Aspose.HTML ile Python'da iç içe kaynak derinliğini sınırlama](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)
- [Python'da kaynak işleme seçenekleri oluşturma ve bir HTML belgesi yükleme](/html/english/python/general/create-resource-handling-options-and-load-an-html-document-i/)