# 12 — Geliştirme Yol Haritası

Her aşamanın sonunda: build, testler, hata düzeltme, doküman güncelleme, `14-PROJECT-STATUS.md` güncelleme.

| Aşama | İçerik | Çıkış kriteri |
|---|---|---|
| 1 | Repo analizi | Mevcut teknoloji ve yapı özeti, çakışma yok veya karar günlüğünde |
| 2 | Ürün dokümanları | Tüm dokümanlar tutarlı |
| 3 | Mimari ve veritabanı | Şema migration'ı çalışır |
| 4 | Backend temeli | Kimlik, rol, CRUD, sağlık ucu; testler geçer |
| 5 | Frontend temeli | Giriş, düzen, araştırma ve firma ekranları iskeleti gerçek API'ye bağlı |
| 6 | Sağlayıcı entegrasyonu | ≥1 gerçek arama sağlayıcısı, hata/limit yönetimi |
| 7 | Keşif motoru | Uçtan uca keşif, mükerrer engeli, sayaçlar |
| 8 | AI zenginleştirme | Site analizi, şemalı LLM çıktısı, cache, bütçe |
| 9 | Rakip tespiti | Sınıflandırma, hariç tutma, rakip müşteri ilişkisi |
| 10 | Puanlama | Üç puan, gerekçe kaydı |
| 11 | Firma yönetimi | Havuz, detay, not/durum |
| 12 | Zamanlanmış otomasyon | Hangfire işleri, limitler |
| 13 | Raporlama ve export | CSV/XLSX, maliyet ekranı |
| 14 | Güvenlik ve test | Güvenlik paketi, kapsam hedefleri |
| 15 | Dağıtım ve MVP kapanışı | Docker Compose ile temiz kurulum, 20 kriter |

## Dışarıdan Gerekenler (bloklayıcı olmayanlar paralel ilerler)
- Web search API anahtarı (aşama 6)
- LLM API anahtarı (aşama 8)
- IVOSIS teyitleri: raf segmenti, referans logoların anlamı, rakip çekirdek listesi
- Hukuk gözden geçirmesi (aşama 14–15, canlıya almadan önce)
