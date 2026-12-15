# prompts.md — Yapay Zekâ Süreci, Hatalar ve Çözümler

## Kullanılan Araçlar ve Modeller
- Asistan: Gemini (MYE104 Ödev 4 kapsamında uygulama planlama, SQL, HTML/CSS/JS ve dokümantasyon desteği)
- Ortamlar: VS Code, Supabase, GitHub ve GitHub Pages

## Adım Adım Prompt ve Karar Kaydı
1. **Fikir ve Sayfa Planı:** `CONTEXT.md` taslağı oluşturuldu; kod yazılmadan önce sayfa yapısı ve veri akışı onaylandı.
2. **Veritabanı ve Güvenlik:** `etkinlik_istekleri` tablosu, RLS politikaları ve `anon` için `select, insert` izinleri `supabase.sql` içinde hazırlandı.
3. **Arayüz ve Supabase Bağlantısı:** `supabase-js` v2 CDN ile bağlanan, `390 px` mobil genişliğe uyumlu ve kullanıcı girdilerini `textContent` ile işleyen tek dosyalı `index.html` oluşturuldu.

## Karşılaşılan Hatalar ve Çözümler
- **Hata / Risk:** `permission denied for table etkinlik_istekleri` veya RLS engeli ihtimali.
  - **Çözüm:** `supabase.sql` içinde RLS aktif bırakılıp `select` ve `insert` policy tanımlandı ve `anon` rolüne gerekli tablo/sequence izinleri verildi.
- **Hata / Risk:** Kullanıcı metinlerinin `innerHTML` ile basılması sonucu XSS/bozulma riski.
  - **Çözüm:** Tüm dinamik alanlar `document.createElement` ve `textContent` kullanılarak sayfaya aktarıldı.
- **Not:** Kendi testlerin sırasında aldığın gerçek konsol hatalarını ve çözümlerini buraya ekleyebilirsin.
