# 11 — Test Stratejisi

## 1. Katmanlar
| Katman | Araçlar (öneri) | Kapsam |
|---|---|---|
| Birim | xUnit | Puanlama, mükerrer tespiti, rakip sınıflandırma, bütçe kontrolü |
| Entegrasyon | xUnit + Testcontainers (SQL Server), WebApplicationFactory | API uçları, EF Core, kuyruk |
| Sağlayıcı | Kayıtlı HTTP yanıtlarıyla adapter testleri | Ayrıştırma ve hata durumları |
| Canlı duman testi | Gerçek anahtar varsa, elle/işaretli | Gerçek sağlayıcı bağlantısı (CI'da varsayılan kapalı) |
| Arayüz | Playwright | Giriş, araştırma oluşturma, firma detayı, export |
| Güvenlik | Birim/entegrasyon | Yetki, SSRF, formül enjeksiyonu, rate limit |

Kayıtlı yanıtlar yalnızca test altyapısında kullanılır; uygulamada gerçek sonuç gibi **gösterilmez**.

## 2. Tamamlanma Kriterleri ↔ Test
| # | Kriter | Test |
|---|---|---|
| 1 | Uygulama açılır | Duman testi, Docker Compose sağlık kontrolü |
| 2 | Giriş | Entegrasyon + UI |
| 3–4 | Araştırma oluşturma, ülke/sektör seçimi | API + UI |
| 5 | Gerçek sağlayıcıdan aday | Canlı duman testi (anahtar gerekir) |
| 6 | Site analizi | Adapter testi + canlı duman |
| 7 | Veritabanına kayıt | Entegrasyon |
| 8 | Mükerrer engeli | Birim + entegrasyon (aynı domain, farklı yazım) |
| 9 | Rakip ayıklama | Birim senaryoları (09 dokümanı) |
| 10 | Rakip müşteri araştırması | Entegrasyon |
| 11–13 | Üç puan | Birim (08 dokümanı) |
| 14 | Kaynak görüntüleme | UI + API |
| 15 | Firma detay | UI |
| 16 | Zamanlanmış araştırma | Hangfire entegrasyon testi |
| 17 | CSV/Excel | Entegrasyon + formül kaçışı |
| 18 | Maliyet izleme | Birim + entegrasyon |
| 19 | Güvenlik/entegrasyon | Güvenlik paketi |
| 20 | Dokümantasyon | Kontrol listesi, README'den temiz kurulum denemesi |

## 3. Kurallar
- Build ve testler her aşama sonunda çalışır; başarısız test varken aşama tamamlanmış sayılmaz.
- Canlı testler maliyet limitiyle çalışır.
- Hata düzeltmede önce hatayı yakalayan test yazılır.
