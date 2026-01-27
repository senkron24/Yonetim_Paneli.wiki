Mail Konfigürasyonu modülü, sistem üzerinden sakinlere gönderilecek otomatik e-postaların (aidat hatırlatıcıları, duyurular, ödeme bildirimleri) hangi sunucu üzerinden iletileceğini belirleyen teknik merkezdir. Profesyonel bir SMTP yapısı kullanarak e-postalarınızın "Spam" klasörüne düşmesini engeller.

![Mail Konfigürasyon Ekranı](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/mail_config_sample.png)

## 🚀 Hızlı Kurulum (Servis Şablonları)
Sistem, en yaygın kullanılan e-posta servisleri için "Tek Tıkla Kurulum" desteği sunar. İlgili butona bastığınızda Host ve Port bilgileri otomatik doldurulur:

*   **🔴 Gmail:** `smtp.gmail.com` | Port: 587 (TLS)
*   **🔵 Outlook / Office 365:** `smtp.office365.com` | Port: 587 (TLS)
*   **🟡 Yandex:** `smtp.yandex.com` | Port: 465 (SSL)
*   **⚙️ Özel Sunucu:** Kendi web sitenizin kurumsal e-posta ayarlarını manuel olarak girmenize olanak tanır.

---

## 🛠️ Teknik Yapılandırma Detayları

E-posta iletiminin sağlıklı gerçekleşmesi için şu parametreler kullanılır:

1.  **Sunucu Bilgileri:** SMTP Host adresi ve Port numarası.
2.  **Kimlik Doğrulama:** E-posta adresi ve şifre/uygulama şifresi.
3.  **Güvenlik Protokolü:** Sunucunun desteklediği şifreleme türü (TLS, SSL veya Şifresiz).
4.  **Gönderici Kimliği:** E-postanın alıcıya hangi isimle (Örn: "X Sitesi Yönetimi") ve hangi adresten ulaşacağının tanımlanması.

---

## ✅ Bağlantı Test Aracı
Ayarları kaydettikten sonra sunucunuzun doğru çalışıp çalışmadığını test edebilirsiniz:
*   **Test Gönderimi:** Belirlediğiniz bir e-posta adresine sistem anlık olarak bir "Bağlantı Testi" maili gönderir.
*   **Hata Ayıklama:** Eğer test maili ulaşmıyorsa, sistem size teknik bir hata mesajı döndürerek sorunun (şifre yanlışı, port kapalılığı vb.) kaynağını bulmanıza yardımcı olur.

---

## 🔐 Yetkilendirme ve Güvenlik

Sistem güvenliği gereği bu modül son derece kısıtlı bir yetkiyle çalışır:

| İşlem | Admin (Yönetici) | Auditor (Denetçi) |
| :--- | :---: | :---: |
| SMTP Bilgilerini Güncelleme | ✅ | ❌ |
| Bağlantı Testi Yapma | ✅ | ❌ |
| Şifre Bilgilerini Görüntüleme | ✅ | ❌ |

*   **CSRF Koruması:** Tüm ayar değişiklikleri ve test işlemleri `saas_csrf_token` ile korunmaktadır.

---

> [!IMPORTANT]
> **Gmail Kullanıcıları İçin Kritik Uyarı:** Google güvenliği nedeniyle normal hesap şifreniz SMTP üzerinde çalışmaz. Google hesabınızdan "2 Adımlı Doğrulama"yı aktif edip, **"Uygulama Şifreleri" (App Passwords)** bölümünden bu panel için özel bir şifre almanız ZORUNLUDUR.

> [!TIP]
> **Spam Koruması:** "Görünen E-Posta" adresi ile "Kullanıcı Adı" (SMTP User) adresinin aynı olması, maillerinizin alıcılara daha güvenli ulaşmasını sağlar.