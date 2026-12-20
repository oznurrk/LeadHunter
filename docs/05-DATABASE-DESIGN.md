# 05 — Veritabanı Tasarımı (SQL Server)

Tüm tablolarda: `Id`, `CreatedAt`, `UpdatedAt`; gerektiğinde `RowVersion` (eşzamanlılık).

## 1. Çekirdek Tablolar
| Tablo | Önemli alanlar |
|---|---|
| `Users`, `Roles`, `UserRoles` | e-posta, parola hash, kilit durumu |
| `Markets` | ad (Türkiye, Avrupa...), ülke kodları |
| `Segments` | ad, öncelik, aktif, anahtar kelimeler, ürün eşleştirme ipuçları |
| `Researches` | ad, pazar, ülke, şehir, segment, aday limiti, süre/bütçe limiti, durum, oluşturan |
| `ResearchRuns` | araştırma, başlangıç/bitiş, durum, hata, tetikleyici (manuel/zamanlı) |
| `ResearchCounters` | run bazında: bulunan, elenen, mükerrer, tamamlanmayan, doğrulanmış |
| `Companies` | ad, normalize ad, ülke, şehir, adres, web sitesi, **normalize domain (unique index)**, firma türü, durum |
| `CompanySegments` | firma ↔ segment |
| `CompanyFields` | firma, alan adı, değer, **durum** (Doğrulanmış/Tek kaynak/Tahmini/Bilinmiyor), güven, doğrulama tarihi |
| `Sources` | URL, sağlayıcı, çekilme tarihi, içerik özeti/hash |
| `CompanyFieldSources` | alan ↔ kaynak |
| `CompanyContacts` | kurumsal e-posta, telefon, kişi adı/unvanı, doğrulama durumu, saklama süresi |
| `PurchaseSignals` | firma, tür, kaynak, tarih, özet, ağırlık, olumsuz mu |
| `ScoreBreakdowns` | firma, puan türü, değer, bileşen kırılımı (JSON), ağırlık sürümü |
| `Companies.ProductFit/PurchaseIntent/DataConfidence` | son hesaplanan üç puan (ayrı sütunlar) |

## 2. Rakip Tabloları
`Competitors`, `CompetitorProducts`, `CompanyCompetitorAssessments` (sınıf, skor, gerekçe, kanıt, değerlendiren: sistem/kullanıcı), `CompetitorCustomerLinks` (rakip, firma, kaynak, tarih).

## 3. Operasyon Tabloları
| Tablo | Amaç |
|---|---|
| `ProviderConfigs` | sağlayıcı, etkin mi, limitler (anahtarın kendisi DB'de değil) |
| `ApiUsageLogs` | sağlayıcı, işlem, token, süre, maliyet, araştırma/run bağı |
| `AiCache` | istek hash'i, yanıt, model, oluşturma ve geçerlilik tarihi |
| `ScheduledResearches` | cron ifadesi, şablon araştırma, aktif mi, son çalışma |
| `Exports` | kim, ne zaman, filtre, satır sayısı |
| `AuditLogs` | kullanıcı, eylem, varlık, öncesi/sonrası |
| `Settings` | puan ağırlıkları (sürümlü), eşikler, limitler |

## 3. Mükerrer Tespiti (indeks ve kurallar)
1. Normalize domain (www, protokol, sondaki eğik çizgi temizlenir) → unique.
2. Domain yoksa: normalize firma adı (hukuki ek ve noktalama temizlenmiş) + ülke.
3. Yedek: telefon veya vergi/sicil numarası eşleşmesi.
Eşleşme kesin değilse mükerrer sayılmaz, "olası mükerrer" bayrağıyla işaretlenir.

## 4. Kurallar
- Rakip olarak elenen firma silinmez; `Companies.Status = Excluded` ve gerekçesi saklanır.
- Kişisel veri alanları (yetkili kişi vb.) için saklama süresi ve silme desteği.
- Migration'lar EF Core ile; production'da otomatik yıkıcı migration çalıştırılmaz.
