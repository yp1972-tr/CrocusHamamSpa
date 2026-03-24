# 🚀 HIZLI KURULUM KARTI

## 📦 İndirme
Dosya: `/app/frontend/bostancihamami-website.tar.gz` (74 MB)

## 📁 Yükleme
1. Hostinger → File Manager
2. `public_html/` klasörünü temizle
3. Tüm dosyaları yükle
4. .htaccess dosyasının yüklendiğini kontrol et

## 🔑 Google Analytics & Ads

### Düzenlenecek Dosya:
`public_html/index.html`

### Değiştirilecek Satırlar:

**11. Satır:**
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR_GA_ID"></script>
```
→ `YOUR_GA_ID` yerine: `G-ABC123XYZ` (sizin GA ID'niz)

**16. Satır:**
```javascript
gtag('config', 'YOUR_GA_ID');
```
→ `YOUR_GA_ID` yerine: `G-ABC123XYZ`

**21. Satır:**
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR_ADS_ID"></script>
```
→ `YOUR_ADS_ID` yerine: `AW-123456789` (sizin Ads ID'niz)

**26. Satır:**
```javascript
gtag('config', 'YOUR_ADS_ID');
```
→ `YOUR_ADS_ID` yerine: `AW-123456789`

## ✅ Test
- Ana sayfa: https://crocushamamspa.com
- Hizmetler: https://crocushamamspa.com/hizmetler
- Galeri: https://crocushamamspa.com/galeri
- İletişim: https://crocushamamspa.com/iletisim
- Google Ads URL: https://crocushamamspa.com/MaltepeMasajSalonu

## 📊 Google Services

### Analytics ID Alma:
https://analytics.google.com → Ölçüm ID (G-XXXXXXXXXX)

### Ads ID Alma:
https://ads.google.com → Araçlar → Dönüşümler → Conversion ID (AW-XXXXXXXXX)

### Search Console:
https://search.google.com/search-console → Add Property → HTML tag ile doğrula

## 🎯 28 Google Ads URL'leri

- /hamam
- /MaltepeMasajSalonu
- /MaltepeHamami
- /UmraniyeHamami
- /UmraniyeMasajSalonu
- /UskudarHamami
- /UskudarMasajSalonu
- /KadikoyHamami
- /KadikoyMasajSalonu
- /AnadoluyakasiHamami
- /AnadoluyakasiMasajSalonu
- /AtasehirHamami
- /AtasehirMasajSalonu
- /BostanciHamami
- /BostanciMasajSalonu
- /KartalHamami
- /KartalMasajSalonu
- /BagdatCaddesiHamami
- /BagdatCaddesiMasajSalonu
- /KucukyaliHamami
- /KucukyaliMasajSalonu
- /GoztepeHamami
- /GoztepeMasajSalonu
- /ErenkoyHamami
- /ErenkoyMasajSalonu

## 📞 İletişim Bilgileri

**Telefon Numaraları (2 adet):**
- +90 530 095 73 03
- +90 545 499 79 15

**Email:** randevu@crocushamamspa.com

**Adres:** Bostancı Mah. Bağdat Cad. Ata Apt. No:524/B 34744 Kadıköy/İstanbul

## 🔧 Sorun Giderme

**404 Hatası:** .htaccess dosyasını kontrol et
**Resimler görünmüyor:** galeri/ klasörünü kontrol et
**CSS yüklenmiyor:** static/ klasörünü kontrol et

---

**Detaylı Rehber:** HOSTINGER_KURULUM_REHBERI.md
