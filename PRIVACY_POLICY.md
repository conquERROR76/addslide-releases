# Privacy Policy / Gizlilik Politikası — AddSlide

**Effective Date / Yürürlük Tarihi:** 2027-01-01  
**Application / Uygulama:** AddSlide for Android (`com.bykyo.addslide`)  
**Developer / Geliştirici:** bykyo.  
**Contact / İletişim:** bykyo.dev@gmail.com

[English](#english) · [Türkçe](#türkçe)

---

## English

### 1. Summary
AddSlide connects your phone or tablet to a computer with a QR code or a 6-digit code, so that you can send files and control a presentation. You do not create an account. **Your files, messages, slides and drawings go directly from one device to the other over an encrypted connection. They are not uploaded to a server of the developer.** There are no ads. The developer does not sell data and does not use an analytics service of its own.

To make the two devices find each other, some technical data does pass through online services. Sections 2 to 4 list it.

### 2. Pairing Data
When you press connect, the app signs in anonymously to Firebase (Google) and writes a short pairing record to a Firebase Realtime Database that the developer manages. The record contains:
- a random anonymous ID created by Firebase,
- the device name shown in the app (by default the brand and model of your phone; you can change it in the app) and the word "Android",
- the 6-digit code and the time,
- technical connection data (WebRTC session description and network candidates), which includes IP addresses.

The computer you connect to can read this record. It uses the data only to set up the connection. The computer deletes the record when the connection is ready. If pairing is abandoned, the record can no longer be used after about a minute, but it may stay in the database until it is overwritten or cleaned up. One small entry per anonymous ID (last code tried and time) also stays, to limit repeated attempts. None of this is linked to your name or e-mail address.

If you enter another database address under the advanced setting, the pairing record goes to that address instead.

### 3. Other Connections
- **addslide.com:** when you pair, the app downloads a small configuration file from addslide.com. If that site cannot be reached, it uses the project's backup address on Netlify. The hosting provider sees your IP address, as with any web request.
- **Google STUN servers:** these tell each device its own public network address, so that a direct connection is possible. They see your IP address and do not receive your files.
- **The other device:** the device you connect to sees your device name and your IP address.

### 4. Google Components
- **QR scanner (ML Kit):** camera images are processed on your device and are not sent to Google by ML Kit.
- **Document scanner (Google Play services):** scanning is done on your device by Google Play services. The scanner may download a module the first time.
- ML Kit may send Google technical data for diagnostics and usage analytics, such as device model, Android version, app version, performance and error information and an installation identifier. This data is encrypted in transit. See https://developers.google.com/ml-kit/android-data-disclosure and https://policies.google.com/privacy.

### 5. What Is Stored on Your Device
- Library lessons, PDFs, drawings and settings stay in the app's private storage. They also work offline.
- A received file waits in the app's temporary storage until you decide. If you save it, it goes to the AddSlide folder in Downloads (on Android 9 and older, to the app's own folder). If you decline, it is deleted.
- Android's automatic backup is turned off for AddSlide.

"Strip EXIF/GPS" is on by default and removes location and camera details from photos before they are sent.

### 6. Permissions
- **Camera:** used only to scan the QR code. You can type the 6-digit code instead.
- **Notifications:** shows that a device is connected and the progress of a transfer. The app works without it.
- **Foreground service (data sync):** keeps the connection and a running transfer alive while the screen is off or another app is open. It runs only while you are connected.
- **Internet, network state, vibration, wake lock:** needed for the connection, remote feedback and transfers.

### 7. Sharing
The developer does not sell or rent data. Data is processed by the providers named above (Google Firebase, Google ML Kit, Google STUN and the hosting providers of addslide.com). When you share a file with another app, or open a link in your browser, that app's or site's own privacy policy applies.

### 8. Security and Retention
Connections to online services use HTTPS. Files, messages and remote control commands use WebRTC with DTLS encryption between the two devices. Both screens show the same 4-character mark so that you can check that you are connected to the right device.

### 9. Deleting Your Data
Delete lessons in the Library, clear the app's data, or uninstall AddSlide. Files saved to Downloads stay until you delete them. AddSlide has no user accounts. For questions about pairing records, write to bykyo.dev@gmail.com. Because the records are anonymous, tell us the code and the approximate time so that we can look for them.

### 10. Children's Privacy
AddSlide is not directed at children under 13, and the developer does not knowingly collect personal information from them.

### 11. Changes
Changes to this policy are published on this page.

---

## Türkçe

### 1. Özet
AddSlide, telefonunu veya tabletini QR kodla ya da 6 haneli kodla bir bilgisayara bağlar. Böylece dosya gönderir, sunumu yönetirsin. Hesap açmazsın. **Dosyaların, mesajların, slaytların ve çizimlerin şifreli bağlantı üzerinden doğrudan bir cihazdan diğerine gider. Geliştiricinin bir sunucusuna yüklenmez.** Reklam yoktur. Geliştirici veri satmaz ve kendine ait bir analiz hizmeti kullanmaz.

İki cihazın birbirini bulması için bazı teknik veriler çevrimiçi hizmetlerden geçer. Bunlar 2, 3 ve 4. bölümlerde yazılıdır.

### 2. Eşleştirme Verileri
Bağlan'a bastığında uygulama Firebase'e (Google) anonim olarak giriş yapar ve geliştiricinin yönettiği Firebase Realtime Database'e kısa bir eşleştirme kaydı yazar. Kayıtta şunlar bulunur:
- Firebase'in oluşturduğu rastgele anonim kimlik,
- uygulamada görünen cihaz adı (varsayılan olarak telefonun markası ve modeli; uygulamadan değiştirebilirsin) ve "Android" bilgisi,
- 6 haneli kod ve zaman,
- IP adreslerini de içeren teknik bağlantı verileri (WebRTC oturum açıklaması ve ağ adayları).

Bu kaydı bağlandığın bilgisayar da okuyabilir. Veriler yalnızca bağlantıyı kurmak için kullanılır. Bağlantı kurulunca bilgisayar kaydı siler. Eşleştirme yarıda kalırsa kayıt yaklaşık bir dakika sonra kullanılamaz olur, ancak üzerine yazılana veya temizlenene kadar veritabanında kalabilir. Art arda denemeleri sınırlamak için her anonim kimliğe ait küçük bir kayıt (denenen son kod ve zaman) da kalır. Bunların hiçbiri adınla veya e-posta adresinle ilişkilendirilmez.

Gelişmiş ayardan başka bir veritabanı adresi girersen eşleştirme kaydı o adrese gider.

### 3. Diğer Bağlantılar
- **addslide.com:** Eşleşirken uygulama addslide.com'dan küçük bir yapılandırma dosyası indirir. Siteye ulaşılamazsa projenin Netlify'daki yedek adresini kullanır. Barındırma sağlayıcısı, her web isteğinde olduğu gibi IP adresini görür.
- **Google STUN sunucuları:** Doğrudan bağlantı kurulabilsin diye her cihaza kendi genel ağ adresini bildirir. IP adresini görür, dosyalarını almaz.
- **Karşı cihaz:** Bağlandığın cihaz, cihaz adını ve IP adresini görür.

### 4. Google Bileşenleri
- **QR tarayıcı (ML Kit):** Kamera görüntüleri cihazında işlenir, ML Kit tarafından Google'a gönderilmez.
- **Belge tarayıcı (Google Play Hizmetleri):** Tarama, Google Play Hizmetleri tarafından cihazında yapılır. İlk kullanımda ek modül inebilir.
- ML Kit; cihaz modeli, Android sürümü, uygulama sürümü, performans ve hata bilgisi ile kurulum kimliği gibi teknik verileri tanılama ve kullanım analizi için Google'a gönderebilir. Bu veriler aktarılırken şifrelenir. Ayrıntılar: https://developers.google.com/ml-kit/android-data-disclosure ve https://policies.google.com/privacy.

### 5. Cihazında Saklananlar
- Kütüphanedeki dersler, PDF'ler, çizimler ve ayarlar uygulamanın özel alanında kalır. İnternetsiz de çalışır.
- Gelen dosya, sen karar verene kadar uygulamanın geçici alanında bekler. Kaydedersen İndirilenler içindeki AddSlide klasörüne gider (Android 9 ve öncesinde uygulamanın kendi klasörüne). Reddedersen silinir.
- AddSlide için Android'in otomatik yedeklemesi kapalıdır.

"EXIF/GPS Temizle" varsayılan olarak açıktır; fotoğraf gönderilmeden önce konum ve kamera bilgilerini siler.

### 6. İzinler
- **Kamera:** Yalnızca QR kodu taramak için kullanılır. Bunun yerine 6 haneli kodu yazabilirsin.
- **Bildirimler:** Bağlı cihazı ve aktarımın ilerlemesini gösterir. Uygulama bu izin olmadan da çalışır.
- **Ön plan hizmeti (veri eşitleme):** Ekran kapalıyken veya başka uygulama açıkken bağlantıyı ve süren aktarımı ayakta tutar. Yalnızca bağlıyken çalışır.
- **İnternet, ağ durumu, titreşim, uyanık tutma:** Bağlantı, kumanda geri bildirimi ve aktarım için gerekir.

### 7. Paylaşım
Geliştirici veri satmaz ve kiralamaz. Veriler yukarıda adı geçen sağlayıcılar tarafından işlenir (Google Firebase, Google ML Kit, Google STUN ve addslide.com'un barındırma sağlayıcıları). Bir dosyayı başka uygulamayla paylaştığında veya tarayıcıda bir bağlantı açtığında o uygulamanın ya da sitenin kendi gizlilik politikası geçerlidir.

### 8. Güvenlik ve Saklama
Çevrimiçi hizmetlere bağlantılar HTTPS kullanır. Dosyalar, mesajlar ve kumanda komutları iki cihaz arasında DTLS şifreli WebRTC ile gider. Doğru cihaza bağlandığını kontrol edebilmen için iki ekranda aynı 4 karakterlik işaret görünür.

### 9. Verilerini Silme
Kütüphanedeki dersleri sil, uygulama verilerini temizle veya AddSlide'ı kaldır. İndirilenler'e kaydedilen dosyalar sen silene kadar kalır. AddSlide'da kullanıcı hesabı yoktur. Eşleştirme kayıtlarıyla ilgili sorular için bykyo.dev@gmail.com adresine yaz. Kayıtlar anonim olduğundan bulabilmemiz için kodu ve yaklaşık zamanı belirt.

### 10. Çocukların Gizliliği
AddSlide 13 yaşın altındaki çocuklara yönelik değildir ve geliştirici onlardan bilerek kişisel bilgi toplamaz.

### 11. Değişiklikler
Bu politikadaki değişiklikler bu sayfada yayımlanır.
