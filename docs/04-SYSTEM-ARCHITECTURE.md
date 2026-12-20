# 04 — Sistem Mimarisi

## 1. Bileşenler
```
[Next.js UI] --HTTPS--> [ASP.NET Core Web API] --EF Core--> [SQL Server]
                               |                                  ^
                               +--> [Hangfire (SQL Server storage)]|
                                          |                        |
                               [.NET Worker: araştırma işleri] ----+
                                          |
              +---------------------------+-----------------------------+
              |                           |                             |
     ISearchProvider[]            ISiteAnalyzer                  ILlmClient
  (web search, rehber,        (HTTP fetch + içerik çıkarma)   (yapılandırılabilir sağlayıcı)
   ticaret odası...)
```
Repo yapısı (öneri; mevcut repo varsa önce ona uyum sağlanır):
```
/src/LeadHunter.Api        ASP.NET Core Web API
/src/LeadHunter.Core       Domain, servisler, puanlama, arayüzler
/src/LeadHunter.Infra      EF Core, sağlayıcı adapter'ları, LLM istemcileri
/src/LeadHunter.Worker     Hangfire sunucusu / worker
/tests/*                   Unit + integration testleri
/web                       Next.js uygulaması
/docs                      Bu dokümanlar
```

## 2. Katmanlar
- **Core:** iş kuralları (puanlama, rakip sınıflandırma, mükerrer tespiti). Dış bağımlılık yok, birim testlenebilir.
- **Infra:** EF Core, HTTP istemcileri, sağlayıcı ve LLM adapter'ları.
- **Api:** kimlik doğrulama, doğrulama (validation), DTO eşleme, hata biçimi (ProblemDetails).
- **Worker:** uzun süren araştırma işleri; API'den ayrı çalışabilir.

## 3. Sağlayıcı Soyutlamaları
| Arayüz | Sorumluluk |
|---|---|
| `ISearchProvider` | Sorgudan aday sonuç listesi döndürür; kendi limit ve maliyet bilgisini raporlar |
| `ISiteAnalyzer` | Firma sitesini robots.txt'ye uyarak çeker, metni çıkarır |
| `ILlmClient` | Yapılandırılabilir LLM; yapılandırılmış (JSON) çıktı, token/maliyet raporu |
| `IVerificationCheck` | Tek bir doğrulama kontrolü (alan adı, e-posta biçimi, telefon vb.) |

Her adapter `ProviderConfig` tablosundan etkinleştirilir. Yapılandırması eksik adapter `NotConfigured` durumunda raporlanır; araştırma diğer sağlayıcılarla sürer, hiçbiri yoksa "yapılandırma eksik" ile durur.

## 4. Araştırma Akışı
1. API araştırmayı kaydeder ve Hangfire'a kuyruklar.
2. Worker, pazar/ülke/şehir/segment'ten arama sorguları üretir.
3. Sağlayıcılardan adaylar toplanır, normalize edilir, mükerrer elenir.
4. Ucuz filtre: alan adı geçerli mi, site erişilebilir mi, belirgin ilgisiz sektör mü.
5. Site analizi ve çıkarım.
6. Rakip kontrolü, ardından AI zenginleştirme (yalnızca geçen adaylara).
7. Puanlama, kayıt, sayaç güncelleme.
8. Bütçe, süre veya sonuç limiti dolunca iş düzgünce "Kısmi/Tamamlandı" ile kapanır.

## 5. Dayanıklılık
- Sağlayıcı çağrılarında zaman aşımı, üstel geri çekilmeli yeniden deneme (azami deneme sayısı sabit) ve devre kesici.
- İşler idempotenttir; yeniden çalışan iş aynı firmayı ikinci kez kaydetmez.
- Sonsuz döngü koruması: her işte azami süre, sorgu sayısı, deneme ve sonuç limiti.

## 6. Dağıtım
Docker Compose: `web`, `api`, `worker`, `sqlserver`. Ortam bazlı yapılandırma (`appsettings.{Env}.json` + ortam değişkenleri). Sırlar kaynak koda yazılmaz (`.env.example` yalnızca anahtar adlarını içerir).
