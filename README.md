# esgij.github.io

Kişisel portfolyo sitesi: https://esgij.github.io

## Siteyi düzenleme

### Blog yazısı ekleme (en kolay yol)
1. https://app.pagescms.org adresine git, **Sign in with GitHub** ile giriş yap.
2. `esgij.github.io` deposunu seç → soldan **Blog** → **Add an entry**.
3. Başlık, tarih, kısa özet yaz; istersen kapak görseli seç; yazıyı yaz → **Save**.
4. **Yayınla** anahtarı kapalıyken yazı taslaktır, sitede görünmez. Hazır olunca anahtarı aç → **Save**; 1–2 dakika sonra yazı https://esgij.github.io/blog/ adresinde görünür.

Yazılar `_posts/` klasöründe `YYYY-AA-GG-baslik.md` olarak durur, görseller `images/blog/` içine yüklenir.

### Mevcut sayfaları düzenleme (index, 3D Art, Resume)
Bu sayfalar düz HTML. Tarayıcıdan düzenlemek için:
- **Tek küçük değişiklik:** GitHub'da dosyayı aç (ör. `index.html`) → sağ üstteki ✏️ kalem → değiştir → **Commit changes**.
- **Birden fazla dosya / görsel ekleme:** depo sayfasındayken klavyede `.` (nokta) tuşuna bas → tarayıcıda VS Code (github.dev) açılır. Dosyaları düzenle, görselleri sol paneldeki `images/` klasörüne sürükle-bırak, soldaki **Source Control** sekmesinden **Commit & Push**.

Her commit'ten 1–2 dakika sonra site güncellenir. Durumu depodaki **Actions** sekmesinden görebilirsin.

### Yapı
| Dosya / klasör | Ne işe yarar |
|---|---|
| `index.html`, `3dart.html`, `resume.html` | Ana sayfalar (düz HTML) |
| `style.css`, `script.js` | Tüm sitenin stili ve scriptleri |
| `images/`, `gifs/`, `documents/` | Görseller, GIF'ler, CV PDF'i |
| `_posts/` | Blog yazıları (Markdown) |
| `blog/index.html` | Blog liste sayfası |
| `_layouts/`, `_includes/` | Blog sayfalarının şablonu |
| `_config.yml` | Jekyll ayarları |
| `.pages.yml` | Pages CMS editör ayarları |
