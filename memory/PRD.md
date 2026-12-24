# Crocus Hamam Spa - Website PRD

## Problem Statement
Crocus Hamam Spa isletmesi icin profesyonel, SEO-optimize, Turkce bir web sitesi.

## Domain
- Primary: crocushamamspa.com
- Email: randevu@crocushamamspa.com

## Tech Stack
- Frontend: React + TailwindCSS (static site)
- Backend: None (unused FastAPI template)
- Content: All in /app/frontend/src/mock/data.js

## Completed Features
- Home, Services, Gallery, Contact pages
- Hero video slider (6 videos)
- Interactive service modals with video
- 28+ SEO vanity URL routes for Google Ads
- Custom favicon
- Google Tag (Analytics + Ads) placeholders in index.html
- Structured Data (Schema.org HealthAndBeautyBusiness)
- Sitemap.xml, robots.txt, canonical URLs
- Domain updated: all refs now crocushamamspa.com (2026-03-24)
- Google Tag optimized: single gtag.js load for both Analytics & Ads (2026-03-24)
- All markdown guides updated with new domain (2026-03-24)

## Pending / Backlog
- P1: Build dosyalarinin indirilmesi icin cozum
- P2: Root domain DNS sorunu (harici, kullanici tarafindan cozulmeli)
- P3: Blog sayfasi (kullanici henuz karar vermedi)

## Key Files
- /app/frontend/src/mock/data.js - All content
- /app/frontend/src/App.js - Router + SEO routes
- /app/frontend/public/index.html - SEO meta + Google Tag
- /app/frontend/public/sitemap.xml
- /app/frontend/public/robots.txt

## 2026-12 Güncelleme
- Ana sayfa paketleri: ELİT PAKET kaldırıldı; TAŞ MASAJI (popüler) ve AROMATERAPİ MASAJI eklendi (frontend/src/mock/data.js)

## 2026-12 Paket güncellemesi
- ELİT PAKET kaldırıldı; TAŞ MASAJI ve AROMATERAPİ MASAJI eklendi (50 dk).
- "Popüler" rozeti: Taş Masajı, Aromaterapi Masajı, Mix Paket.
- Kaynak: frontend/src/mock/data.js (packages)

## 2026-12 Hizmetler güncellemesi
- "Profesyonel Masaj" kaldırıldı; "Taş Masajı" ve "Aromaterapi Masajı" eklendi (services, mock/data.js).
- Videolar: frontend/public/videos/tas-masaji.mp4, aroma-masaji.mp4 (YZ görsellerinden ffmpeg ile 16 sn, sessiz). Hostinger yayınında public/videos klasörü de yüklenmeli.

## 2026-12 Paket süreleri
- Paket maddelerinden dakika bilgileri kaldırıldı; her pakete "Hizmetlerimiz yaklaşık 2 saat sürmektedir" maddesi eklendi.
