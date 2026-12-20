# 09 — Rakip Analizi ve Hariç Tutma

## 1. Tanım
**Doğrudan rakip:** IVOSIS ile aynı ürünleri (soğuk şekillendirilmiş çelik profiller, kablo kanalı, yürüme yolu, GES çatı/arazi montaj yapıları, çelik konstrüksiyon) üreten ve aynı müşteri tabanına satış yapan firma.

Aynı ürünü **kullanan** firma rakip değildir; aynı ürünü **üreten** firma rakiptir. Özellikle GES alanında: EPC/proje firmaları müşteri adayı, GES montaj yapısı üreticileri rakip adayıdır.

## 2. Sınıflandırma
| Sınıf | Anlamı | Havuzdaki durumu |
|---|---|---|
| Doğrulanmış Rakip | Ürün ve üretim kabiliyeti kanıtlı | Havuzdan çıkarılır, rakip veritabanına alınır |
| Olası Rakip | Güçlü sinyal var, kanıt eksik | Havuzda kalır, "inceleme gerekli" bayrağıyla |
| Belirsiz | Yetersiz bilgi | Havuzda kalır |
| Rakip Değil | Üretim kabiliyeti yok veya farklı ürün | Havuzda kalır |

**Belirsiz veya olası firmalar otomatik olarak kesin rakip ilan edilmez.** Geçiş için ya eşik üstü kanıt ya da kullanıcı onayı gerekir.

## 3. Rakip Skoru (0–1)
| Sinyal | Ağırlık |
|---|---|
| Ürün listesinde IVOSIS ürün sözlüğüyle örtüşme | 0.35 |
| Üretim kabiliyeti (rulo-form hattı, CNC, tesis bilgisi) | 0.30 |
| Aynı pazar ve müşteri segmenti | 0.15 |
| Katalog/teknik doküman benzerliği | 0.10 |
| Satış kanalı (üretici mi, bayi mi) | 0.10 |

Eşikler yapılandırılabilir. Örnek varsayılan: ≥0.75 Doğrulanmış adayı (AI gerekçesi + kanıt şart), 0.50–0.75 Olası, 0.25–0.50 Belirsiz, <0.25 Rakip Değil.

## 4. İş Akışı
1. Rakip veritabanı oluşturulur (elle girilen çekirdek liste + keşifte bulunanlar).
2. Her rakibin ürünleri ve kabiliyeti kamuya açık kaynaklardan çıkarılır, kaynakla saklanır.
3. Yeni aday için rakip skoru hesaplanır.
4. Sınıf atanır; kanıt ve gerekçe kaydedilir.
5. Doğrulanmış rakip havuzdan çıkarılır; kayıt silinmez, `Excluded` durumuyla ve gerekçeyle tutulur.
6. Kullanıcı sınıflandırmayı değiştirebilir; değişiklik denetim kaydına yazılır.

## 5. Rakip Müşteri Araştırması
- Yalnızca **kamuya açık ve kullanımına izin verilen** kaynaklar: rakibin kendi sitesindeki referans/proje sayfaları, basın bültenleri, ihale sonuçları, sektör haberleri.
- Bulunan firmalar `CompetitorCustomer` ilişkisiyle ayrı bir araştırma kuyruğuna alınır.
- Bu ilişki **satın alma ihtiyacı kanıtı değildir**; Purchase Intent'e katkı vermez, yalnızca keşif ipucudur.
- Gizli, sızdırılmış veya erişim kontrolü arkasındaki müşteri listeleri kullanılmaz.
- Rakip müşterisi olarak bulunan firma da rakip kontrolünden geçer.

## 6. Veri Modeli (özet)
`Competitor`, `CompetitorProduct`, `CompanyCompetitorAssessment` (sınıf, skor, gerekçe, kanıt, tarih), `CompetitorCustomerLink` (rakip, firma, kaynak URL, tarih).

## 7. Test Senaryoları
1. Doğrulanmış rakip havuz listesinde görünmez, ama "Elenenler" raporunda gerekçesiyle görünür.
2. Belirsiz firma otomatik elenmez.
3. GES EPC firması müşteri adayı kalır; GES montaj yapısı üreticisi rakip adayı olur.
4. Rakip müşterisi kaydı Purchase Intent'i değiştirmez.
5. Manuel sınıf değişikliği denetim kaydı üretir.
