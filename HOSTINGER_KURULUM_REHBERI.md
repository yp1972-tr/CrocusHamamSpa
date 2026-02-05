# 🚀 Bostancı Hamam Spa - Hostinger Kurulum Rehberi

## 📦 Build Dosyası İndirme

Build dosyalarınız şu konumda hazır:
```
/app/frontend/bostancihamami-website.tar.gz (74 MB)
```

**İndirme Yöntemleri:**

### Yöntem 1: Emergent'tan İndirme (Önerilen)
1. Emergent workspace'inizde terminal açın
2. Aşağıdaki komutu çalıştırın:
```bash
cd /app/frontend
python3 -m http.server 8080
```
3. Tarayıcınızda açılan linke gidin
4. `bostancihamami-website.tar.gz` dosyasını indirin

### Yöntem 2: Support Ekibi
Eğer indirme sorunu yaşarsanız, Emergent destek ekibine başvurun.

---

## 📁 Dosya Yapısı

İndirdiğiniz arşivi açtığınızda şu klasör yapısını göreceksiniz:

```
bostancihamami-website/
├── index.html                  # Ana HTML dosyası
├── favicon.png                 # Sekme logosu
├── logo192.png                # Mobil logo (küçük)
├── logo512.png                # Mobil logo (büyük)
├── robots.txt                 # SEO için
├── sitemap.xml                # SEO için
├── asset-manifest.json        # Dosya listesi
├── .htaccess                  # Apache ayarları
├── galeri/                    # 22 galeri resmi
│   └── *.png (22 adet)
└── static/                    # CSS ve JavaScript
    ├── css/
    │   └── main.*.css
    └── js/
        └── main.*.js
```

---

## 🌐 Hostinger'a Yükleme (Adım Adım)

### 1️⃣ Dosyaları Hazırlayın

1. `bostancihamami-website.tar.gz` dosyasını bilgisayarınıza indirin
2. Windows: WinRAR/7-Zip ile açın
3. Mac/Linux: Terminal'de `tar -xzf bostancihamami-website.tar.gz`
4. Klasör içindeki **TÜM DOSYALARI** seçin

### 2️⃣ Hostinger'a Giriş

1. https://hpanel.hostinger.com/ adresine gidin
2. Google hesabınızla giriş yapın
3. Sol menüden **"Dosyalar"** → **"File Manager"** seçin

### 3️⃣ public_html Klasörünü Temizleyin

**ÖNEMLİ:** Önce yedek alın!

1. `public_html` veya `public/` klasörüne gidin
2. İçindeki **eski dosyaları silin** veya yedekleyin
3. Klasör boş olmalı

### 4️⃣ Yeni Dosyaları Yükleyin

1. **"Upload"** (Yükle) butonuna tıklayın
2. Build klasöründeki **TÜM DOSYALARI** seçin:
   - index.html ✅
   - favicon.png ✅
   - logo192.png ✅
   - logo512.png ✅
   - robots.txt ✅
   - sitemap.xml ✅
   - .htaccess ✅
   - galeri/ klasörü ✅
   - static/ klasörü ✅

3. Yükleme tamamlanana kadar bekleyin (2-5 dakika)

### 5️⃣ Klasör Yapısını Kontrol Edin

Hostinger'daki `public_html/` klasörünüz şöyle görünmeli:

```
public_html/
├── index.html
├── favicon.png
├── logo192.png
├── logo512.png
├── robots.txt
├── sitemap.xml
├── .htaccess
├── asset-manifest.json
├── galeri/
│   └── (22 resim)
└── static/
    ├── css/
    └── js/
```

---

## ⚙️ .htaccess Dosyası

**.htaccess dosyası çok önemli!** React routing'i çalışması için gerekli.

Eğer .htaccess dosyası görünmüyorsa veya yüklenemediyse:

1. Hostinger File Manager'da **"New File"** (Yeni Dosya)
2. Dosya adı: `.htaccess`
3. Aşağıdaki kodu içine yapıştırın:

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

# Gzip Compression
<IfModule mod_deflate.c>
  AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css text/javascript application/javascript application/json
</IfModule>

# Browser Caching
<IfModule mod_expires.c>
  ExpiresActive On
  ExpiresByType image/jpg "access plus 1 year"
  ExpiresByType image/jpeg "access plus 1 year"
  ExpiresByType image/gif "access plus 1 year"
  ExpiresByType image/png "access plus 1 year"
  ExpiresByType text/css "access plus 1 month"
  ExpiresByType application/javascript "access plus 1 month"
</IfModule>

# Security Headers
<IfModule mod_headers.c>
  Header set X-Content-Type-Options "nosniff"
  Header set X-Frame-Options "SAMEORIGIN"
  Header set X-XSS-Protection "1; mode=block"
</IfModule>
```

---

## 🔍 Test Edin

1. Domain adresinizi tarayıcıda açın: `https://bostancihamami.com`
2. Ana sayfanın yüklendiğini kontrol edin
3. Menüden diğer sayfalara gidin:
   - Hizmetler
   - Galeri
   - İletişim
4. Google Ads URL'lerini test edin:
   - https://bostancihamami.com/MaltepeMasajSalonu
   - https://bostancihamami.com/KadikoyHamami
5. Telefon ve WhatsApp butonlarına tıklayın
6. Mobil görünümü kontrol edin (F12 → mobil simülasyon)

---

## 📊 Google Analytics & Google Ads Entegrasyonu

### Google Analytics Kurulumu

1. **Google Analytics Hesabı Oluşturun:**
   - https://analytics.google.com/ adresine gidin
   - "Hesap Oluştur" → "Web sitesi" seçin
   - Site bilgilerinizi girin
   - **Ölçüm ID'nizi alın** (Örnek: `G-ABC123XYZ`)

2. **Hostinger'da index.html Dosyasını Düzenleyin:**
   - File Manager → `public_html/index.html`
   - "Edit" butonuna tıklayın
   - **11. satırı bulun:**
   
   ```html
   <script async src="https://www.googletagmanager.com/gtag/js?id=YOUR_GA_ID"></script>
   ```
   
   - `YOUR_GA_ID` yerine kendi ID'nizi yazın:
   
   ```html
   <script async src="https://www.googletagmanager.com/gtag/js?id=G-ABC123XYZ"></script>
   ```
   
   - **16. satırda da değiştirin:**
   
   ```javascript
   gtag('config', 'YOUR_GA_ID');
   ```
   
   Şöyle olmalı:
   
   ```javascript
   gtag('config', 'G-ABC123XYZ');
   ```

3. **Kaydedin ve Test Edin:**
   - "Save" butonuna tıklayın
   - Site'yi ziyaret edin
   - 24-48 saat içinde Analytics'te veri görmeye başlayacaksınız

---

### Google Ads Kurulumu

1. **Google Ads Hesabı Oluşturun:**
   - https://ads.google.com/ adresine gidin
   - "Şimdi Başla" butonuna tıklayın

2. **Conversion Tracking ID Alın:**
   - Google Ads hesabınızda → "Araçlar ve Ayarlar"
   - "Ölçüm" → "Dönüşümler"
   - "Yeni Dönüşüm İşlemi" → "Website"
   - Conversion ID'nizi alın (Örnek: `AW-123456789`)

3. **Hostinger'da index.html Dosyasını Düzenleyin:**
   - File Manager → `public_html/index.html`
   - "Edit" butonuna tıklayın
   - **21. satırı bulun:**
   
   ```html
   <script async src="https://www.googletagmanager.com/gtag/js?id=YOUR_ADS_ID"></script>
   ```
   
   - `YOUR_ADS_ID` yerine kendi ID'nizi yazın:
   
   ```html
   <script async src="https://www.googletagmanager.com/gtag/js?id=AW-123456789"></script>
   ```
   
   - **26. satırda da değiştirin:**
   
   ```javascript
   gtag('config', 'YOUR_ADS_ID');
   ```
   
   Şöyle olmalı:
   
   ```javascript
   gtag('config', 'AW-123456789');
   ```

4. **Kaydedin**

---

### Özet: index.html'de Değiştirilecek Satırlar

**Dosya:** `public_html/index.html`

```html
<!-- 11. SATIR - Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-BURAYA-SIZIN-GA-ID"></script>

<!-- 16. SATIR -->
gtag('config', 'G-BURAYA-SIZIN-GA-ID');

<!-- 21. SATIR - Google Ads -->
<script async src="https://www.googletagmanager.com/gtag/js?id=AW-BURAYA-SIZIN-ADS-ID"></script>

<!-- 26. SATIR -->
gtag('config', 'AW-BURAYA-SIZIN-ADS-ID');
```

**NOT:** `YOUR_GA_ID` ve `YOUR_ADS_ID` kelimelerini kendi ID'lerinizle değiştirin!

---

## 🔐 Google Search Console

1. **Search Console'a Site Ekleyin:**
   - https://search.google.com/search-console/ adresine gidin
   - "Add Property" → "URL prefix"
   - `https://bostancihamami.com` girin

2. **HTML Tag ile Doğrulayın:**
   - Google size bir meta tag verecek:
   
   ```html
   <meta name="google-site-verification" content="XXXXXXXXXX" />
   ```
   
   - Bu tag'i `index.html` dosyasının `<head>` bölümüne ekleyin
   - File Manager → `public_html/index.html` → Edit
   - 8. satırdan sonra ekleyin
   - Save edin
   - Google'da "Verify" butonuna tıklayın

3. **Sitemap Gönderin:**
   - Search Console → "Sitemaps"
   - `sitemap.xml` yazın
   - "Submit" (Gönder)

✅ Sitemap dosyanız zaten hazır: `https://bostancihamami.com/sitemap.xml`

---

## 🎯 Google Ads Kampanya Önerileri

Site'nizde 28 farklı URL var. Her biri için ayrı kampanya oluşturabilirsiniz:

### Örnek Kampanya 1: Maltepe
- **Hedef URL:** https://bostancihamami.com/MaltepeMasajSalonu
- **Anahtar Kelimeler:** "maltepe masaj salonu", "maltepe hamam"
- **Hedef Bölge:** Maltepe, İstanbul

### Örnek Kampanya 2: Kadıköy
- **Hedef URL:** https://bostancihamami.com/KadikoyHamami
- **Anahtar Kelimeler:** "kadıköy hamam", "kadıköy spa"
- **Hedef Bölge:** Kadıköy, İstanbul

**Tüm Lokasyonlar:**
- Maltepe
- Ümraniye
- Üsküdar
- Kadıköy
- Anadolu Yakası
- Ataşehir
- Bostancı
- Kartal
- Bağdat Caddesi
- Küçükyalı
- Göztepe
- Erenköy

Her biri için ayrı kampanya = **Daha iyi hedefleme + Daha yüksek dönüşüm!**

---

## 🛠️ Sorun Giderme

### 1. "404 Not Found" Hatası

**Çözüm:** `.htaccess` dosyasını kontrol edin
- Dosya var mı?
- İçeriği doğru mu?
- Dosya izinleri 644 olmalı

### 2. Resimler Görünmüyor

**Çözüm:**
- `galeri/` klasörünün yüklendiğini kontrol edin
- Tarayıcı önbelleğini temizleyin (Ctrl + Shift + Delete)
- File Manager'da dosya yollarını kontrol edin

### 3. CSS/JavaScript Yüklenmiyor

**Çözüm:**
- `static/` klasörünün yüklendiğini kontrol edin
- Tarayıcı konsolunu açın (F12) ve hataları kontrol edin
- Dosya izinlerini kontrol edin

### 4. Telefon/WhatsApp Butonları Çalışmıyor

**Çözüm:**
- Mobil cihazda test edin
- WhatsApp uygulamasının yüklü olduğundan emin olun

---

## 📞 Destek

### Hostinger Destek
- **Live Chat:** hpanel.hostinger.com (sağ alt köşe)
- **Email:** support@hostinger.com

### Emergent Destek
- **Discord:** https://discord.gg/VzKfwCXC4A
- **Email:** support@emergent.sh

---

## ✅ Kurulum Kontrol Listesi

Kurulumu tamamladıktan sonra kontrol edin:

- [ ] Ana sayfa yükleniyor (https://bostancihamami.com)
- [ ] Tüm sayfalar çalışıyor (Hizmetler, Galeri, İletişim)
- [ ] Google Ads URL'leri çalışıyor (/MaltepeMasajSalonu vb.)
- [ ] Telefon butonları 2 numara gösteriyor
- [ ] WhatsApp butonları açılıyor
- [ ] Galeri sayfasında 22 resim var
- [ ] Hizmetler sayfasında 5 video var
- [ ] Ana sayfada 6 video slider çalışıyor
- [ ] Google Maps doğru konumu gösteriyor
- [ ] Favicon (sekme logosu) görünüyor
- [ ] Mobilde responsive çalışıyor
- [ ] Google Analytics kodu eklendi
- [ ] Google Ads kodu eklendi
- [ ] Google Search Console'a eklendi
- [ ] Sitemap gönderildi

---

## 🎉 Tebrikler!

Website'niz artık canlı! 

**Sıradaki Adımlar:**
1. Google Ads kampanyaları oluşturun
2. Sosyal medya hesaplarınızı oluşturun
3. Google My Business profili ekleyin
4. Müşteri yorumları toplayın

Başarılar! 🚀

---

**Son Güncelleme:** 5 Şubat 2026
**Hazırlayan:** Emergent AI
**Website:** https://bostancihamami.com
