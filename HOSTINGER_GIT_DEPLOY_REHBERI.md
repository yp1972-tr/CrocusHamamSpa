# Crocus Hamam Spa - Hostinger Git Deploy Rehberi

## Oncelikle Bilmeniz Gerekenler

- Siteniz **React** ile yapilmis
- Hostinger "Web Sitesi" bolumunden GitHub reponuzu baglayarak otomatik deploy yapabilirsiniz
- Her GitHub'a push yaptiginizda site otomatik guncellenir

---

## ADIM 1: Hostinger Paneline Giris

1. **hpanel.hostinger.com** adresine gidin
2. Hesabiniza giris yapin
3. Sol menuden **"Web Siteleri"** bolumune tiklayin

---

## ADIM 2: Yeni Web Sitesi Olusturma

1. **"Web Sitesi Ekle"** veya **"Olustur"** butonuna tiklayin
2. Hosting planinizi secin (zaten varsa mevcut olani kullanin)
3. Domain olarak **crocushamamspa.com** secin veya girin

---

## ADIM 3: Git Deployment Baglantisi

1. Web sitenizin yonetim panelinde **"Gelismis"** bolumune gidin
2. **"Git"** secenegine tiklayin
3. **"GitHub Hesabini Bagla"** butonuna tiklayin
4. GitHub hesabiniza erisim izni verin
5. Acilan listeden **sitenizin reposunu** secin
6. **Branch** olarak **"main"** secin

---

## ADIM 4: Build Ayarlari (EN ONEMLI KISIM)

Hostinger size build ayarlarini soracak. Asagidaki bilgileri **AYNEN** girin:

| Ayar | Deger |
|------|-------|
| **Root dizini** | `frontend` |
| **Build komutu** | `yarn install && yarn build` |
| **Publish dizini** | `build` |
| **Node.js surumu** | `18` veya `20` (hangisi varsa) |

> **ONEMLI:** Root dizini olarak `frontend` secmeyi unutmayin! Proje dosyalari bu klasorun icinde.

---

## ADIM 5: Deploy Etme

1. Ayarlari kaydettikten sonra **"Deploy"** butonuna tiklayin
2. Hostinger otomatik olarak:
   - GitHub'dan kodlari cekecek
   - `yarn install` ile paketleri yukleyecek
   - `yarn build` ile siteyi derleyecek
   - Derlenmis dosyalari yayinlayacak
3. Bu islem 2-5 dakika surebilir
4. "Deploy basarili" mesajini bekleyin

---

## ADIM 6: Domain Ayarlari

Eger domain zaten Hostinger'da ise otomatik baglanir. Degilse:

1. Domain saglayicinizin DNS paneline gidin
2. Asagidaki kayitlari ekleyin:

| Tur | Ad | Deger |
|-----|-----|-------|
| **A** | `@` | Hostinger'in verdigi IP adresi |
| **A** | `www` | Hostinger'in verdigi IP adresi |
| **CNAME** | `www` | `crocushamamspa.com` |

> Hostinger IP adresini paneldeki **"Domain"** bolumunden bulabilirsiniz.

---

## ADIM 7: SSL Sertifikasi

1. Hostinger panelinde **"Guvenlik"** > **"SSL"** bolumune gidin
2. **"Ucretsiz SSL Kur"** butonuna tiklayin
3. SSL aktif olduktan sonra siteniz `https://` ile acilacak

---

## Sorun Giderme

### Build hatasi aliyorsaniz:
- Node.js surumunu **18** olarak degistirin
- Root dizininin **`frontend`** oldugunu kontrol edin
- Build komutunun **`yarn install && yarn build`** oldugunu kontrol edin

### Site acilmiyorsa:
- DNS degisikliklerinin yayilmasi 24 saate kadar surebilir
- Tarayici onbellegini temizleyin (Ctrl+Shift+Delete)
- Hostinger panelinden deploy loglarini kontrol edin

### Sayfa bulunamadi (404) hatasi:
React tek sayfa uygulamasi (SPA) oldugu icin, Hostinger'da **`.htaccess`** dosyasi gerekebilir.
GitHub reponuzdaki `frontend/public` klasorune asagidaki `.htaccess` dosyasini ekleyin:

```
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>
```

Bu dosya, tum sayfa isteklerini `index.html`'e yonlendirir ve React Router'in duzgun calismesini saglar.

---

## Google Tag Ekleme (Deploy Sonrasi)

Siteniz yayina aldiktan sonra Google Analytics ve Ads ID'lerinizi eklemeyi unutmayin:

1. GitHub'daki `frontend/public/index.html` dosyasini acin
2. `YOUR_GA_ID` yerine Google Analytics ID'nizi yazin (ornek: `G-ABC123XYZ`)
3. `YOUR_ADS_ID` yerine Google Ads ID'nizi yazin (ornek: `AW-987654321`)
4. Degisikligi commit edin - Hostinger otomatik deploy edecek

---

## Otomatik Guncelleme

GitHub'a her push yaptiginizda Hostinger otomatik olarak siteyi yeniden derleyip yayinlar.
Yani icerik degisikligi yaptiginizda:
1. Dosyayi GitHub'da duzenleyin
2. Commit yapin
3. Hostinger otomatik deploy eder (2-5 dk)
