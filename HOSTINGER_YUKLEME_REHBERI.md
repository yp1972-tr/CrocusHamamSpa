# 🚀 Crocus Hamam Spa - Hostinger Yükleme Rehberi

## 📦 Build Tamamlandı!

React uygulamanız başarıyla **statik dosyalara** dönüştürüldü. Artık Hostinger'a yükleyebilirsiniz!

---

## 📂 Yüklenecek Dosyalar

`/app/frontend/build/` klasöründeki **TÜM DOSYALARI** Hostinger'daki `public/` klasörüne yüklemeniz gerekiyor.

### Klasör Yapısı:

```
build/                          👉 Bu klasördeki HER ŞEYİ yükleyin
├── index.html                  ✅ Ana HTML dosyası
├── robots.txt                  ✅ SEO için
├── sitemap.xml                 ✅ SEO için
├── asset-manifest.json         ✅ Gerekli
└── static/                     ✅ CSS ve JavaScript dosyaları
    ├── css/
    │   ├── main.2bb78236.css
    │   └── main.2bb78236.css.map
    └── js/
        ├── main.da073a4b.js
        ├── main.da073a4b.js.LICENSE.txt
        └── main.da073a4b.js.map
```

---

## 🎯 Hostinger'a Yükleme Adımları

### Yöntem 1: File Manager ile (Önerilen)

1. **Hostinger Control Panel'e giriş yapın**
   - https://hpanel.hostinger.com/

2. **File Manager'ı açın**
   - Sol menüden "Dosyalar" > "File Manager"

3. **public_html klasörünü açın**
   - Domain'iniz için `public_html` veya `public/` klasörü

4. **Mevcut dosyaları temizleyin** (Varsa)
   - Eski dosyaları silin veya yedekleyin

5. **Build dosyalarını yükleyin**
   - "Upload" butonuna tıklayın
   - `/app/frontend/build/` içindeki **TÜM DOSYALARI** seçin
   - Yükleme tamamlanana kadar bekleyin

6. **Klasör yapısını kontrol edin**
   ```
   public_html/
   ├── index.html
   ├── robots.txt
   ├── sitemap.xml
   ├── asset-manifest.json
   └── static/
       ├── css/
       └── js/
   ```

### Yöntem 2: FTP ile

1. **FTP bilgilerinizi alın**
   - Hostinger Panel > "Dosyalar" > "FTP Hesapları"

2. **FileZilla veya benzeri FTP programı kullanın**
   - Host: ftp.yoursite.com
   - Username: FTP kullanıcı adınız
   - Password: FTP şifreniz
   - Port: 21

3. **Build klasörünü yükleyin**
   - Sol taraf: Bilgisayarınızdaki `/app/frontend/build/`
   - Sağ taraf: Hostinger'daki `public_html/`
   - Tüm dosyaları sürükle-bırak ile yükleyin

---

## ⚙️ Yükleme Sonrası Yapılacaklar

### 1. Google Analytics & Ads Kodlarını Ekleyin

Website şu anda çalışıyor, ancak Google Analytics ve Ads kodları placeholder (yer tutucu) durumunda.

**Nasıl yapılır?**

1. Hostinger File Manager'da `public_html/index.html` dosyasını açın
2. "Edit" butonuna tıklayın
3. Aşağıdaki satırları bulun ve değiştirin:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR_GA_ID"></script>
```

**YOUR_GA_ID** yerine kendi Google Analytics ID'nizi yazın (örn: G-ABC123XYZ)

```html
<!-- Google Ads -->
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR_ADS_ID"></script>
```

**YOUR_ADS_ID** yerine kendi Google Ads ID'nizi yazın (örn: AW-123456789)

4. Dosyayı kaydedin

### 2. Logo, Resim ve Videoları Yükleyin

Şu anda website çalışıyor ancak bazı resim ve videolar eksik.

**Yapılacaklar:**

1. **Logo ve Favicon:**
   - Logonuzu `public_html/` klasörüne `logo.png` olarak yükleyin
   - Favicon'u `favicon.ico` olarak yükleyin

2. **Galeri Resimleri:**
   - `public_html/galeri/` klasörü oluşturun
   - 40 galeri resminizi bu klasöre yükleyin
   - Dosya adları: `galeri-01.png`, `galeri-02.png`, ... `galeri-40.png`

3. **Slider Videoları:**
   - `public_html/videos/slider/` klasörleri oluşturun
   - Video dosyalarınızı bu klasöre yükleyin
   - Dosya adları: `slider-01.mp4`, `slider-02.mp4`, ... `slider-10.mp4`

### 3. Domain Ayarları

Eğer domain'iniz henüz bağlı değilse:

1. Hostinger Panel > "Domains"
2. Domain'inizi ekleyin
3. DNS ayarlarını yapın (Hostinger otomatik yapacak)
4. 24-48 saat içinde aktif olacak

---

## ✅ Test Etme

Website yüklendikten sonra test edin:

1. **Domain'inizi tarayıcıda açın** (örn: https://crocushamamspa.com)
2. **Tüm sayfaları kontrol edin:**
   - Ana Sayfa
   - Hizmetler
   - Galeri
   - İletişim
3. **Telefon ve WhatsApp butonlarını test edin**
4. **Mobil görünümü kontrol edin**

---

## 🔧 Sorun Giderme

### "404 Not Found" hatası alıyorum

**Çözüm:**
- `.htaccess` dosyası oluşturun `public_html/` içine:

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
```

### CSS/JS dosyaları yüklenmiyor

**Çözüm:**
- `static/` klasörünün doğru yüklendiğinden emin olun
- Tarayıcı önbelleğini temizleyin (Ctrl + Shift + Delete)
- Hostinger'da dosya izinlerini kontrol edin (644 olmalı)

### Resimler görünmüyor

**Çözüm:**
- Resim yollarının doğru olduğundan emin olun
- Dosya adlarında Türkçe karakter kullanmayın
- Büyük/küçük harf duyarlılığına dikkat edin

---

## 📊 Google Search Console'a Ekleyin

1. https://search.google.com/search-console/ adresine gidin
2. "Add Property" butonuna tıklayın
3. Domain'inizi girin: `https://crocushamamspa.com`
4. HTML tag yöntemiyle doğrulayın:
   - Google'ın verdiği meta tag'i kopyalayın
   - `index.html` dosyasını düzenleyin
   - `<head>` bölümüne meta tag'i ekleyin
5. Sitemap gönderin: `https://crocushamamspa.com/sitemap.xml`

---

## 🎉 Tamamlandı!

Artık website'niz canlı! Herhangi bir sorun yaşarsanız:

1. Hostinger Destek ile iletişime geçin
2. Dosya yollarını kontrol edin
3. Tarayıcı konsolunu kontrol edin (F12 tuşu)

**Website URL'niz:** https://crocushamamspa.com

Başarılar! 🚀