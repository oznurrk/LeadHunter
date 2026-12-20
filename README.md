# LeadHunter AI

IVOSIS için dünya genelinde potansiyel B2B müşterileri bulan, analiz eden, rakipleri ayıklayan ve üç ayrı puanla (Product Fit, Purchase Intent, Data Confidence) kaynaklı olarak sunan yapay zekâ destekli firma keşif platformu.

> Durum: MVP geliştirme aşamasında. Güncel durum için `docs/14-PROJECT-STATUS.md`.

## Dokümanlar
`docs/` klasöründe: ürün brief'i, PRD, MVP kapsamı, mimari, veritabanı, API, AI motoru, puanlama, rakip analizi, güvenlik, test stratejisi, yol haritası, karar günlüğü ve proje durumu.

## Teknoloji
Next.js, React, TypeScript, Tailwind CSS, Mantine · ASP.NET Core Web API, EF Core, SQL Server · Hangfire / .NET Worker · Docker.

## Hızlı Başlangıç (hedef kurulum)
1. `.env.example` dosyasını `.env` olarak kopyalayın ve değerleri doldurun.
2. `docker compose up --build`
3. Web arayüzü: `http://localhost:3000`, API: `http://localhost:8080`.
4. Yönetici hesabını ilk kurulum betiğiyle oluşturun (bkz. aşama 4 çıktıları).

## Gerekli Dış Yapılandırma
| Servis | Gerekli mi | Yoksa ne olur |
|---|---|---|
| Web search API anahtarı | Evet | Araştırma "yapılandırma eksik" ile durur; sahte sonuç üretilmez |
| LLM API anahtarı | AI analizi için | AI aşaması atlanır, kural tabanlı puanlar çalışır |

## İlkeler
Bilinmeyen veri uydurulmaz · tahmini değer doğrulanmış gibi gösterilmez · kaynaksız veri tutulmaz · otomatik e-posta gönderimi yoktur · KVKK/GDPR ve site kullanım koşullarına uyulur.
