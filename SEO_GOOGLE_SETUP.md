# Crocus Hamam Spa - SEO & Google Entegrasyonu Kurulum Rehberi

## 📊 Google Analytics Kurulumu

### Adım 1: Google Analytics Hesabı Oluşturma
1. [Google Analytics](https://analytics.google.com/) adresine gidin
2. "Yönetici" sekmesine tıklayın
3. "Hesap Oluştur" butonuna tıklayın
4. Hesap bilgilerinizi girin (Hesap Adı: Crocus Hamam Spa)
5. "Özellik Oluştur" sekmesinde:
   - Özellik Adı: Crocus Hamam Spa Website
   - Raporlama Saat Dilimi: Türkiye
   - Para Birimi: Türk Lirası (TRY)
6. "Veri Akışı Oluştur" sekmesinde:
   - Platform: Web
   - Website URL: https://crocushamamspa.com
   - Akış Adı: Crocus Website

### Adım 2: Tracking ID'yi Almak
- Google Analytics kurulumunu tamamladıktan sonra size bir **Ölçüm ID'si** verilecek
- Bu ID şu formatta olacak: `G-XXXXXXXXXX`
- Bu ID'yi not edin

### Adım 3: Website'e Tracking ID Ekleme
Website'inizde Google Analytics ve Google Ads tek bir `gtag.js` kod bloğunda birleştirilmiştir.

1. `/app/frontend/public/index.html` dosyasını açın
2. Aşağıdaki bölümü bulun:
   ```html
   <script async src="https://www.googletagmanager.com/gtag/js?id=YOUR_GA_ID"></script>
   <script>
     window.dataLayer = window.dataLayer || [];
     function gtag(){dataLayer.push(arguments);}
     gtag('js', new Date());
     gtag('config', 'YOUR_GA_ID');
     gtag('config', 'YOUR_ADS_ID');
   </script>
   ```
3. `YOUR_GA_ID` yerine (2 yerde) kendi Google Analytics Tracking ID'nizi yazın (format: `G-XXXXXXXXXX`)
4. `YOUR_ADS_ID` yerine kendi Google Ads Conversion ID'nizi yazın (format: `AW-XXXXXXXXX`)

**Örnek:**
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-ABC123XYZ"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-ABC123XYZ');
  gtag('config', 'AW-987654321');
</script>
```

> **Not:** gtag.js sadece bir kez yüklenir, hem Analytics hem Ads aynı blokta yapılandırılır.

---

## 📢 Google Ads Kurulumu

### Adım 1: Google Ads Hesabı Oluşturma
1. [Google Ads](https://ads.google.com/) adresine gidin
2. "Şimdi Başla" butonuna tıklayın
3. Hesap bilgilerinizi doldurun

### Adım 2: Conversion Tracking ID Alma
1. Google Ads hesabınızda "Araçlar ve Ayarlar" menüsüne tıklayın
2. "Ölçüm" bölümünden "Dönüşümler" seçeneğine tıklayın
3. "Yeni Dönüşüm İşlemi" butonuna tıklayın
4. "Website" seçeneğini seçin
5. Dönüşüm adını girin (örn: "Randevu Talebi")
6. Dönüşüm ID'sini not edin (format: `AW-XXXXXXXXX`)

### Adım 3: Website'e Ads Tracking Ekleme
Google Ads tracking kodu, Google Analytics ile aynı `gtag.js` bloğunda birleştirilmiştir.

1. `/app/frontend/public/index.html` dosyasını açın
2. Yukarıdaki Analytics kurulumunda eklediğiniz `gtag` bloğunda `YOUR_ADS_ID` yerine kendi Conversion ID'nizi yazın:
   ```javascript
   gtag('config', 'YOUR_ADS_ID');
   ```

> **Not:** Ayrı bir script bloğu eklemenize gerek yok. Analytics ve Ads aynı blokta çalışır.

---

## 🔍 Google Search Console Kurulumu

### Adım 1: Search Console'a Site Ekleme
1. [Google Search Console](https://search.google.com/search-console/) adresine gidin
2. "Mülk Ekle" butonuna tıklayın
3. "URL Öneki" seçeneğini seçin
4. Website URL'nizi girin: `https://crocushamamspa.com`

### Adım 2: Site Doğrulama
**HTML Dosyası Yöntemi:**
1. Google'ın verdiği HTML doğrulama dosyasını indirin
2. Bu dosyayı `/app/frontend/public/` klasörüne yükleyin
3. "Doğrula" butonuna tıklayın

**VEYA HTML Etiketi Yöntemi:**
1. Google'ın verdiği meta etiketi kopyalayın
2. `/app/frontend/public/index.html` dosyasını açın
3. `<head>` bölümüne meta etiketini ekleyin:
   ```html
   <meta name="google-site-verification" content="XXXXXXXXXXXXX" />
   ```

### Adım 3: Sitemap Gönderme
1. Search Console'da "Sitemap'ler" sekmesine gidin
2. "Yeni sitemap ekle" alanına şunu yazın: `sitemap.xml`
3. "Gönder" butonuna tıklayın

✅ Sitemap dosyanız zaten hazır: `/app/frontend/public/sitemap.xml`

---

## 📱 Yapılandırılmış Veri (Structured Data)

Website'nizde zaten aşağıdaki yapılandırılmış veriler kurulu:

### Local Business Schema
```json
{
  "@context": "https://schema.org",
  "@type": "HealthAndBeautyBusiness",
  "name": "Crocus Hamam Spa",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Bostancı Mah. Bağdat Cad. Ata Apt. No:524/B",
    "addressLocality": "Kadıköy",
    "postalCode": "34744",
    "addressCountry": "TR"
  },
  "telephone": "+905330238300",
  "openingHours": ["Tu-Su 11:00-22:00"]
}
```

Bu veriler Google'ın işletmenizi daha iyi anlamasını ve arama sonuçlarında zengin snippet'ler göstermesini sağlar.

---

## ✅ SEO Kontrol Listesi

### Yapılmış Olanlar:
- ✅ Meta etiketleri (title, description, keywords)
- ✅ Open Graph etiketleri (Facebook, sosyal medya)
- ✅ Twitter Card etiketleri
- ✅ Yapılandırılmış veriler (Schema.org)
- ✅ Sitemap.xml
- ✅ Robots.txt
- ✅ Canonical URL
- ✅ Responsive tasarım
- ✅ Hızlı yükleme
- ✅ Türkçe dil desteği
- ✅ Playfair Display font (Google Fonts)

### Yapılacaklar (Sizin Tarafınızdan):
- [ ] Google Analytics Tracking ID ekleme
- [ ] Google Ads Conversion ID ekleme
- [ ] Google Search Console doğrulama
- [ ] Google My Business profili oluşturma
- [ ] Sosyal medya hesapları oluşturma ve bağlama

---

## 🚀 Deploy Sonrası Adımlar

1. **Google Search Console'da Siteyi İndeksleme İsteği:**
   - Search Console > URL Denetimi
   - Website URL'nizi girin
   - "İndeksleme İste" butonuna tıklayın

2. **Google My Business Profili:**
   - [Google My Business](https://business.google.com/) adresine gidin
   - İşletmenizi ekleyin (Crocus Hamam Spa)
   - Adres, telefon, çalışma saatleri bilgilerini girin
   - Fotoğraflar yükleyin

3. **Sosyal Medya Entegrasyonu:**
   - Instagram, Facebook hesapları oluşturun
   - Footer bölümündeki sosyal medya linklerini güncelleyin
   - `/app/frontend/src/components/Footer.jsx` dosyasında `sameAs` alanını güncelleyin

---

## 📞 Destek

Herhangi bir sorunuz olursa, Google Analytics ve Google Ads yardım merkezlerinden destek alabilirsiniz:
- [Google Analytics Yardım](https://support.google.com/analytics)
- [Google Ads Yardım](https://support.google.com/google-ads)

---

**Not:** Tüm tracking kodları eklendikten sonra, website'i yeniden deploy etmeniz gerekmektedir.