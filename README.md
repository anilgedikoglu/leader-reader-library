# Leader Reader Ücretsiz Kitap Kataloğu

Leader Reader uygulamasının "Ücretsiz Kitaplar" ekranında listelenecek EPUB ve PDF dosyaları bu depoda durur.

- [Katalog (JSON)](https://raw.githubusercontent.com/anilgedikoglu/leader-reader-library/main/catalog.json)

## Seçki

Katalogda kapaklı, Türkçe 50 eser bulunur. Türkçe/İngilizce demo kayıtları ücretsiz listeden çıkarılmıştır; önceden indirilmiş kullanıcı kopyaları silinmez.

24 Aralık 2026 seçkisi: mevcut üç roman korunarak 47 eser eklendi. Toplamda 38 roman, dört öykü, üç tiyatro eseri, üç deneme/anı ve iki şiir kitabı vardır. Öyküler roman olarak etiketlenmez.

Yeni 47 EPUB ve kapak, [Müteferrika](https://muteferrika.pub/) yayıncısının kendi kaynağından alınmıştır. Dosyalar değiştirilmemiştir; içlerindeki başlık, yazar, künye ve telif bildirimleri korunur. Kapaklar hem katalogda hem EPUB'ın içinde bulunur.

Yayıncı, kendi dizgi, düzeltme, kapak ve künye katkılarından [CC0 ile feragat ettiğini](https://muteferrika.pub/telif/) açıklar. Kitap bazında kaynak, hak bildirimi, kontrol tarihi ve SHA-256 özetleri [sources.json](sources.json) dosyasındadır. Bu kayıt tüm ülkeler için telifsizlik garantisi değildir.

## Telif ve Kullanım Koşulları

Bu katalogdaki e-kitaplardan ücretsiz yararlanabilir, dosyaları kişisel okuma amacıyla indirebilirsiniz. Ücretsiz erişim, telif hakkının devredildiği veya dosyaların serbestçe yeniden dağıtılabileceği anlamına gelmez. Her eserin varsa kendi lisansı ve telif bildirimi geçerlidir. Yeniden yükleme, yayımlama, dağıtma, değiştirme veya ticari kullanım için eserin lisansına, hak sahibinin iznine ve ilgili mevzuata uyulmalıdır. Kullanıcı, indirdiği dosyaları nasıl kullandığından ve yeniden paylaştığından sorumludur. Bir dosyayı indirip kullanarak bu koşullara uymayı kabul edersiniz. Bu koşullar, kanundan doğan hakları, istisnaları veya tarafların yasal sorumluluklarını ortadan kaldırmaz. Kataloğa yalnızca yayımlama hakkımız olan veya lisansı dağıtıma izin veren içerikler eklenir.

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
