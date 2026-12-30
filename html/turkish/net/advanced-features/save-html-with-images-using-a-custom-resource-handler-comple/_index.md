---
category: document-processing
date: 2026-12-30
description: Aspose.HTML'de özel bir kaynak işleyicisi kullanarak HTML'yi resimlerle
  kaydedin ve tüm dosyaları bir ZIP arşivine paketleyin. Bu adım adım C# öğreticisini
  izleyin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save HTML with images using a custom resource handler
- Aspose.HTML resource handler
- bundle HTML assets
- create ZIP from HTML
- C# HTML processing
language: tr
lastmod: 2026-12-30
og_description: Aspose.HTML'de özel bir kaynak işleyicisi kullanarak HTML'yi resimlerle
  kaydedin ve işaretlemeyi ve varlıkları bir ZIP dosyasına paketleyin. Tam C# uygulamasını
  öğrenin.
og_image_alt: Code snippet that shows a custom ResourceHandler and saving HTML with
  images to a ZIP archive
og_title: Özel bir kaynak işleyicisi kullanarak HTML'yi resimlerle kaydet – C# öğreticisi
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Save HTML with images using a custom resource handler in Aspose.HTML
    and bundle everything into a ZIP archive. Follow this step‑by‑step C# tutorial.
  headline: Save HTML with images using a custom resource handler – complete C# guide
  type: TechArticle
- description: Save HTML with images using a custom resource handler in Aspose.HTML
    and bundle everything into a ZIP archive. Follow this step‑by‑step C# tutorial.
  name: Save HTML with images using a custom resource handler – complete C# guide
  steps:
  - name: Use a file‑based stream instead of `MemoryStream`
    text: '`MemoryStream` works for small images, but it can exhaust memory with large
      assets. Replace it with a `FileStream` that writes directly to the temporary
      folder:'
  - name: Preserve folder hierarchy
    text: 'If you need resources to appear in subfolders (e.g., `images/logo.png`),
      set the `RelativePath` property on the `Resource` object before returning the
      stream:'
  - name: Handling CSS and fonts
    text: The same handler captures CSS files and font files referenced by the HTML.
      No extra code is required; just ensure the markup points to those resources
      correctly.
  type: HowTo
tags:
- Aspose.HTML
- C#
- ZIP
title: Özel bir kaynak işleyicisi kullanarak HTML'yi resimlerle kaydet – tam C# rehberi
url: /tr/net/advanced-features/save-html-with-images-using-a-custom-resource-handler-comple/
---

# Görselleri İçeren HTML'yi Özel Bir Kaynak İşleyici ile Kaydet – Tam C# Kılavuzu

Eğer **görselleri içeren HTML'yi özel bir kaynak işleyici kullanarak kaydetmeniz** gerekiyorsa, bu öğretici Aspose.HTML for .NET ile bunu nasıl yapacağınızı adım adım gösterir. Her dış varlığı yakalayan bir işleyici ekleyerek, işaretlemenin ve görsellerinin tek bir ZIP dosyasında çevrim dışı çalışacak şekilde paketlenmesini sağlayabilirsiniz.

Şunları öğreneceksiniz:

* Her görüntü isteğini alan özel bir `ResourceHandler` uygulamayı.  
* Dış dosyalara referans veren bir HTML dizesi yüklemeyi.  
* `SaveOptions`ı işleyiciyi kullanacak şekilde yapılandırmayı.  
* **HTML'den ZIP oluşturmayı** böylece çıktının hem işaretlemesi hem de varlıkları içermesini.

Üçüncü‑taraf araçlara gerek yok—sadece Aspose.HTML ve birkaç C# satırı.

## Önkoşullar

* .NET 6.0 veya daha yenisi (kod .NET Framework 4.7+ üzerinde de çalışır).  
* Aspose.HTML for .NET NuGet paketi (`Aspose.Html`).  
* C# ve akışlar (streams) hakkında temel bilgi.

## Adım 1: Özel kaynak işleyiciyi uygulayın

`ResourceHandler` sınıfından türeyen ve `HandleResource` metodunu geçersiz kılan bir sınıf oluşturun. Metod, istenen varlığı (örneğin bir görüntü dosyasını) tanımlayan bir `Resource` nesnesi alır. Aspose.HTML içeriği yazacağı yazılabilir bir `Stream` döndürün.

```csharp
using System.IO;
using Aspose.Html;
using Aspose.Html.Saving;

/// <summary>
/// Captures external resources (images, CSS, fonts) during the save process.
/// </summary>
class MyResourceHandler : ResourceHandler
{
    public override Stream HandleResource(Resource resource)
    {
        // For small assets a MemoryStream is sufficient.
        // For large files you could return a FileStream instead.
        return new MemoryStream();
    }
}
```

**Neden önemli:** Bir işleyici olmadan Aspose.HTML, ZIP'e kaydederken dış referansları görmezden gelir ve görüntüler bozulur. İşleyici, her bağlanan dosyanın HTML ile birlikte saklanmasını garanti eder.

## Adım 2: HTML içeriğini yükleyin

HTML'i bir dizeden, dosyadan veya URL'den yükleyebilirsiniz. Bu örnekte işaretleme, `logo.png` dosyasına işaret eden bir `<img>` etiketi içerir. Belge kaydedildiğinde Aspose.HTML, `logo.png` için işleyiciyi çağırır.

```csharp
// The HTML includes an image reference that the handler will capture.
string html = "<html><body><h1>Welcome</h1><img src='logo.png' alt='Company logo'></body></html>";

// Create the HTMLDocument instance.
HTMLDocument htmlDoc = new HTMLDocument(html);
```

> **İpucu:** Görüntü diskte bulunuyorsa, onu çıktı ZIP'iyle aynı klasöre koyun veya işleyicinin çözümleyebileceği bir göreli yol olacak şekilde `src` özniteliğini ayarlayın.

## Adım 3: İşleyiciyi `SaveOptions`a ekleyin

`SaveOptions`, `ResourceHandler`ı belirtmenizi sağlar. Daha sonra `Save` çağrısı yaptığınızda Aspose.HTML, her dış varlık için işleyiciyi çalıştırır.

```csharp
// Configure save options and bind our custom handler.
SaveOptions saveOpts = new SaveOptions();
saveOpts.ResourceHandler = new MyResourceHandler();
```

## Adım 4: Belgeyi ZIP arşivi olarak kaydedin

`Save` metodunu `SaveFormat.ZIP` ile çağırmak, HTML dosyasını ve yakalanan tüm kaynakları içeren tek bir arşiv oluşturur. Ortaya çıkan dosya, eksik görüntü olmadan herhangi bir tarayıcıda açılabilir.

```csharp
// Define the output path (ensure the directory exists).
string outputPath = Path.Combine("C:\\Temp\\AsposeDemo", "output.zip");

// Save the HTML + resources as a ZIP file.
htmlDoc.Save(outputPath, SaveFormat.ZIP, saveOpts);
```

**Beklenen çıktı:**  

`output.zip` şunları içerir:

```
/output.html   <-- the original markup (with unchanged <img src>)
/logo.png      <-- the image captured by MyResourceHandler
```

ZIP içindeki `output.html` dosyasını bir tarayıcıda açın; görüntünün doğru şekilde gösterildiğini göreceksiniz.

## Büyük kaynaklar için ek düşünceler

### `MemoryStream` yerine dosya‑tabanlı akış kullanın

`MemoryStream` küçük görüntüler için uygundur, ancak büyük varlıklarla bellek tükenebilir. Bunun yerine geçici klasöre doğrudan yazan bir `FileStream` kullanın:

```csharp
public override Stream HandleResource(Resource resource)
{
    // Build a unique temporary file name that preserves the original extension.
    string tempFile = Path.Combine(
        Path.GetTempPath(),
        Guid.NewGuid().ToString() + Path.GetExtension(resource.Uri));

    return new FileStream(tempFile, FileMode.Create, FileAccess.Write);
}
```

Aspose.HTML, geçici dosyaları otomatik olarak ZIP'e ekler ve kaydetme işleminden sonra siler.

### Klasör hiyerarşisini koruyun

Kaynakların alt klasörlerde (`images/logo.png` gibi) görünmesini istiyorsanız, `Resource` nesnesinin `RelativePath` özelliğini akışı döndürmeden önce ayarlayın:

```csharp
public override Stream HandleResource(Resource resource)
{
    // Keep the original folder hierarchy.
    resource.RelativePath = resource.Uri; // e.g., "images/logo.png"
    return new MemoryStream();
}
```

### CSS ve fontları işleme

Aynı işleyici, HTML tarafından referans verilen CSS dosyalarını ve font dosyalarını da yakalar. Ek bir kod gerekmez; sadece işaretlemenin bu varlıklara doğru şekilde işaret ettiğinden emin olun.

## Tam çalışan örnek

Aşağıda eksiksiz, çalıştırmaya hazır program yer alıyor. `outputDir` değerini makinenizde mevcut bir klasörle değiştirin.

```csharp
using System;
using System.IO;
using Aspose.Html;
using Aspose.Html.Saving;

class MyResourceHandler : ResourceHandler
{
    public override Stream HandleResource(Resource resource)
    {
        // Use a memory stream for demonstration purposes.
        return new MemoryStream();
    }
}

class Program
{
    static void Main()
    {
        // 1️⃣ Load HTML that references an external image.
        string html = @"<html>
<head><title>Demo</title></head>
<body>
    <h2>Hello, Aspose.HTML!</h2>
    <img src='logo.png' alt='Logo'>
</body>
</html>";

        HTMLDocument doc = new HTMLDocument(html);

        // 2️⃣ Configure save options with the custom handler.
        SaveOptions opts = new SaveOptions();
        opts.ResourceHandler = new MyResourceHandler();

        // 3️⃣ Define the output ZIP path.
        string outputDir = @"C:\Temp\AsposeDemo";
        Directory.CreateDirectory(outputDir);
        string zipPath = Path.Combine(outputDir, "output.zip");

        // 4️⃣ Save as ZIP – this bundles the HTML and the captured image.
        doc.Save(zipPath, SaveFormat.ZIP, opts);

        Console.WriteLine($"ZIP archive created at: {zipPath}");
    }
}
```

Programı çalıştırdığınızda `C:\Temp\AsposeDemo` içinde `output.zip` oluşur. Arşivi çıkarın ve `output.html` dosyasını açın; görüntü orijinal işaretlemede olduğu gibi görünür.

## Yaygın sorular ve kenar durumları

| Soru | Cevap |
|----------|--------|
| **Görsel dosya diskte eksikse ne olur?** | İşleyici `logo.png` için bir istek alır. Dosya açılamazsa Aspose.HTML boş bir akış yazar ve görüntü kırık olur. `HandleResource` içinde eksik dosyaları kaydetmek veya bir yer tutucu görüntü sağlamak için hata işleme ekleyin. |
| **ZIP'in sıkıştırma seviyesini kontrol edebilir miyim?** | `SaveFormat.ZIP` zaten standart ZIP sıkıştırması uygular. Aspose.HTML sıkıştırma‑seviyesi ayarı sunmaz; özel gereksinimleriniz varsa arşivi bir ZIP kütüphanesiyle sonradan işleyebilirsiniz. |
| **Dosya yerine doğrudan bir akışa kaydedebilir miyim?** | Evet. `MemoryStream zipStream = new MemoryStream();` oluşturup `doc.Save(zipStream, SaveFormat.ZIP, opts);` çağırın. Ardından `zipStream`i bir veritabanına, HTTP yanıtına veya bulut depolamaya yazabilirsiniz. |
| **Bu .NET Core / .NET 5+ üzerinde çalışır mı?** | Kesinlikle. Aspose.HTML .NET Standard 2.0 hedeflediği için aynı kod .NET Core, .NET 5, .NET 6 ve sonraki sürümlerde çalışır. |

## Sonuç

Artık **görselleri içeren HTML'yi özel bir kaynak işleyici kullanarak kaydetmeyi** ve Aspose.HTML'in **HTML'den ZIP oluşturma** özelliğini nasıl kullanacağınızı biliyorsunuz. Çözüm, her dış varlığı yakalar, klasör yapısını korur ve tüm desteklenen .NET çalışma zamanlarında çalışır.

Bundan sonra şunları yapabilirsiniz:

* **HTML varlıklarını paketleyin** e‑posta şablonları, çevrim dışı belgeler veya statik site üreticileri için.  
* İşleyiciyi bulut depolamaya (Azure Blob, AWS S …) kaynakları yazacak şekilde genişletin.  

## Sonra Ne Öğrenmelisiniz?


Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanarak yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini ustalaşmanız ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmeniz için adım adım açıklamalar ve tam çalışan kod örnekleri içerir.

- [save html as zip with a custom resource handler – step‑by‑step guide](/html/english/net/html-extensions-and-conversions/save-html-as-zip-with-a-custom-resource-handler-step-by-step/)
- [Custom Resource Handler in Aspose HTML – Save to Stream Guide](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Create HTML Document C# – Complete Guide with Custom Resource Handler](/html/english/net/working-with-html-documents/create-html-document-c-complete-guide-with-custom-resource-h/)