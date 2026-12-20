# 01 — Product Brief: LeadHunter AI

## 1. Amaç
LeadHunter AI, IVOSIS için dünya genelinde potansiyel B2B müşterileri bulan, analiz eden, ticari uygunluğunu kanıtlarla değerlendiren ve kaynaklarıyla birlikte satış ekibine sunan yapay zekâ destekli bir firma keşif platformudur.

## 2. IVOSIS Profili (kaynak: ivosis.com, erişim: 2026-12-20)
| Konu | Bilgi |
|---|---|
| Grup yapısı | İVOSİS Grup; İVOSİS Enerji ve İVOSİS Çelik; İVOSİS GmbH logosu mevcut (tüzel kişilik detayı doğrulanmadı) |
| Merkez | Şanlıurfa, Eyyübiye (site meta açıklamasına göre) |
| Çelik ürünleri | C, L, U, Z, açılı C, sigma, omega profil; kablo kanalı; yürüme yolu |
| Hizmetler | GES arazi ve çatı konstrüksiyonu, ağır çelik konstrüksiyon, CNC lazer ve plazma kesim |
| Ek alanlar | Tarım ve sera profilleri, yapı çeliği profilleri, özel profiller |
| Referans logoları | Kontrolmatik, JIR, İSKUR, Fortis Energy, Çatalbaş, Contact Italia (müşteri/iş ortağı ilişkisi **teyit bekliyor**) |

## 3. Problem
Satış ekibi yeni müşteri keşfini manuel yapıyor; adaylar dağınık kaynaklarda, doğrulanmamış ve rakiplerle karışık durumda. Bir firmanın "üretici" olması dışarıdan profil satın aldığı anlamına gelmiyor.

## 4. Çözüm
1. Ülke, şehir ve segment bazlı otomatik keşif.
2. Web sitesi analizi ve AI ile zenginleştirme.
3. Doğrudan rakiplerin havuzdan ayıklanması.
4. Üç ayrı puan: Product Fit, Purchase Intent, Data Confidence.
5. Her verinin kaynağıyla saklanması.

## 5. Kullanıcılar
- **Satış temsilcisi:** uygun, doğrulanmış aday listesi ister.
- **Satış yöneticisi:** pazar bazlı araştırma başlatır, sonuçları ve maliyeti izler.
- **Yönetici (admin):** segmentleri, sağlayıcıları, bütçeyi ve kullanıcıları yönetir.

## 6. Hedef Segmentler (başlangıç önceliği, yönetilebilir)
1. Metal raf sistemleri üreticileri ve imalatçıları *(IVOSIS teyidi bekliyor, bkz. 13-DECISION-LOG)*
2. Çelik ve metal ürün toptancıları ve distribütörleri
3. GES EPC ve güneş enerjisi proje firmaları
4. Çelik yapı ve hafif çelik yapı üreticileri
5. Çatı ve cephe sistemleri üreticileri
6. Büyük inşaat şirketleri ve endüstriyel proje yüklenicileri
7. Endüstriyel montaj ve metal işleme firmaları
8. Tarım, sera ve endüstriyel ekipman üreticileri

Segmentler veritabanında tutulur; yeni segment eklemek kod değişikliği gerektirmez.

## 7. Ürün İlkeleri
- Uydurma veri yok; kaynak yoksa alan "bilinmiyor" kalır.
- Tahmini değer, doğrulanmış değer olarak gösterilmez.
- Kavramlar ayrı tutulur: ürün kullanım potansiyeli, dışarıdan satın alma ihtiyacı, doğrulanmış tedarikçi ilişkisi, gerçek satın alma sinyali.
- Üç puan tek puana indirgenmez.
- Mock veri, gerçek araştırma sonucu gibi gösterilmez.
- KVKK, GDPR, sağlayıcı lisansları ve site kullanım koşullarına uyulur. Yetkisiz LinkedIn scraping ve erişim kontrolü aşma yapılmaz.
- Otomatik e-posta gönderimi yoktur.

## 8. Başarı Ölçütleri
- Araştırma başına hedef 100 benzersiz aday (yapılandırılabilir).
- Mükerrer kayıt oranı 0'a yakın.
- Kayıtlı alanların %100'ünde kaynak URL ve doğrulama tarihi.
- Satış ekibinin "uygun" bulduğu aday oranı (pilot sonrası ölçülür).
- Araştırma başına maliyet ve süre izlenir.

## 9. Kapsam Dışı (MVP)
CRM entegrasyonu, otomatik e-posta/outreach, ücretli veri sağlayıcı sözleşmeleri, mobil uygulama.
