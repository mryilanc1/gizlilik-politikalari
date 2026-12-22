---
title: Esnaf Defteri — Gizlilik Politikası
---

# Esnaf Defteri — Gizlilik Politikası

**Yürürlük ve son güncelleme tarihi:** 22 Aralık 2026
**Uygulama:** Esnaf Defteri (Android, paket adı `com.oyyem.samazahire`)
**Geliştirici:** Viche Interactive
**İletişim:** mr.yilanci97@gmail.com

Bu politika, Esnaf Defteri uygulamasının ("Uygulama") hangi verileri işlediğini, nerede sakladığını ve hangi izinleri neden kullandığını açıklar. Uygulamayı kullanarak bu politikada anlatılan uygulamaları kabul etmiş olursunuz.

## 1. Kısaca

- Uygulamanın **kendi sunucusu yoktur.** Geliştirici olarak Viche Interactive, sizin veya müşterilerinizin hiçbir verisini toplamaz, görmez ve saklamaz.
- Girdiğiniz bütün kayıtlar **telefonunuzda** saklanır.
- **İsteğe bağlı** Google Drive yedeğini açarsanız, kayıtlarınızın bir kopyası **kendi Google Drive hesabınızdaki** gizli bir uygulama klasörüne yüklenir. Bu kopyaya geliştirici erişemez.
- Reklam, analitik veya kullanıcı takip aracı **yoktur.** Verileriniz satılmaz veya paylaşılmaz.

## 2. Uygulamada Saklanan Veriler

Aşağıdaki verileri **siz** girersiniz; yalnızca telefonunuzdaki yerel veritabanında (SQLite) saklanır:

| Veri | Örnek | Amaç |
|---|---|---|
| Müşteri (şahıs) bilgileri | Ad soyad, telefon, adres, not | Veresiye hesabını kişiye bağlamak |
| Ürün bilgileri | Ürün adı, birim, fiyat | Satış girmek |
| Satış ve tahsilat kayıtları | Tarih, tutar, kalemler, açıklama, düzeltme geçmişi | Borç/alacak takibi, raporlar |
| Dükkan bilgisi | Dükkan adı | Fişlerde ve ekranlarda göstermek |
| Uygulama ayarları | PIN (yalnızca tek yönlü özet/hash olarak), biyometrik tercih, yazıcı tercihi | Uygulamayı korumak ve çalıştırmak |
| Google hesabı e-postası (yalnızca Drive yedeği açıksa) | ornek@gmail.com | Hangi hesaba yedeklendiğini göstermek |

PIN kodunuz düz metin olarak saklanmaz; yalnızca tuzlanmış SHA-256 özeti telefonun güvenli depolama alanında tutulur. Parmak izi / yüz verileriniz **hiçbir zaman Uygulamaya verilmez**; doğrulamayı Android işletim sistemi yapar ve Uygulamaya yalnızca "başarılı / başarısız" bilgisi döner.

## 3. Google Drive Yedeği (İsteğe Bağlı)

Ayarlar → **"Google Drive'a Bağlan"** ile Google hesabınızla giriş yaparsanız:

- Uygulama yalnızca **`drive.appdata`** iznini ister. Bu izin, Google Drive'ınızda **yalnızca bu uygulamaya ait, sizin Drive arayüzünüzde görünmeyen gizli bir klasöre** erişim verir. Uygulama Drive'ınızdaki **diğer dosyaları göremez, okuyamaz, değiştiremez.**
- Bölüm 2'deki kayıtların (müşteriler, ürünler, satış/tahsilat kayıtları, düzeltme geçmişi, dükkan adı) bir kopyası bu klasöre JSON dosyası olarak yüklenir. PIN, biyometrik ayar ve yazıcı bilgisi yedeğe **dahil edilmez.**
- Yedekleme, kayıtlarda değişiklik olduğunda otomatik yapılır. En güncel kopya ile son 14 günün günlük kopyaları tutulur; daha eskileri Uygulama tarafından silinir.
- Yedekler Google LLC'nin sunucularında, **Google Gizlilik Politikası**'na (https://policies.google.com/privacy) tabi olarak saklanır. Google sunucuları Türkiye dışında bulunabilir (bkz. KVKK Aydınlatma Metni).
- Uygulamanın Google API'lerinden aldığı verilerin kullanımı, Sınırlı Kullanım (Limited Use) koşulları dahil olmak üzere [Google API Hizmetleri Kullanıcı Verileri Politikası](https://developers.google.com/terms/api-services-user-data-policy)'na uygundur. Drive'dan alınan veriler yalnızca yedeklemek ve sizin isteğinizle geri yüklemek için kullanılır; başka hiçbir amaçla kullanılmaz, kimseye aktarılmaz, yapay zekâ modeli eğitiminde kullanılmaz ve geliştirici tarafından okunmaz.

**Drive yedeğini kapatmak ve silmek:** Ayarlar → Google Drive Yedeği → "Bağlantıyı kes" ile yedeği durdurabilirsiniz (bu işlem Uygulamanın Google iznini de geri alır). Drive'daki kopyaları silmek için: Google Drive (web) → Ayarlar → **Uygulamaları yönet** → Esnaf Defteri → **Seçenekler → Gizli uygulama verilerini sil.** İzni ayrıca https://myaccount.google.com/permissions adresinden kaldırabilirsiniz.

## 4. İnternet Bağlantısı ve Üçüncü Taraf Hizmetler

Uygulama temel işlevleri için internete ihtiyaç duymaz. İnternet yalnızca şu durumlarda kullanılır:

| Hizmet | Ne zaman | Karşı tarafa giden bilgi |
|---|---|---|
| **Google Drive API** (Google LLC) | Drive yedeği açıksa | Yedek dosyası, Google hesabı erişim belirteci |
| **Google Play** (Google LLC) | Uygulama içi güncelleme kontrolü | Uygulama sürümü, cihaz bilgisi (Google Play'in kendi koşullarına göre) |
| **Expo Updates** (650 Industries, Inc.) | Uygulama açılırken küçük yazılım güncellemesi kontrolü | Uygulama ve çalışma ortamı sürümü, platform ve uygulama kurulurken rastgele oluşturulan, kimliğinizle ilişkilendirilmeyen bir kurulum kimliği; IP adresi teknik olarak görünür. **Kişisel kayıtlarınız gönderilmez.** |
| **jsDelivr CDN** | Fiş yazdırma için yazı tipinin ilk ve tek seferlik indirilmesi | Standart HTTP isteği (IP adresi teknik olarak görünür) |

Bu hizmetlerin her biri kendi gizlilik politikasına tabidir.

## 5. Kullanılan İzinler

- **Bluetooth (BLUETOOTH_SCAN, BLUETOOTH_CONNECT):** Yalnızca termal fiş yazıcısını bulmak ve ona bağlanmak için. Konum verisi toplanmaz.
- **Biyometrik (USE_BIOMETRIC, USE_FINGERPRINT):** Uygulamayı PIN yerine parmak izi / yüz ile açmak için (isteğe bağlı).
- **Bildirimler (POST_NOTIFICATIONS):** Vadesi geçmiş alacak hatırlatması ve yeni sürüm bildirimi için. Bildirimler telefonda oluşturulur; sunucudan gönderilmez.
- **İnternet:** Bölüm 4'teki hizmetler için.
- **Arka planda çalışma (WorkManager):** Uygulama kapalıyken güncelleme kontrolü ve Drive yedeği için.

## 6. Paylaşım

Fiş, hesap özeti veya fiyat listesi görsellerini ya da JSON yedek dosyasını **siz** paylaşmak istediğinizde, telefonunuzun kendi paylaşım menüsü açılır (WhatsApp, e-posta vb.). Paylaşımı siz başlatırsınız ve alıcıyı siz seçersiniz; Uygulama arka planda hiçbir veri paylaşmaz.

## 7. Verilerin Saklanma Süresi ve Silinmesi

- **Telefondaki veriler:** Siz silene veya Uygulamayı kaldırana kadar saklanır. Uygulamayı kaldırdığınızda veya uygulama verilerini temizlediğinizde tamamı silinir.
- **Google Drive yedekleri:** Bağlantı açık olduğu sürece güncel kopya + son 14 günlük kopya tutulur. Bölüm 3'teki adımlarla istediğiniz an silebilirsiniz.
- Geliştirici verilerinize erişemediği için verilerinizi uzaktan silmesi de mümkün değildir; silme tamamen sizin kontrolünüzdedir. Ayrıntılı adımlar: [Veri Silme](veri-silme.md).

## 8. Güvenlik

- Uygulama açılışında PIN ve isteğe bağlı biyometrik kilit kullanılır.
- Google Drive ile iletişim HTTPS (TLS) üzerinden şifreli yapılır.
- Telefonunuzun kilidini ve Google hesabınızın güvenliğini (iki adımlı doğrulama vb.) korumanızı öneririz.

## 9. Müşterilerinizin Verileri

Uygulamaya müşterilerinize ait kişisel verileri (ad, telefon, borç bilgisi) siz girersiniz. Bu verilerle ilgili olarak 6698 sayılı KVKK kapsamında **veri sorumlusu sizsiniz**; müşterilerinizi bilgilendirmek ve verileri hukuka uygun işlemek sizin sorumluluğunuzdadır. Ayrıntı için: [KVKK Aydınlatma Metni](kvkk-aydinlatma-metni.md).

## 10. Çocuklar

Uygulama esnaf ve işletmeler için tasarlanmıştır; 18 yaşından küçüklere yönelik değildir ve bilerek çocuklardan veri toplamaz.

## 11. Değişiklikler

Bu politika güncellenebilir. Güncel sürüm her zaman bu adreste yayımlanır; önemli değişikliklerde "son güncelleme" tarihi değiştirilir.

## 12. İletişim

Sorularınız ve talepleriniz için: **mr.yilanci97@gmail.com**

---

İlgili belgeler: [KVKK Aydınlatma Metni](kvkk-aydinlatma-metni.md) · [Kullanım Koşulları](kullanim-kosullari.md) · [Veri Silme](veri-silme.md)
