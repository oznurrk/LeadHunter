# 08 — Lead Scoring

Üç puan **bağımsız** hesaplanır, saklanır ve gösterilir. Hiçbir ekranda tek bir toplam puana indirgenmez. Sıralama için kullanıcı hangi puana göre sıralayacağını seçer.

## 1. Product Fit Score (0–100)
IVOSIS ürünleriyle ticari uyum.

| Bileşen | Ağırlık | Ölçüt örnekleri |
|---|---|---|
| Ürün uyumu | 30 | Ürün/hizmetlerinde profil, raf, GES yapı, sera, çatı kullanımı; IVOSIS ürün sözlüğüyle eşleşme |
| Sektör uyumu | 20 | Segment tablosu ve segment öncelik katsayısı |
| Firma profili | 15 | Firma türü (üretici, distribütör, EPC, yüklenici) ve faaliyet netliği |
| Pazar uyumu | 10 | Ülke/pazar önceliği, lojistik erişilebilirlik |
| Firma büyüklüğü | 10 | Çalışan/ciro bandı (bilinmiyorsa nötr puan değil, **düşük güvenle** işaretlenir) |
| Ticari faaliyet kanıtları | 10 | Aktif site, proje/referans, güncel içerik |
| Veri kalitesi | 5 | Alanların doluluk oranı |

Ağırlıklar ayarlardan değiştirilebilir; toplamı 100 olmalıdır.

## 2. Purchase Intent Score (0–100)
Firmanın **dışarıdan** satın alma ihtimalini kanıtla ölçer. Ürün kullanım potansiyeli bu puana katkı vermez.

| Kanıt türü | Azami katkı |
|---|---|
| Açık satın alma ilanı / RFQ | 30 |
| Tedarikçi arayışı duyurusu | 25 |
| İhale veya proje dokümanında malzeme şartnamesi | 20 |
| Doğrulanmış ithalat/satın alma verisi | 15 |
| Kamuya açık tedarikçi listesi veya dış kaynak beyanı | 10 |

**Kurallar**
- Kanıt yoksa puan **0–10** bandında kalır; üst sınır 10'dur.
- Kanıt yaşı arttıkça katkı azalır (ör. 12 aydan eski kanıt %50, 24 aydan eski %25).
- Her kanıt için kaynak URL, tarih ve alıntı özeti saklanır.
- Firmanın kendi profil/rulo-form hattı olduğunu gösteren kanıt **olumsuz sinyaldir**; puandan düşer ve gerekçede belirtilir.
- Rakip müşterisi olmak tek başına Purchase Intent kanıtı sayılmaz (yalnızca "ilişki" kaydıdır).
- AI çıkarımı, belgelenmiş kanıt yerine geçmez; "AI tahmini" etiketiyle ayrı tutulur ve puana azami 5 katkı verir.

## 3. Data Confidence Score (0–100)
| Bileşen | Ağırlık |
|---|---|
| Resmî kaynak (sicil, oda, kamu) | 30 |
| Birden fazla bağımsız kaynakla doğrulama | 25 |
| Kaynak güncelliği | 20 |
| Web sitesi ve firma bilgileri tutarlılığı | 15 |
| İletişim bilgisi doğrulama durumu | 10 |

Güven puanı alan bazında da tutulur (ör. e-posta: doğrulandı / doğrulanmadı / tahmini).

## 4. Durum Etiketleri
Her alan: `Doğrulanmış` · `Tek kaynak` · `Tahmini` · `Bilinmiyor`. Tahmini değer arayüzde farklı görünür ve export'ta ayrı sütunda belirtilir.

## 5. Gerekçe Kaydı
Her puan, bileşen kırılımı, kullanılan kanıtlar ve ağırlık sürümü ile `ScoreBreakdown` olarak saklanır. Ağırlıklar değişince eski puanlar yeniden hesaplanabilir; sürüm numarası tutulur.

## 6. Test Senaryoları
1. Kanıtsız firma Purchase Intent > 10 alamaz.
2. Ağırlık toplamı ≠ 100 ise ayar reddedilir.
3. Bilinmeyen çalışan sayısı Product Fit'te "tahmini" olarak işaretlenir, doğrulanmış sayılmaz.
4. Kendi profil hattı olduğunu gösteren kanıt Purchase Intent'i düşürür.
5. Üç puan API ve arayüzde ayrı alanlardır.
