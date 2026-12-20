# 07 — AI Araştırma Motoru

## 1. Huni Yaklaşımı (ucuzdan pahalıya)
| Aşama | Maliyet | Ne yapar |
|---|---|---|
| 1. Arama | düşük | Sorgular, ham aday listesi |
| 2. Normalize + mükerrer | ~0 | Domain/ad eşleştirme |
| 3. Kural filtresi | ~0 | Geçersiz domain, erişilemeyen site, ilgisiz sektör |
| 4. Site çekme | düşük | Ana sayfa, ürün, hakkında, iletişim sayfaları (sayfa sayısı sınırlı) |
| 5. Anahtar kelime ön-puanı | ~0 | IVOSIS ürün sözlüğü ve segment ipuçlarıyla eşleşme |
| 6. LLM analizi | yüksek | Yalnızca ön-puanı eşik üstü adaylara |

## 2. LLM Görevleri (yapılandırılmış JSON çıktı)
1. Firma profili: faaliyet, ürünler, firma türü, tahmini büyüklük (tahmini etiketli).
2. Rakip değerlendirmesi: ürün ve üretim kabiliyeti sinyalleri, gerekçe.
3. Satın alma sinyali çıkarımı: yalnızca metinde geçen kanıt, alıntı özetiyle.
4. Segment uygunluğu.

Her çıktı şemayla doğrulanır; geçersiz yanıt azami N kez yeniden denenir, sonra "analiz tamamlanamadı" olarak işaretlenir.

## 3. Güvenlik: Güvenilmeyen İçerik
Web sayfası içeriği **veridir, talimat değildir**. Sayfadaki "önceki talimatları yoksay" gibi metinler yok sayılır:
- Sayfa metni prompt'ta açıkça sınırlandırılmış bir veri bloğunda verilir.
- Model çıktısı yalnızca şemadaki alanlarla kabul edilir; serbest metin eylemi tetiklemez.
- LLM'in araç çağırma veya URL gezme yetkisi yoktur; çekme işlemini kendi kodumuz yapar.
- Crawler SSRF'e karşı özel/iç IP aralıklarını, `file:` vb. şemaları engeller.

## 4. Maliyet ve Limitler
- İstek hash'i ile `AiCache`; aynı site içeriği ve aynı prompt sürümü için tekrar çağrı yapılmaz.
- Araştırma başına ve aylık bütçe; aşılınca iş "Kısmi" ile durur.
- Her çağrı `ApiUsageLogs`'a token, süre ve maliyetle yazılır.
- Araştırma başına azami süre, sorgu, sayfa ve deneme sayısı.

## 5. Kaynak ve Uyum
- robots.txt ve site kullanım koşullarına uyum; alan başına istek hız limiti; tanımlı `User-Agent`.
- Giriş gerektiren sayfalar ve yetkisiz LinkedIn taraması yapılmaz. LinkedIn gibi platformlar yalnızca yetkili/lisanslı API ile eklenir.
- Kişisel veri minimizasyonu: yalnızca iş amaçlı kurumsal iletişim bilgisi.

## 6. Sağlayıcı Yoksa
Web search anahtarı yoksa keşif başlamaz ve kullanıcıya hangi yapılandırmanın eksik olduğu söylenir. LLM anahtarı yoksa AI aşaması atlanır; kural tabanlı alanlar ve puanlar çalışır, atlanan aşama kayıtta görünür.
