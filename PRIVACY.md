# Gizlilik Politikası

**Son güncelleme:** 14 Aralık 2026  
**Yürürlük tarihi:** 14 Aralık 2026

Ödeme Takipçim ("uygulama", "biz") kullanıcılarının gizliliğine önem verir. Bu Gizlilik Politikası, uygulamayı kullanırken hangi verilerin işlendiğini, ne amaçla kullanıldığını ve haklarınızı açıklar.

---

## 1. Veri Toplama Durumu

**Girdiğiniz kayıtlar cihazınızdan çıkmaz.**

Uygulamada girdiğiniz tüm bilgiler (ödemeler, borçlar, profil bilgileri, ayarlar):

- Yalnızca cihazınızın yerel deposunda (AsyncStorage) saklanır
- Hiçbir sunucuya, üçüncü tarafa veya bulut servisine gönderilmez
- Reklam amacıyla kullanılmaz
- İnternet bağlantısı olmadan da çalışır

Ücretsiz sürümde reklam gösterilir ve Premium satın alınabilir. Kullanılan hizmetlerin işlediği sınırlı veriler 4. bölümde açıklanmıştır.

## 2. Hangi Bilgilere Erişiriz?

Uygulama aşağıdaki bilgilere **cihaz üzerinde** (uzaktan değil) erişir:

### Yerel olarak işlenen veriler

- **Ödeme detayları:** ad, tutar, kategori, tarih, tekrarlama bilgisi
- **Borç kayıtları:** kişi adı, tutar, yön (alacak/borç), opsiyonel not, opsiyonel hatırlatma tarihi
- **Gelir ve para birimi:** aylık gelir, seçilen para birimi
- **Profil:** ad ve başharfler (sizin girdikleriniz)
- **Uygulama ayarları:** tema tercihi, bildirim ayarı, AI önerileri tercihi, Premium durumu

### Cihaz izinleri

- **Bildirim izni** (opsiyonel): Yaklaşan ödemeler için yerel bildirim göndermek amacıyla. Sizden açık onay alınmadan asla bildirim atılmaz. İzin verilmezse uygulama çalışmaya devam eder, sadece hatırlatma alamazsınız.
- **Takip izni** (opsiyonel, iOS): Reklamların ilgi alanlarınıza göre gösterilebilmesi için sorulur. İzin vermezseniz kişiselleştirilmemiş reklam gösterilir; uygulama aynı şekilde çalışır.

### Uygulama erişim YAPMAZ

- GPS / hassas konum (AdMob, IP adresinden yaklaşık konum çıkarabilir)
- Kamera
- Mikrofon
- Rehber / Kişiler
- Fotoğraflar
- E-posta, telefon, kullanıcı adı

## 3. Bildirimler

Uygulama yalnızca cihazınızda planlanan **yerel bildirim**ler kullanır. Bu bildirimler:

- Apple veya Google sunucularına gönderilmez
- Ödemeler için son tarihten 24 saat önce, borç ve alacaklar için seçtiğiniz günün sabahında planlanır
- Ayarlar > Bildirimler bölümünden kapatılabilir
- Bildirim merkezinden tek tek silinebilir

## 4. Üçüncü Taraf Hizmetleri

Uygulama aşağıdaki üçüncü taraf hizmetleri kullanır. Girdiğiniz ödeme, borç ve gelir kayıtları bu hizmetlerle **paylaşılmaz**.

### Reklamlar (Google AdMob)

Ücretsiz sürümde Google AdMob reklamları gösterilir. AdMob, reklam sunmak ve ölçmek için cihaz/reklam kimliği, IP adresi ve buna dayalı yaklaşık konum, görüntülenen reklamlar ve etkileşimler ile performans ve çökme verilerini işleyebilir. iOS'ta takip iznini vermediğiniz sürece kişiselleştirilmiş reklam gösterilmez. Ayrıntılar: https://policies.google.com/privacy

Premium satın aldığınızda reklam gösterilmez.

### Satın almalar (RevenueCat)

Premium satın alımları App Store / Google Play üzerinden yapılır; ödeme bilgilerinizi görmeyiz. Satın alma durumunu doğrulamak için RevenueCat hizmeti anonim bir kullanıcı kimliği ve satın alma geçmişini işler. Ayrıntılar: https://www.revenuecat.com/privacy

### Döviz kuru (ExchangeRate-API)

Para birimini değiştirdiğinizde open.er-api.com adresinden kur alınır. Yalnızca para birimi kodu istenir; tutarlarınız gönderilmez. Sunucu, her bağlantıda olduğu gibi IP adresinizi görebilir.

### Uygulama güncellemeleri (Expo)

Uygulama, güncelleme kontrolü için Expo sunucularına bağlanır. Platform, uygulama sürümü, rastgele üretilmiş bir kurulum kimliği ve IP adresi iletilebilir.

### Kullanılmayanlar

- Analitik servisi yok
- Facebook SDK yok
- Ayrı bir çökme analitiği servisi yok (AdMob kendi tanılama verilerini toplayabilir)

## 5. Çocukların Gizliliği

Uygulama 13 yaş altı çocuklara yönelik değildir ve bilerek çocuklardan veri toplamaz.

## 6. Veri Saklama ve Silme

Girdiğiniz kayıtlar cihazınızda kaldığı için:

- **Saklama:** Siz uygulamayı silene kadar kalır
- **Silme:** Ayarlar > Tüm Verileri Sil ile anında temizleyebilirsiniz
- **Yedek:** Ayarlar > Veri Yedek ile JSON formatında dışa aktarıp yeni cihaza taşıyabilirsiniz
- **Uygulama silindiğinde:** Tüm yerel veriler iOS / Android tarafından otomatik olarak silinir

AdMob ve RevenueCat'in işlediği veriler bu işlemlerle silinmez; talepleriniz için bize yazabilirsiniz.

## 7. Veri Güvenliği

Verileriniz cihazınızın yerel deposunda saklanır. Bu depo:

- iOS'ta sandbox tarafından korunur — başka uygulamalar erişemez
- Cihazınızın kilit ekranı şifresi / biyometrik kimlik doğrulamayla korunur
- Kayıtlarınız cihazınızdan başka bir yere gönderilmez

## 8. Haklarınız (KVKK ve GDPR uyumlu)

Yerel depoda olan verileriniz size aittir. Şu hakları her zaman kullanabilirsiniz:

- **Erişim hakkı:** Tüm verilerinizi uygulama içinde görüntüleyebilirsiniz
- **Düzeltme hakkı:** Her kaydı düzenleyebilirsiniz
- **Silme hakkı:** Toplu veya tek tek silebilirsiniz
- **Taşıma hakkı:** Veri Yedek ile JSON formatında dışa aktarabilirsiniz
- **İtiraz hakkı:** Bildirim iznini reddedebilir veya geri çekebilirsiniz

Ödeme, borç ve gelir kayıtlarınıza kim erişebilir? **Yalnızca siz.** Geliştirici dahil hiç kimse erişemez.

## 9. Veri İhlali Bildirimi

Kayıtlarınızı sunucularımızda tutmayız. Dışa aktardığınız yedek ve raporların güvenliği sizin sorumluluğunuzdadır. Cihazınız kaybolur veya çalınırsa, cihazınızı uzaktan silmek için iCloud (iOS) veya Find My Device (Android) hizmetlerini kullanmanızı tavsiye ederiz.

## 10. Politika Değişiklikleri

Bu politika güncellenirse yeni metin bu sayfada yayımlanır. Bu sayfanın en üstündeki "Son güncelleme" tarihi her zaman doğru olacaktır.

## 11. İletişim

Sorularınız veya talepleriniz için:

**E-posta:** dmindtechai@gmail.com  
**Geliştirici:** Dmora Tech  
**Uygulama Versiyonu:** 1.1.0

---

Bu politika, **6698 sayılı Kişisel Verilerin Korunması Kanunu (KVKK)** ve **AB Genel Veri Koruma Tüzüğü (GDPR)** dikkate alınarak hazırlanmıştır.
