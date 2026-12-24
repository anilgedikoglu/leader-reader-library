# Ücretsiz kitap kataloğu — devir teslim

## Ne yapıldı + değişen dosyalar
- Demo kayıtları kaldırılmış, önceki üç roman korunmuş durumda. Toplam 50 Türkçe eser: 38 roman, dört öykü, üç tiyatro, üç deneme/anı, iki şiir.
- Yeni 47 eserin benzer şablon kapakları gerçek yayımlanmış baskı kapaklarıyla değiştirildi. Katalog ve EPUB gömülü kapağı aynı; her kapak farklı. `catalog.json`, `books/` (47 EPUB), `covers/` (47 yeni baskı kapağı), `sources.json`, `README.md` güncellendi. Mevcut üç roman ve kimlikleri korunur.
- Kapak sayfası görsel oranı ve OPF kapak/hak/değişiklik metaverisi güncellendi. Diğer bütün ZIP girdileri, kitap metinleri ve künye sayfaları kaynak dosyalarla bayt bazında aynı. Yeni kapakların CC0 olmadığı kaynak kaydında ayrıldı; kaynak/çıktı özetleri kayıtlı.
- Gerçek uygulamanın ayrıştırıcı/kapak koduyla 51 test geçti; 50 EPUB, katalog ve gömülü kapaklar açıldı. 47 kapak başlık/yazar eşleşmesi görsel olarak incelendi. Önceki üç kitaba dokunulmadı.

## Yarım kalan
- Telefonda önceden indirilmiş kitapların kapakları otomatik değiştirilmez; mevcut dosyalar ve okuma ilerlemeleri korunur.

## Denenip olmayan ve nedeni
- Bazı yayıncı görsel adresleri 404/DNS hatası verdi; aynı eserlerin başka doğrulanmış yayımlanmış baskı kapakları kullanıldı. Görsel üretilmedi veya şablon kapak hazırlanmadı.

## Sıradaki adım
- Katalog güncellemesini kullanmak için Ücretsiz Kitaplar sayfasını yeniden aç. Yeni uygulama sürümü gerekmez; yeni indirmeler güncel EPUB ve kapakları alır.
- Ücretsiz katalog yöneticiliği, premium/aile/arama akışları değiştirilmedi.
