# 02 — Product Requirements Document (PRD)

Öncelik: **M** = MVP zorunlu, **S** = MVP sonrası.

## 1. Kimlik ve Erişim
| ID | Gereksinim | Ö |
|---|---|---|
| FR-AUTH-1 | Kullanıcı e-posta/şifre ile giriş yapar; roller: Admin, Yönetici, Temsilci | M |
| FR-AUTH-2 | Parolalar hash'lenir; oturum süresi ve kilitleme politikası vardır | M |

## 2. Yeni Firma Araştırması ve Yönetimi
| ID | Gereksinim | Ö |
|---|---|---|
| FR-RES-1 | Pazar (Türkiye, Avrupa, Amerika, Orta Doğu, Asya, Dünya), ülke, şehir ve segment seçilerek araştırma oluşturulur | M |
| FR-RES-2 | Aday limiti (varsayılan 100), maksimum süre, deneme ve bütçe limiti araştırma başına ayarlanır | M |
| FR-RES-3 | Araştırma durumları: Bekliyor, Çalışıyor, Tamamlandı, Kısmi, Başarısız, İptal | M |
| FR-RES-4 | Sayaçlar ayrı raporlanır: bulunan, elenen, mükerrer, araştırması tamamlanmayan, doğrulanmış | M |
| FR-RES-5 | Araştırma iptal edilebilir ve yeniden çalıştırılabilir | M |

## 3. Keşif Motoru
| ID | Gereksinim | Ö |
|---|---|---|
| FR-DISC-1 | Her veri sağlayıcı bağımsız adapter'dır; biri düşerse diğerleri sürer | M |
| FR-DISC-2 | Web search API, kamuya açık firma siteleri, firma rehberleri, ticaret odaları kaynak olarak desteklenir | M |
| FR-DISC-3 | Sağlayıcı yapılandırılmamışsa sahte sonuç üretilmez; kullanıcıya eksik yapılandırma bildirilir | M |
| FR-DISC-4 | Mükerrer tespiti: normalize domain, normalize firma adı + ülke, telefon ve vergi/sicil numarası | M |
| FR-DISC-5 | Önce ucuz filtreleme, sonra AI analizi (yalnızca uygun adaylara) | M |
| FR-DISC-6 | robots.txt ve site kullanım koşullarına uyum; istek hız limiti | M |

## 4. Firma Havuzu ve Detay
| ID | Gereksinim | Ö |
|---|---|---|
| FR-CO-1 | Firma listesi: filtre (ülke, segment, puan aralıkları, durum), sıralama, arama | M |
| FR-CO-2 | Detay sayfası: profil, ürünler, üç puan ve gerekçeleri, kaynaklar, rakip durumu, satın alma sinyalleri | M |
| FR-CO-3 | Her alan için kaynak URL, güvenilirlik durumu ve doğrulama tarihi görüntülenir | M |
| FR-CO-4 | Kullanıcı etiket, not ve durum (Yeni, İncelendi, Uygun, Uygun değil) ekler | M |

## 5. Rakip Yönetimi
| ID | Gereksinim | Ö |
|---|---|---|
| FR-COMP-1 | Rakip veritabanı; ürün ve üretim kabiliyeti karşılaştırması | M |
| FR-COMP-2 | Sınıflar: Doğrulanmış Rakip, Olası Rakip, Belirsiz, Rakip Değil; belirsiz firma otomatik kesin rakip olmaz | M |
| FR-COMP-3 | Doğrulanmış rakipler müşteri havuzundan çıkarılır, kayıt ve gerekçe saklanır | M |
| FR-COMP-4 | Rakibin kamuya açık referans/proje müşterileri "rakip müşterisi" ilişkisiyle ayrı araştırılır | M |
| FR-COMP-5 | Kullanıcı sınıflandırmayı manuel değiştirebilir (denetim kaydıyla) | M |

## 6. Puanlama
| ID | Gereksinim | Ö |
|---|---|---|
| FR-SC-1 | Product Fit, Purchase Intent, Data Confidence ayrı hesaplanır ve ayrı gösterilir (bkz. 08) | M |
| FR-SC-2 | Ağırlıklar ve eşikler yapılandırılabilir | M |
| FR-SC-3 | Her puan için gerekçe ve kanıt listesi saklanır | M |

## 7. Doğrulama, Otomasyon, Export, Maliyet
| ID | Gereksinim | Ö |
|---|---|---|
| FR-VER-1 | Web sitesi erişimi, e-posta alan adı uyumu, telefon biçimi gibi kontroller; sonuç durumu kaydedilir | M |
| FR-AUTO-1 | Zamanlanmış araştırmalar (günlük/haftalık); her işte süre, deneme ve sonuç limiti | M |
| FR-EXP-1 | Excel ve CSV export; filtrelenmiş görünüm dışa aktarılır; kaynak ve puan sütunları dahil | M |
| FR-COST-1 | Her API/AI çağrısının token, süre ve maliyeti loglanır; araştırma ve aylık bütçe limiti uygulanır | M |
| FR-COST-2 | AI çağrıları cache'lenir | M |
| FR-SET-1 | Sistem ayarları: sağlayıcılar, segmentler, puan ağırlıkları, limitler | M |

## 8. Fonksiyonel Olmayan Gereksinimler
- **Güvenlik:** gizli anahtarlar ortam değişkeninde; OWASP Top 10 kontrolleri; denetim kaydı.
- **Uyumluluk:** kişisel veri minimizasyonu, saklama süresi, silme talebi desteği (KVKK/GDPR).
- **Dayanıklılık:** sağlayıcı hatalarında yeniden deneme (üstel geri çekilme) ve devre kesici.
- **Gözlemlenebilirlik:** yapılandırılmış log, iş durumu izleme.
- **Dağıtım:** Docker, ortam bazlı konfigürasyon.

## 9. Kabul Kriterleri
Projenin tamamlanma ölçütleri 20 maddedir; her madde 11-TEST-STRATEGY dokümanında en az bir test senaryosuna bağlanır.
