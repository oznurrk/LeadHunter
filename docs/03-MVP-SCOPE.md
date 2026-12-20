# 03 — MVP Kapsamı

## 1. MVP'ye Dahil
1. Giriş ve rol yönetimi.
2. Araştırma oluşturma, çalıştırma, iptal, durum ve sayaçlar.
3. En az **iki gerçek sağlayıcı adapter'ı**: bir web search API ve doğrudan firma sitesi analizi (HTTP + içerik çıkarma). Üçüncü olarak kamuya açık rehber/ticaret odası adapter'ı yapılandırma varsa.
4. Mükerrer tespiti ve firma havuzu.
5. AI zenginleştirme (sağlayıcıdan bağımsız LLM soyutlaması, cache, bütçe kontrolü).
6. Rakip veritabanı, sınıflandırma, hariç tutma, rakip müşteri ilişkisi.
7. Üç puanlama motoru.
8. Firma detay sayfası ve kaynak görüntüleme.
9. Zamanlanmış araştırma (Hangfire).
10. CSV/Excel export.
11. API maliyet izleme ve limitler.
12. Temel güvenlik ve entegrasyon testleri, README ve teknik dokümantasyon.

## 2. MVP Dışı
- Üçüncü taraf CRM entegrasyonu.
- Otomatik e-posta/outreach.
- Ücretli veri sağlayıcı abonelikleri (ancak adapter arayüzü hazır olur).
- Giriş gerektiren sitelerin taranması, yetkisiz LinkedIn scraping.
- Çok kiracılı (multi-tenant) yapı.
- Mobil uygulama.

## 3. Varsayımlar
| # | Varsayım | Etki |
|---|---|---|
| A1 | İlk kullanıcı grubu küçük (≤10 kişi), tek kiracı | Basit rol modeli yeterli |
| A2 | Gerçek arama için bir web search API anahtarı sağlanacak | Anahtar yoksa araştırma "yapılandırma eksik" ile durur, mock veri üretilmez |
| A3 | LLM sağlayıcısı yapılandırılabilir; varsayılan sağlayıcı kurulumda seçilir | AI anahtarı yoksa zenginleştirme atlanır, kural tabanlı puan çalışır |
| A4 | Raf sistemleri segmenti listede kalır, öncelik ayarı yönetici tarafından değiştirilebilir | 13-DECISION-LOG D-003 |
| A5 | Ülke/pazar tanımı veritabanında tutulur | Pazar eklemek koda dokunmaz |
| A6 | Gümrük/ithalat verisi için ücretsiz kamu kaynakları; ücretli sağlayıcı sonradan eklenir | Purchase Intent bu kaynaklardan sınırlı beslenir |

## 4. Aşama Çıktıları (özet)
| Aşama | Çıktı |
|---|---|
| 1–2 | Repo analizi, dokümanlar |
| 3–5 | Mimari, veritabanı şeması, backend ve frontend iskeleti |
| 6–7 | Sağlayıcı adapter'ları, keşif motoru |
| 8–10 | AI zenginleştirme, rakip tespiti, puanlama |
| 11–13 | Firma yönetimi, otomasyon, export |
| 14–15 | Güvenlik, test, Docker ve MVP kapanışı |

## 5. Tamamlanma
20 maddelik kriter listesi (master talimat, bölüm 16) karşılanmadan MVP tamamlanmış sayılmaz. İlerleme 14-PROJECT-STATUS.md içinde izlenir.
