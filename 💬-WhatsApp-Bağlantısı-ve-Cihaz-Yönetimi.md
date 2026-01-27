WhatsApp Entegrasyonu modülü, panelinizin sakinlere mesaj gönderebilmesi için gerekli olan fiziksel cihaz bağlantısını kurduğunuz bölümdür. Sistem, her site (Tenant) için izole edilmiş özel bir oturum yapısı kullanarak güvenli ve bağımsız bir iletişim altyapısı sunar.

![WhatsApp Bağlantı Ekranı](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/whatsapp_connect_sample.png)

## 🏗️ Çoklu Kiracı (Tenant) Altyapısı
Sistemimiz SaaS mimarisiyle çalıştığı için WhatsApp bağlantısı akıllı bir tanıma sistemiyle çalışır:
*   **Subdomain Tanıma:** Sistem, hangi subdomain üzerinden bağlandığınızı otomatik tespit eder (Örn: `siteadi.yonetimpaneli.com`).
*   **Site ID Eşleşmesi:** Her sitenin WhatsApp oturumu kendi **Tenant ID**'si ile ilişkilendirilir. Bu sayede farklı sitelerin mesajları asla birbirine karışmaz.

---

## 📲 Cihaz Bağlantı Adımları (QR Kod)

Sistem, WhatsApp Web teknolojisini kullanarak telefonunuzu panele bağlar. Bağlantı süreci şu adımlardan oluşur:

1.  **Durum Kontrolü:** Sayfa açıldığında sistem arka planda WhatsApp sunucusuyla iletişim kurarak mevcut bağlantıyı kontrol eder.
2.  **QR Kod Eşleştirme:** Eğer cihaz bağlı değilse, ekranda dinamik bir QR kod belirir.
    *   Telefonunuzda WhatsApp uygulamasını açın.
    *   **Ayarlar > Bağlı Cihazlar > Cihaz Bağla** adımlarını izleyin.
    *   Ekrandaki kodu taratın.
3.  **Onay:** Bağlantı başarılı olduğunda ekran otomatik olarak güncellenir ve bağlı olan telefon numarası ekranda belirir.

---

## 🚦 Bağlantı Durum Göstergeleri

Sayfa üzerindeki durum göstergeleri sayesinde bağlantı sağlığını anlık izleyebilirsiniz:
*   🟢 **Aktif (Connected):** Cihaz başarıyla bağlıdır ve mesaj gönderimine hazırdır.
*   🟡 **QR Bekleniyor (QR Ready):** Sistem hazır ancak telefon henüz taratılmamış.
*   🔴 **Hata (Error):** İnternet bağlantısı veya sunucu kaynaklı bir sorun oluştuğunu belirtir.

---

## 🔐 Güvenlik ve Bağlantıyı Kesme

*   **Güvenli Çıkış (Logout):** Eğer farklı bir numara bağlamak isterseniz veya güvenli bir şekilde oturumu sonlandırmak isterseniz "Bağlantıyı Kes" butonunu kullanabilirsiniz. Bu işlem hem paneldeki hem de telefonunuzdaki oturumu tamamen kapatır.
*   **Yönetici Yetkisi:** WhatsApp bağlantısı kritik bir ayar olduğu için sadece **Admin (Yönetici)** rolüne açıktır.

---

## 🛠️ Teknik Çalışma Prensibi (Geliştiriciler İçin)
Bu sayfa bir `wa_proxy.php` dosyası üzerinden Node.js tabanlı bir WhatsApp API sunucusuyla haberleşir. 
*   **Fetch API:** Sayfa yenilenmeden durum güncellemeleri asenkron olarak alınır.
*   **usleep/Timeout:** QR kodun güncelliğini koruması için sistem 3 saniyede bir otomatik polling (sorgulama) yapar.

---

> [!IMPORTANT]
> **Bağlantı Notu:** WhatsApp bağlantısının kopmaması için telefonunuzun internete bağlı olması ve WhatsApp uygulamasının arka planda kısıtlanmamış olması önerilir.

> [!TIP]
> **Hızlı Çözüm:** Eğer bağlantı "Aktif" görünmesine rağmen mesaj gitmiyorsa, bu sayfadaki "Bağlantıyı Kes" butonuna basıp QR kodu tekrar okutmak sorunu %90 oranında çözecektir.