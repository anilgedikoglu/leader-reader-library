# Leader Reader Ücretsiz Kitap Kataloğu

Leader Reader uygulamasının "Ücretsiz Kitaplar" ekranında listelenecek EPUB ve PDF dosyaları bu depoda durur.

- [Katalog (JSON)](https://raw.githubusercontent.com/anilgedikoglu/leader-reader-library/main/catalog.json)

## Seçki

Katalogda kapaklı, Türkçe 50 eser bulunur. Türkçe/İngilizce demo kayıtları ücretsiz listeden çıkarılmıştır; önceden indirilmiş kullanıcı kopyaları silinmez.

24 Aralık 2026 seçkisi: mevcut üç roman korunarak 47 eser eklendi. Toplamda 38 roman, dört öykü, üç tiyatro eseri, üç deneme/anı ve iki şiir kitabı vardır. Öyküler roman olarak etiketlenmez.

Yeni 47 EPUB'ın metin kaynağı [Müteferrika](https://muteferrika.pub/) yayıncısıdır. Kullanıcının isteğiyle yayıncının aynı tasarım ailesindeki kapakları yerine, her eserin gerçek bir yayımlanmış baskısının kapağı kullanılmıştır; kapaklar hem katalogda hem EPUB içinde aynıdır. Kapak sayfasının görsel oranı ve ilgili OPF metaverisi güncellenmiştir. Diğer dosya girdileri, eser metinleri, başlık, yazar ve kaynak künye sayfaları bayt bazında korunmuştur. Bu kapak seçimi, EPUB metninin görseli alınan basılı baskıyla aynı edisyon olduğunu göstermez. İki eserde kullanılan kapak, ilgili eseri de içeren birleşik baskıya aittir; ayrıntılar kaynak kaydındadır.

Kaynak yayıncı, kendi dizgi, düzeltme ve künye katkılarından [CC0 ile feragat ettiğini](https://muteferrika.pub/telif/) açıklar. Sonradan eklenen basılı baskı kapakları bu CC0 bildirimi kapsamında değildir; ilgili hak sahiplerinin hakları saklıdır. Katalog sahibi bu kapakların kullanılmasını açıkça istemiş ve kapak izinlerini halledeceğini belirtmiştir. Bu beyan bağımsız bir hak sahipliği doğrulaması değildir. Kitap bazında metin kaynağı, yeni kapağın kaynak sayfası, kaynak/çıktı SHA-256 özetleri ve değişiklik kapsamı [sources.json](sources.json) dosyasındadır.

## Telif ve Kullanım Koşulları

Bu katalogdaki e-kitaplardan ücretsiz yararlanabilir, dosyaları kişisel okuma amacıyla indirebilirsiniz. Ücretsiz erişim, telif hakkının devredildiği veya dosyaların serbestçe yeniden dağıtılabileceği anlamına gelmez. Her eserin varsa kendi lisansı ve telif bildirimi geçerlidir. Yeniden yükleme, yayımlama, dağıtma, değiştirme veya ticari kullanım için eserin lisansına, hak sahibinin iznine ve ilgili mevzuata uyulmalıdır. Kullanıcı, indirdiği dosyaları nasıl kullandığından ve yeniden paylaştığından sorumludur. Bir dosyayı indirip kullanarak bu koşullara uymayı kabul edersiniz. Bu koşullar, kanundan doğan hakları, istisnaları veya tarafların yasal sorumluluklarını ortadan kaldırmaz. Kataloğa yalnızca yayımlama hakkımız olan veya lisansı dağıtıma izin veren içerikler eklenir.

Yeni kapak adresleri ve EPUB sürüm parametreleri önbellekteki eski kapakların yeni indirmelere taşınmasını önler. Önceden telefona indirilmiş kitaplar ve okuma ilerlemeleri değiştirilmez. Bu katalog güncellemesi için yeni uygulama sürümü gerekmez.

## Kitap tanıtımları

50 kitabın konu ve kısa tanıtım verileri `metadata/<id>.json` dosyalarındadır; katalogdaki `metadata` alanı bu dosyaya bağlanır. Metinler kısa editoryal özetlerdir; birebir yayınevi arka kapakları veya okur alıntıları değildir. 43 eserde doğrulanmış okur değerlendirmelerinin özeti bulunur. Diğerlerinde yeterli bağımsız yorum bulunamadığı açıkça belirtilir.

1000Kitap ve Goodreads için toplam 88 puan doğrulandı; 12 kaynak/eser eşleşmesinde bağımsız puan doğrulanamadı. Eksik puanlar sayısal sıfırla doldurulmaz. Her puanın kaynak adresi ve kontrol tarihi; varsa değerlendirme sayısı saklanır. Puan, aynı eserin farklı basılı baskılarını kapsayabilir. Birleşik baskı veya aynı adlı başka yazarın kitabının puanı aktarılmaz. Öykü derlemelerinin kapsamı, ücretsiz tek öykü dosyasıyla aynı olmayabilir.

Tanıtımlar 24 Aralık 2026 tarihinde erişilen kaynaklardan derlendi; puanlar değişebilir. Uygulamadaki `free_book_metadata.dart` bağlantısı yeni indirmede tanıtımı da yerelde saklar. Önceden ücretsiz indirilmiş bir kitabın tanıtımı yoksa Özet açılırken tamamlanır; mevcut kullanıcı tanıtımı ve okuma ilerlemesi korunur. Bu bağlantı yeni uygulama derlemesine dahildir; eski uygulama paketleri yalnız katalog alanı eklenmesiyle tanıtım dosyalarını okuyamaz.

## Yeni kitap ekleme

1. GitHub'da bu depoda `books/` klasörünü aç.
2. **Add file → Upload files** ile dosyayı sürükle ya da seç.
3. **Commit changes** ile kaydet.
4. `catalog.json` dosyasını aç, kalem simgesiyle düzenle ve kitap için yeni bir kayıt ekle (kayıtlar arasına virgül koymayı unutma), sonra yine **Commit changes**.

Örnek (yalnız anlatım içindir, gerçek kataloğa eklenmedi):

```json
{
  "id": "ornek-kitap-epub",
  "title": "Örnek Kitap",
  "author": "",
  "format": "epub",
  "url": "https://raw.githubusercontent.com/anilgedikoglu/leader-reader-library/main/books/ornek-kitap.epub"
}
```

Kurallar:

- Dosya adı kısa, küçük harfli ve boşluksuz olsun (ör. `ornek-kitap.epub`). `url` içindeki ad, dosya adıyla büyük/küçük harfi dahil birebir aynı olmalı.
- `id` benzersiz olsun ve sonradan değiştirilmesin.
- Yazar bilinmiyorsa `author` boş bırakılır, tahminle doldurulmaz.
- `format` yalnızca `pdf` ya da `epub` olabilir.
- Bir kitap depodan kaldırılırsa `catalog.json` içindeki kaydı da kaldırılır.

GitHub'ın tarayıcıdan yükleme sınırı dosya başına 25 MiB'dir. Daha büyük bir dosya gerekirse GitHub Releases'e eklenip oradaki doğrudan indirme bağlantısı `url` olarak kullanılabilir.
