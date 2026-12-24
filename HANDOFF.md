# Ücretsiz kitap kataloğu — devir teslim

## Ne yapıldı + değişen dosyalar
- Demo kayıtları kaldırıldı; üç eski roman korunarak 47 eser eklendi, toplam 50 Türkçe kitap. Yeni 47 eserde gerçek yayımlanmış baskı kapakları katalog ve EPUB içinde aynı; metinler korunur.
- `metadata/` altında 50 tanıtım eklendi: konu, kısa editoryal tanıtım, 43 eserde kaynaklı okur yorumu özeti, toplam 88 doğrulanmış 1000Kitap/Goodreads puanı. 12 puan doğrulanamadı olarak işaretli; kişisel tekil notlar ve birleşik baskı puanları aktarılmadı. Kaynak bağlantıları/tarihleri ve varsa değerlendirme sayıları kayıtlı. `catalog.json` metadata bağlantıları ve `README.md` güncellendi.
- Gerçek uygulamanın BookMeta ayrıştırıcısıyla 50 kayıt + iki kapsam testi (52), indirme/kayıt/çevrimdışı/bozuk veri/veri koruma ve açık-koyu Özet ekranı testleri (16) geçti. Değişen Dart dosyalarının analizi temiz.
- Uygulama bağlantısı `C:/src/leaderreader/lib/{free_book_metadata,free_books,book_info}.dart`, regresyon `test/free_book_metadata_test.dart`. Yeni indirmede tanıtım saklanır; eski ücretsiz kitapta Özet açılınca eksik tanıtım tamamlanır. Var olan tanıtım, kitap, not ve ilerleme ezilmez.

## Yarım kalan
- Telefonun mevcut uygulama paketi yeni tanıtım bağlantısını içermez; sonraki derlemeye alınmalı. Yeni test/mağaza sürümü bu işte çıkarılmadı.
- Az bilinen eserlerde doğrulanamayan 12 puan ve yeterli yorum bulunamayan yedi eser açıkça işaretli; tahmini veri girilmedi.

## Denenip olmayan ve nedeni
- Bazı aramalar aynı adlı farklı yazarı, kişisel puanı veya birleşik baskıyı getiriyordu; başlık/yazar/kapsam kontrolüyle elendi. Kaynak HTML başlığı yazım farkları, kısaltmalar ve bitişik yazımlar eser bazında doğrulandı.
- İlk test yanıtları varsayılan Latin-1 ile kodlandığından Türkçe karakterler yazılamadı; fixture gerçek sunucudaki UTF-8 baytlarına çevrildi. Üretim kodu zaten UTF-8 okur.

## Sıradaki adım
- Sonraki uygulama derlemesine yukarıdaki dört Dart dosyasını dahil et. Gerçek telefonda ücretsiz yeni indirme ve önceden indirilmiş kitapta Özet, kaynak bağlantıları ve ilk indirmeden sonra çevrimdışı gösterimi doğrula.
- Katalog/kapak güncellemesi için ayrıca uygulama sürümü gerekmez; tanıtım dosyası bağlantısı için yeni derleme gerekir. Ücretli/aile/arama ve katalog yöneticisi akışları değiştirilmedi.
