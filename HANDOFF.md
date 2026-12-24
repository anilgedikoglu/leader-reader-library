# Ücretsiz kitap kataloğu — devir teslim

## Ne yapıldı + değişen dosyalar
- Türkçe/İngilizce demo kayıtları kaldırıldı; önceki üç roman ve kimlikleri korundu. Önceden indirilen kullanıcı kopyaları silinmez.
- Kullanıcı açık kaynaklardan tamamlamayı onayladı. Birincil yayıncıdan 47 Türkçe eser, katalog kapağı ve gömülü EPUB kapağıyla eklendi. Toplam 50: 38 roman, dört öykü, üç tiyatro, üç deneme/anı, iki şiir kitabı.
- `catalog.json`, `books/` (47 EPUB), `covers/` (47 JPG), `sources.json`, `README.md`. Yeni dosyalar yayıncıdan alındığı baytlarla korunur; içlerindeki künye/telif bilgileri değiştirilmez. Kaynakta kamu malı esas metin ve yayıncının kapak/dizgi katkıları için CC0 bildirimi doğrulandı; kitap başına kaynak ve SHA-256 `sources.json` içinde.
- 51 kontrol geçti: 50 gerçek EPUB uygulamanın mevcut `FreeBook.fromJson`, `parseEpub` ve `epubCover` kodlarıyla açıldı; başlık/yazar, metin, Türkçe karakterler, katalog/gömülü kapak çözünürlüğü ve benzersiz kayıtlar doğrulandı. Yeni metinlerin uzunluğu yayıncı bildirimiyle karşılaştırıldı. ZIP/manifest/spine dosyaları ve EPUB içi CC0 bildirimi de doğrulandı. Kapaklar görsel olarak incelendi.

## Yarım kalan
- Kod/katalog işi kalmadı. Yeni uygulama derlemesi gerekmez; uygulama mevcut uzak katalog adresinden alır.

## Denenip olmayan ve nedeni
- Drive adaylarının birçoğu modern uyarlama/editör içeriği taşıdığı veya bozuk/eksik olduğu için eklenmedi. Birincil açık yayıncının kapaklı, tam EPUB baskıları kullanıldı.

## Sıradaki adım
- Telefonda Ücretsiz Kitaplar listesini yeniden açıp 50 kaydı kontrol et; eski liste CDN önbelleğinde kısa süre kalabilir. Uygulama sürümü çıkarmak veya mevcut kullanıcı kitaplarını silmek gerekmez.
- Yalnız repo yöneticisinin kitap ekleme yetkisini koru; ücretsiz kitaplar bütün kullanıcılara açık kalır. Bu veri güncellemesi için premium/aile/arama akışlarını değiştirme.
