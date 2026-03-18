# REFLECTION - Cinemology Projesi

## Proje Özeti
Cinemology, sinema tutkunları için geliştirilmiş, 60 başyapıtın yer aldığı dinamik ve modern bir film kütüphanesidir. Proje, herhangi bir dış kütüphaneye veya framework'e (React, Vue vb.) ihtiyaç duymadan, tamamen **"Vanilla" (Saf) HTML, CSS ve JavaScript** kullanılarak tek bir sayfa üzerinde (Single Page Application) pürüzsüz çalışacak şekilde inşa edilmiştir.

## Kullanılan Teknolojiler
- **HTML5:** Semantik web standartlarına uygun iskelet mimarisi.
- **CSS3:** Flexbox ve CSS Grid ile tamamen duyarlı (responsive) tasarım, dinamik geçişler (animations) ve modern arayüz.
- **Vanilla JavaScript:** DOM manipülasyonu, gelişmiş filtreleme, arama ve UI etkileşim yönetimi.
- **Web Storage API (localStorage):** Kullanıcı tercihlerini (Favori filmler) tarayıcı hafızasında tutarak veri sürekliliği sağlama.

## Geliştirilen Özellikler ve Öğrenilen Kavramlar
1. **Dinamik İçerik Yönetimi:** 60 filmin tüm verileri JS nesnelerinde (Array & Object) saklandı ve ekrana dinamik olarak döngülerle (`.map()`, `.forEach()`) basıldı.
2. **Karanlık/Aydınlık Tema (Dark/Light Mode):** Sistem değişkenleri (`var(--)`) kullanılarak, HTML üzerinden tek bir tıkla tüm sitenin tema renklerinin anında değişmesi sağlandı.
3. **Netflix Tarzı Akıllı Modal (Pop-up):** Filmlere tıklandığında ekranı kaplayan detay penceresi tasarlandı. `z-index` ve `backdrop-filter` kavramları ile tasarıma estetik bir derinlik yaratıldı.
4. **Tarayıcı Hafızası (localStorage):** Kalp (Favori) butonuna basılan filmler uygulamanın hafızasına kalıcı olarak kaydedildi.
5. **Gelişmiş Algoritmik Sıralama ve Arama:** Puan, yıl ve alfabe bazlı anlık sıralama algoritmaları `.sort()` ve `.filter()` fonksiyonlarıyla performanstan ödün vermeden entegre edildi.
6. **Esnek Mobil Tasarım (Responsive UI):** Yalnızca CSS `@media` sorguları değil, aynı zamanda kullanıcı kontrollü "Dinamik Görünüm Boyutu" (Grid 2'li, 3'lü dizilim vs.) seçicisi eklenerek mobil UX en üst seviyeye çıkarıldı.
7. **Dinamik URL Üretimi:** "Fragmanı İzle" butonları her film için manuel olarak işlenmek yerine, JS `encodeURIComponent` kullanılarak YouTube arama motoruna akıllıca yönlendirildi. Bu sayede 60 filmin kırık bağlantı (404) olasılığı sıfıra indirildi.

## Karşılaşılan Zorluklar ve Çözümler
- **Saf (Vanilla) JS ile Veri Mimarisini Yönetmek:** 60 adet uzun veriyi (film adı, yıl, konu, yönetmen, oyuncular, görsel) tek bir HTML dosyası içinde okunaklı tutmak zordu. Çözüm olarak; veri yükü `chunk` isimli parçalara ve eşleştirme mekanizması (Metadata Mapping) kullanan dinamik sözlüklere bölünerek modüler hale getirildi.
- **Mobilde Kaydırma (Scroll) Yorgunluğu:** Klasik yukarı-aşağı dizilim, 60 filmde kullanışsız hale geldiğinden CSS Grid yapısı dinamikleştirildi ve kullanıcıların mobil ekrana tek bir sırada 2 veya 3 kart sığdırabilmeleri sağlandı.

## Gelecek Planları ve İyileştirmeler (Future Work)
- Bir veritabanı (örn. Firebase veya Supabase) entegrasyonuyla kullanıcı yetkilendirmesi (Giriş Yap / Kayıt Ol) eklenmesi.
- Dışarıdan üçüncü parti API'ler (örn. TMDB/OMDB API) veri çekilerek, sistemdeki film sayısının her gün otomatik güncellenmesi.
- Filmlere kullanıcıların yorum bırakabileceği bir topluluk alanı kazandırılması.

---
**Proje Sahibi:** 
**Geliştirme Tarihi:** Mart 2026
