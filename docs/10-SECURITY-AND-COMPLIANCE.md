# 10 — Güvenlik ve Uyumluluk

## 1. Uygulama Güvenliği
- Kimlik doğrulama: güvenli parola hash'i, başarısız giriş kilitleme, çerez/JWT'de kısa ömür ve yenileme.
- Yetkilendirme: rol bazlı, her uçta sunucu tarafı kontrol.
- Girdi doğrulama, parametreli sorgular (EF Core), çıktı kodlama; CSRF ve CORS yalnızca bilinen kaynaklara.
- Hız sınırlama (giriş ve ağır uçlar).
- Güvenlik başlıkları (HSTS, CSP, X-Content-Type-Options).
- Export'ta CSV/XLSX formül enjeksiyonu önlemi.
- Bağımlılık taraması; kullanılmayan paket eklenmez.

## 2. Sırlar
API anahtarları ortam değişkeni veya sır yöneticisinde; repoda yok. `.env` git'e girmez. Loglarda anahtar ve parola maskelenir.

## 3. Crawler Güvenliği
SSRF engeli (özel IP, metadata adresleri, yönlendirme zincirinde yeniden doğrulama), boyut ve süre sınırları, içerik türü beyaz listesi, robots.txt uyumu.

## 4. Kişisel Veri (KVKK / GDPR)
| Konu | Uygulama |
|---|---|
| Veri minimizasyonu | Yalnızca iş amaçlı kurumsal e-posta, telefon, yetkili adı/unvanı |
| Hukuki dayanak | Meşru menfaat değerlendirmesi dokümante edilir (hukuk danışmanı onayı gerekir) |
| Saklama | Kişi verisi için saklama süresi; süresi dolan kayıt silinir/anonimleştirilir |
| Haklar | İlgili kişi silme/erişim talebi için arama ve silme işlevi |
| Aktarım | Başka ülkelere LLM/arama sağlayıcısına gönderilen veri minimize edilir |
| Pazarlama | Otomatik e-posta gönderimi yoktur; iletişim kararı insandadır |

> Bu doküman hukuki görüş değildir. Avrupa ve Türkiye'de B2B kişi verisi işleme ve soğuk iletişim kuralları farklıdır; canlıya almadan önce hukuk danışmanıyla gözden geçirin.

## 5. Veri Kaynağı Uyumu
Sağlayıcı lisans koşulları ve site kullanım koşulları sağlayıcı bazında not edilir; izin vermeyen kaynak devre dışı bırakılır. Yetkisiz LinkedIn scraping, giriş duvarı veya erişim kontrolü aşma yapılmaz.

## 6. Denetim
Rakip sınıf değişikliği, ayar değişikliği, export, kullanıcı yönetimi ve silme işlemleri `AuditLogs`'a yazılır.

## 7. Geri Dönüşü Olmayan İşlemler
Production veri silme, yıkıcı migration, ücretli abonelik başlatma ve gerçek kişilere gönderim kullanıcı onayı olmadan yapılmaz.
