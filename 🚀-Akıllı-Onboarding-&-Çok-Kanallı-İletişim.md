# 🚀 Akıllı Onboarding & Çok Kanallı İletişim

Bu modül, apartman yönetim süreçlerindeki en büyük zaman kaybını (iletişim ve veri girişi) ortadan kaldırmak için tasarlanmıştır. Kağıt çıktıları, telefon aramaları ve dil bariyerlerine son verir.

## 🌟 Özellikler ve Avantajlar

Sakinlerinizi sisteme eklediğiniz anda sistem; sakinin **Uyruk/Dil (TR/EN)** ve **Oturum Tipi** seçimine göre otomatik olarak kişiselleştirilmiş bir iletişim süreci başlatır.

* **👋 Tek Tuşla "Hoş Geldin":** Yeni sakine; kullanıcı adı, şifre, yönetim paneli linki ve IBAN bilgilerini içeren profesyonel mesajı saniyeler içinde iletin.
* **🌍 Çift Dil Desteği:** Yabancı sakinler için İngilizce, yerli sakinler için Türkçe şablonlar otomatik devreye girer.
* **📱 Çok Kanallı (WhatsApp & E-Posta):** Resmiyet için E-Posta, hız için WhatsApp kullanma özgürlüğü.
* **🔔 Akıllı Borç Hatırlatma:** Tek tıkla güncel bakiyeyi hesaplar ve kişiye özel ödeme hatırlatması gönderir.

---

## 🛠️ Nasıl Kullanılır?

### 1. Hızlı Sakin Kaydı
Yönetim panelinin sağ tarafında bulunan **Hızlı Sakin Kaydı** alanından yeni kişiyi ekleyin.
* **Uyruk Seçimi:** `TR` veya `EN` seçimi, gönderilecek mesajların dilini belirler.
* **Birim Tipi:** `Daire` (Ev) veya `Dükkan` (İşyeri) ayrımı yapın. Bu ayrım raporlamalarda kritiktir.

![Hızlı Sakin Kaydı Formu](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/users2.png)
*(Yukarıdaki alana `image_31ee01.png` görselinizi sürükleyip bırakabilirsiniz)*

### 2. Hoş Geldin Mesajı Gönderimi
Kayıt tamamlandıktan sonra Sakin Listesi tablosunda **İşlemler** sütununa gelin.
* 🟢 **WhatsApp İkonu:** Sakinin telefonuna doğrudan WhatsApp uygulaması üzerinden hazır şablon mesajı açar.
* 🔵 **Mavi Mail İkonu:** Sakinin e-posta adresine HTML formatında, kurumsal görünümlü bir "Hoş Geldin" maili gönderir.

> **İpucu:** Mesaj içeriğinde Kullanıcı Adı ve Şifre otomatik olarak yer alır. Yöneticiye sadece "Gönder" tuşuna basmak kalır.

### 3. Borç Hatırlatma (Debt Reminder)
Ödemesi geciken sakinler için **Borç WA** (Sarı Buton) veya **Borç Mail** (Turkuaz Buton) seçeneklerini kullanın.
* Sistem o anki güncel borcu (Faizler dahil) hesaplar.
* Mesajın içine **Son Ödeme Tarihi** ve **IBAN** bilgisini ekler.
* İngilizce seçili kullanıcıya *"Dear Resident, Total Debt..."* şeklinde, Türkçe kullanıcıya *"Sayın Sakin, Toplam Borcunuz..."* şeklinde gider.

---

## 💡 Teknik Notlar
* **WhatsApp Entegrasyonu:** `wa.me` API protokolü kullanılarak masaüstü veya mobil uygulamayı tetikler.
* **Mail Servisi:** PHP `mail()` veya SMTP altyapısı ile HTML şablonları render edilir.
* **Güvenlik:** Gönderilen şifreler veritabanında `password_hash` ile şifrelenir, mesaj gönderimi sırasında ham veri sadece o anlık oluşturulur.