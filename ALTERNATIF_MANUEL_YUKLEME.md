# 🚀 ALTERNATİF YÖNTEM: DOSYALARI MANUEL OLUŞTURMA

## Yöntem: Canlı Siteden Kaynak Kodları Kullan

Siteniz zaten `crocushamamspa.com` adresinde canlı. Bu dosyaları direkt tarayıcınızdan indirebilir ve başka hostinge yükleyebilirsiniz!

---

## 📋 ADIM 1: Tarayıcıdan Ana Dosyaları İndirin

### 1. index.html İndir

1. `https://crocushamamspa.com` adresine gidin
2. Sağ tık → **"Sayfayı Farklı Kaydet"** (Save Page As)
3. **"Sayfa kaynağı (HTML only)"** seçin
4. `index.html` olarak kaydedin

### 2. CSS Dosyasını İndirin

1. Tarayıcıda F12 tuşuna basın
2. **Network** sekmesine gidin
3. Sayfayı yenileyin (F5)
4. `main.*.css` dosyasını bulun
5. Sağ tık → **"Open in new tab"**
6. Ctrl+S ile kaydedin → `main.css` olarak

### 3. JavaScript Dosyasını İndirin

1. Yine Network sekmesinde
2. `main.*.js` dosyasını bulun
3. Sağ tık → **"Open in new tab"**
4. Ctrl+S ile kaydedin → `main.js` olarak

---

## 📁 ADIM 2: Klasör Yapısı Oluşturun

Bilgisayarınızda şu klasör yapısını oluşturun:

```
bostancihamami-website/
├── index.html              (tarayıcıdan indirdiğiniz)
├── favicon.png             (logonuz)
├── logo192.png             (logonuz)
├── logo512.png             (logonuz)
├── robots.txt              (aşağıda vereceğim)
├── sitemap.xml             (aşağıda vereceğim)
├── .htaccess               (aşağıda vereceğim)
├── galeri/
│   └── (22 resim - zaten yüklediğiniz)
└── static/
    ├── css/
    │   └── main.css        (tarayıcıdan indirdiğiniz)
    └── js/
        └── main.js         (tarayıcıdan indirdiğiniz)
```

---

## 📄 ADIM 3: Basit Dosyaları Oluşturun

### robots.txt
Notepad ile yeni dosya oluşturun, içine yapıştırın:

```
# https://www.robotstxt.org/robotstxt.html
User-agent: *
Allow: /

Sitemap: https://crocushamamspa.com/sitemap.xml
```

Dosyayı `robots.txt` olarak kaydedin.

---

### sitemap.xml
Notepad ile yeni dosya oluşturun, içine yapıştırın:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://crocushamamspa.com/</loc>
    <lastmod>2026-02-07</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.00</priority>
  </url>
  <url>
    <loc>https://crocushamamspa.com/hizmetler</loc>
    <lastmod>2026-02-07</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.90</priority>
  </url>
  <url>
    <loc>https://crocushamamspa.com/galeri</loc>
    <lastmod>2026-02-07</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.80</priority>
  </url>
  <url>
    <loc>https://crocushamamspa.com/iletisim</loc>
    <lastmod>2026-02-07</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.80</priority>
  </url>
  <url>
    <loc>https://crocushamamspa.com/hamam</loc>
    <changefreq>monthly</changefreq>
    <priority>0.70</priority>
  </url>
  <url>
    <loc>https://crocushamamspa.com/MaltepeMasajSalonu</loc>
    <changefreq>monthly</changefreq>
    <priority>0.70</priority>
  </url>
  <!-- Diğer 26 URL için de aynı şekilde ekleyin -->
</urlset>
```

Dosyayı `sitemap.xml` olarak kaydedin.

---

### .htaccess
Notepad ile yeni dosya oluşturun, içine yapıştırın:

```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteCond %{REQUEST_FILENAME} !-l
  RewriteRule . /index.html [L]
</IfModule>

<IfModule mod_deflate.c>
  AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css text/javascript application/javascript application/json
</IfModule>

<IfModule mod_expires.c>
  ExpiresActive On
  ExpiresByType image/jpg "access plus 1 year"
  ExpiresByType image/jpeg "access plus 1 year"
  ExpiresByType image/gif "access plus 1 year"
  ExpiresByType image/png "access plus 1 year"
  ExpiresByType text/css "access plus 1 month"
  ExpiresByType application/javascript "access plus 1 month"
</IfModule>
```

Dosyayı `.htaccess` olarak kaydedin.
**ÖNEMLİ:** Dosya adı `.htaccess` olmalı (başında nokta var!)

---

## 🖼️ ADIM 4: Resimleri Ekleyin

### Galeri Klasörü
Zaten yüklediğiniz 22 resmi `galeri/` klasörüne koyun.

### Logo Dosyaları
- Logonuzu `favicon.png` olarak kaydedin
- Aynı logoyu kopyalayıp `logo192.png` olarak kaydedin
- Aynı logoyu kopyalayıp `logo512.png` olarak kaydedin

---

## 📤 ADIM 5: Hostinger'a Yükleyin

### FileZilla ile (Önerilen)

1. **FileZilla İndirin:** https://filezilla-project.org/
2. **FTP Bilgilerinizi Hostinger'dan Alın:**
   - Hostinger → Dosyalar → FTP Hesapları
   - FTP sunucusu, kullanıcı adı, şifre

3. **FileZilla'da Bağlantı Kurun:**
   - Host: `ftp.yourdomain.com`
   - Username: FTP kullanıcı adınız
   - Password: FTP şifreniz
   - Port: 21
   - "Quickconnect" tıklayın

4. **Dosyaları Yükleyin:**
   - Sol taraf: Bilgisayarınızdaki klasör
   - Sağ taraf: Hostinger'daki `public_html/`
   - Tüm dosyaları sürükleyip bırakın

### Veya File Manager ile

1. Hostinger → File Manager
2. `public_html/` klasörüne gidin
3. Upload ile tüm dosyaları yükleyin

---

## ✅ ADIM 6: Test Edin

1. Domain'inizi açın (yeni hostingteki)
2. Sayfaların yüklendiğini kontrol edin
3. Telefon/WhatsApp butonlarını test edin
4. Galeri resimlerinin göründüğünü kontrol edin

---

## 🎯 ÖNEMLİ NOTLAR

### index.html İçindeki Dosya Yolları

İndirdiğiniz `index.html` dosyasında dosya yolları şöyle olacak:

```html
<link href="/static/css/main.2bb78236.css" rel="stylesheet">
<script src="/static/js/main.da073a4b.js"></script>
```

**DİKKAT:** Bu dosya isimleri değişebilir. Kendi indirdiğiniz dosyaların adlarını kontrol edin!

Eğer dosya adları farklıysa:
1. index.html'i Notepad++ ile açın
2. Dosya yollarını düzeltin
3. Kaydedin

---

## 💡 DAHA KOLAY YÖNTEM: WinSCP Kullanın (Windows)

1. **WinSCP İndirin:** https://winscp.net/
2. Hostinger FTP bilgilerinizi girin
3. Sağ taraftaki `public_html/` klasörüne gidin
4. Sol taraftaki bilgisayarınızdaki dosyaları sürükleyin
5. Yükleme otomatik olacak

---

## 🔄 Özet

```
1. crocushamamspa.com → Sağ Tık → Sayfayı Kaydet
   ↓
2. F12 → Network → CSS ve JS dosyalarını indir
   ↓
3. robots.txt, sitemap.xml, .htaccess oluştur
   ↓
4. Klasör yapısını oluştur
   ↓
5. FileZilla veya File Manager ile yükle
   ↓
6. Test et
```

---

## 🆘 Sorun mu Var?

Eğer bu yöntemde de sorun yaşarsanız, bana şunu söyleyin:
- Hangi adımda takıldınız?
- Ne tür bir hata alıyorsunuz?

Size daha detaylı yardımcı olabilirim! 🚀

---

**Alternatif Alternatif:** Eğer bu da karmaşık gelirse, canlı siteden direkt wget veya curl ile tüm dosyaları çekmenizi sağlayabilirim. Ama bu yöntem daha basit! 😊
