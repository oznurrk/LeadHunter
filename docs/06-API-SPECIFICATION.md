# 06 — API Spesifikasyonu (taslak)

Taban: `/api/v1`. JSON. Hatalar `application/problem+json`. Sayfalama: `?page=&pageSize=`. Tüm uçlar (giriş hariç) kimlik doğrulama ister.

## Kimlik
| Metod | Yol | Açıklama |
|---|---|---|
| POST | `/auth/login` | Giriş |
| POST | `/auth/logout` | Çıkış |
| GET | `/auth/me` | Oturum bilgisi |

## Araştırmalar
| Metod | Yol | Açıklama |
|---|---|---|
| POST | `/researches` | Yeni araştırma (pazar, ülke, şehir, segment, limitler) |
| GET | `/researches` | Liste |
| GET | `/researches/{id}` | Detay, durum, sayaçlar |
| POST | `/researches/{id}/run` | Çalıştır / yeniden çalıştır |
| POST | `/researches/{id}/cancel` | İptal |
| GET | `/researches/{id}/runs` | Çalıştırma geçmişi |

## Firmalar
| Metod | Yol | Açıklama |
|---|---|---|
| GET | `/companies` | Filtre: ülke, segment, durum, puan aralıkları, arama |
| GET | `/companies/{id}` | Detay, alanlar, kaynaklar, puanlar, rakip durumu |
| PATCH | `/companies/{id}` | Kullanıcı durumu, not, etiket |
| POST | `/companies/{id}/rescore` | Yeniden puanla |
| POST | `/companies/{id}/verify` | Doğrulama kontrollerini çalıştır |

## Rakipler
| Metod | Yol | Açıklama |
|---|---|---|
| GET/POST | `/competitors` | Liste / ekle |
| GET/PUT | `/competitors/{id}` | Detay / güncelle |
| POST | `/companies/{id}/competitor-assessment` | Manuel sınıf değişikliği (denetim kaydıyla) |
| POST | `/competitors/{id}/customer-research` | Rakip müşteri araştırması başlat |

## Ayarlar ve Yönetim
| Metod | Yol | Açıklama |
|---|---|---|
| GET/POST/PUT | `/segments`, `/markets` | Yönetim |
| GET/PUT | `/settings/scoring` | Ağırlıklar ve eşikler (sürümlenir) |
| GET/PUT | `/settings/providers` | Sağlayıcı etkinleştirme, durum (`Configured`/`NotConfigured`) |
| GET/POST/PUT | `/schedules` | Zamanlanmış araştırmalar |
| GET | `/usage` | Maliyet ve kullanım özeti (araştırma, sağlayıcı, tarih) |
| POST | `/exports/companies` | CSV/XLSX oluştur (filtre gövdede) |

## Kurallar
- Rol yetkileri: Temsilci salt okuma + not; Yönetici araştırma ve rakip yönetimi; Admin ayarlar, kullanıcılar, sağlayıcılar.
- Girdi doğrulaması sunucu tarafında; limit parametreleri azami değerle sınırlı.
- Export satırlarında formül enjeksiyonuna karşı (`=`, `+`, `-`, `@` ile başlayan hücreler) önek kaçışı.
