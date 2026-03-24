# 🌐 Çoklu Domain Bağlama Rehberi

## 4 Domain, 1 Website

Aynı Emergent deployment'ına 4 farklı domain bağlayacağız:

1. ✅ **crocushamamspa.com** (zaten bağlı)
2. ⏳ **crocushamamspa.com** (yeni)
3. ⏳ **osmanlıhamamı.com** (yeni - Türkçe karakter)
4. ⏳ **crocushamamspa.com** (yeni)

Her domain adres çubuğunda kendi adını gösterecek!

---

## 📋 ADIM 1: Emergent'ta Domain'leri Ekleyin

### Deployment Sayfanıza Gidin

1. Emergent'ta deployed uygulamanızı açın
2. **"Settings"** veya **"Domains"** bölümünü bulun
3. "Link Domain" veya "Add Domain" butonunu arayın

### Her Domain İçin Tekrarlayın

**Domain 1: crocushamamspa.com**
1. "Add Domain" butonuna tıklayın
2. `crocushamamspa.com` yazın
3. "Link" veya "Add" tıklayın
4. Emergent size DNS kayıtları gösterecek

**Domain 2: osmanlıhamamı.com** (Türkçe)
1. Önce **Punycode**'a çevirmeniz gerekebilir
2. https://www.punycoder.com/ adresine gidin
3. `osmanlıhamamı.com` yazın → `xn--osmanlhamam-lgb.com` olacak
4. Emergent'ta Punycode versiyonunu kullanın

**Domain 3: crocushamamspa.com**
1. Aynı işlemi tekrarlayın

---

## 🔧 ADIM 2: DNS Ayarları (Her Domain İçin)

### Hostinger'da (veya domain sağlayıcınızda)

Her domain için aşağıdaki DNS kayıtlarını eklemeniz gerekecek:

#### A Record (Zorunlu)
```
Type: A
Name: @
Value: [Emergent'ın verdiği IP adresi]
TTL: 3600
```

#### CNAME Record (www için)
```
Type: CNAME
Name: www
Value: [Emergent deployment URL'niz]
TTL: 3600
```

---

## 📝 DETAYLI ADIMLAR (Her Domain İçin)

### crocushamamspa.com İçin:

1. **Hostinger'a Gidin:**
   - https://hpanel.hostinger.com/
   - Domains → crocushamamspa.com → Manage

2. **DNS Kayıtlarına Gidin:**
   - "DNS / Ad Sunucuları" → "DNS Kayıtları"

3. **Eski A Kayıtlarını Silin:**
   - Type: A, Name: @ olanları SİLİN

4. **Yeni A Kaydı Ekleyin:**
   - Type: **A**
   - Host: **@**
   - Points to: **[Emergent'ın verdiği IP]**
   - TTL: **3600**

5. **CNAME Kaydı Ekleyin:**
   - Type: **CNAME**
   - Host: **www**
   - Points to: **[deployment-url].emergent.host**
   - TTL: **3600**

6. **Save All Records**

### osmanlıhamamı.com İçin:

**ÖNEMLİ:** Türkçe karakterli domain!

1. **Punycode'a Çevirin:**
   - https://www.punycoder.com/
   - `osmanlıhamamı.com` → `xn--osmanlhamam-lgb.com`

2. **DNS Ayarları:**
   - Aynı A ve CNAME kayıtlarını ekleyin
   - Hostinger'da domain adı Türkçe görünebilir, sorun değil

3. **Emergent'ta:**
   - Domain eklerken Punycode versiyonunu kullanın: `xn--osmanlhamam-lgb.com`

### crocushamamspa.com İçin:

- crocushamamspa.com ile aynı adımları tekrarlayın

---

## ⏱️ ADIM 3: DNS Propagation (Bekleyin)

DNS değişikliklerinin yayılması **5 dakika - 48 saat** sürebilir.

### DNS Kontrolü:

https://dnschecker.org/ adresine gidin:
1. Domain'inizi yazın
2. "Search" tıklayın
3. Yeşil tik işaretleri görmeye başlayınca hazır!

---

## 🔒 ADIM 4: SSL Sertifikaları (Otomatik)

Emergent her domain için **otomatik SSL** sertifikası oluşturacak.

İlk ziyarette sertifika oluşturulur (1-2 dakika).

Artık tüm domainler **HTTPS** ile çalışacak! 🔐

---

## ✅ TEST EDİN

Her domain'i tarayıcıda açın:

1. **https://crocushamamspa.com** ✅
2. **https://crocushamamspa.com** ⏳
3. **https://osmanlıhamamı.com** (veya https://xn--osmanlhamam-lgb.com) ⏳
4. **https://crocushamamspa.com** ⏳

**Adres çubuğunda her domain kendi adresini göstermeli!**

Örnek:
- crocushamamspa.com'a girdiğinizde → Adres çubuğunda `crocushamamspa.com` kalır
- osmanlıhamamı.com'a girdiğinizde → Adres çubuğunda `osmanlıhamamı.com` kalır

**Redirect YOK, hepsi aynı içeriği kendi adresinden gösterir!**

---

## 📧 MAIL ADRESİ NASIL ALINIR?

### Seçenek 1: Hostinger Email (Önerilen)

Hostinger'da email hosting varsa:

1. **Hostinger'a Gidin:**
   - https://hpanel.hostinger.com/

2. **Email Bölümüne Gidin:**
   - "Email" → "Email Hesapları"

3. **Domain Seçin:**
   - Hangi domain için mail istiyorsanız seçin (örn: crocushamamspa.com)

4. **Yeni Email Oluşturun:**
   - Email: `randevu@crocushamamspa.com`
   - Şifre: Güçlü bir şifre
   - Storage: 5GB veya daha fazla
   - "Create" tıklayın

5. **Diğer Domainler İçin Tekrarlayın:**
   - `info@crocushamamspa.com`
   - `randevu@crocushamamspa.com`
   - vb.

### Email Okuma:

**Webmail:**
- https://webmail.hostinger.com/
- Email ve şifre ile giriş yapın

**Outlook/Gmail Uygulaması:**
```
IMAP Ayarları:
- Server: mail.hostingerdomain.com
- Port: 993
- SSL: Evet
- Username: randevu@crocushamamspa.com
- Password: [şifreniz]

SMTP Ayarları:
- Server: mail.hostingerdomain.com
- Port: 465
- SSL: Evet
```

---

### Seçenek 2: Google Workspace (Ücretli)

Profesyonel email istiyorsanız:

1. **Google Workspace:** https://workspace.google.com/
2. Domain'inizi bağlayın
3. Aylık $6/kullanıcı
4. Gmail arayüzü, Drive, Calendar dahil

---

### Seçenek 3: Cloudflare Email Routing (ÜCRETSİZ)

Email yönlendirme (forwarding):

1. **Cloudflare'e Gidin:** https://www.cloudflare.com/
2. Domain'inizi ekleyin
3. Email Routing aktif edin
4. `randevu@crocushamamspa.com` → kişisel gmailinize yönlendirin

**Avantaj:** Ücretsiz!
**Dezavantaj:** Sadece yönlendirme, o adresten mail gönderemezsiniz

---

## 📊 ÖZET

### Domain Bağlama:
```
1. Emergent → Add Domain
   ↓
2. DNS Kayıtları Ekle (A + CNAME)
   ↓
3. 5-48 saat bekle
   ↓
4. SSL otomatik oluşur
   ↓
5. Test et
```

### Email Alma:
```
1. Hostinger → Email Hesapları
   ↓
2. Yeni email oluştur
   ↓
3. Webmail veya Outlook'ta kullan
```

---

## 🆘 Sorun Giderme

### Domain Çalışmıyor
- DNS kayıtlarını kontrol edin
- 24 saat bekleyin
- Emergent'ta domain durumunu kontrol edin

### SSL Hatası
- İlk ziyarette 1-2 dakika bekleyin
- Tarayıcı önbelleğini temizleyin
- 15 dakika sonra tekrar deneyin

### Türkçe Domain Sorun Çıkarıyor
- Punycode versiyonunu kullanın
- Her yerde Punycode kullanın (DNS kayıtlarında)

---

## ✅ Kontrol Listesi

**Domain Bağlama:**
- [ ] Emergent'ta 4 domain eklendi
- [ ] Her domain için DNS kayıtları eklendi
- [ ] DNS propagation tamamlandı (dnschecker.org)
- [ ] SSL sertifikaları aktif
- [ ] Her domain kendi adresini gösteriyor

**Email:**
- [ ] Hostinger'da email hesapları oluşturuldu
- [ ] Webmail'e giriş yapıldı
- [ ] Outlook/Gmail uygulamasında test edildi

---

**Başarılar!** 🎉

Sorularınız olursa yardımcı olmaya hazırım!
