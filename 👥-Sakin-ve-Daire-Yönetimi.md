# 👥 Sakin ve Daire Yönetimi

Bu modül, apartman/site sakinlerinin kayıt altına alındığı, iletişim bilgilerinin yönetildiği ve borç/alacak durumlarının anlık takip edildiği ana kumanda merkezidir.

## 🌟 Temel Özellikler

* **Hızlı ve Pratik Kayıt:** Sağ paneldeki "Hızlı Sakin Kaydı" formu ile saniyeler içinde yeni bir daire veya dükkan sakini ekleyebilirsiniz.
* **Akıllı Birim Ayrımı:** Kayıt esnasında yapılan **🏠 Daire** veya **🛍️ Dükkan** seçimi, ilerideki raporlamalarda ve aidat dağıtımlarında otomatik filtreleme sağlar.
* **Çoklu Dil Altyapısı:** Sakinin tercih ettiği dile göre (TR/EN) sistem, gönderilecek bildirimlerin dilini otomatik ayarlar.

---

## 🛠️ Yeni Sakin Ekleme (Onboarding)

Sağ taraftaki panel, karmaşık formlarla uğraşmadan hızlıca kayıt oluşturmanızı sağlar.

![Hızlı Sakin Kaydı Formu](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/users2.png)
*(Yukarıdaki `image_31ee01.png` görselini buraya ekleyin)*

1. **Uyruk / Dil:** Yabancı sakinler için `EN` seçerseniz, "Hoş Geldin" ve "Borç Hatırlatma" mesajları otomatik olarak İngilizce gider.
2. **Oturum Tipi:** Ev Sahibi veya Kiracı ayrımı yapın (İletişim önceliği için önemlidir).
3. **Birim Tipi (Kritik):**
    * 🏠 **Daire:** Standart konutlar. (Blok rengine göre otomatik etiketlenir).
    * 🛍️ **Dükkan:** Ticari üniteler. (Sarı/Turuncu renk ile raporda ayrışır).

---

## 🚀 Liste Görünümü ve Hızlı İşlemler

Sakin listesi, bloklara göre renklendirilmiş akıllı etiketler kullanır. Bu sayede A Blok ile B Blok sakinlerini görsel olarak ayırt etmek kolaylaşır.

![Renkli Sakin Listesi](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/users2.png)

### Aksiyon Butonları (İşlevler)

Tablonun en sağındaki buton grubu, o sakinle ilgili kritik işlemleri tek tıkla yapmanızı sağlar:

| İkon | Renk | İşlev | Açıklama |
| :--- | :--- | :--- | :--- |
| 👁️ | Gri | **Detay** | Sakinin cari hesap ekstresine (User Detail) gider. |
| 🟡 | Sarı | **Borç WA** | Güncel bakiyeyi hesaplar ve WhatsApp üzerinden hazır şablonla gönderir. |
| 🔵 | Mavi | **Borç Mail** | Resmi bir dil ile detaylı borç dökümünü e-posta olarak iletir. |
| 🟢 | Yeşil | **Giriş Bilgisi** | "Hoş Geldin" mesajını, kullanıcı adı ve şifresiyle birlikte WhatsApp'tan atar. |
| ✏️ | Siyah | **Düzenle** | Kişi bilgilerini, ev sahibi/kiracı durumunu günceller. |
| ⛔ | Kırmızı | **Hızlı Borç** | Sadece bu kişiye özel (Örn: Cam kırılması cezası) manuel borç ekler. |
| 💵 | Yeşil | **Hızlı Tahsilat** | Kasaya girmeden, liste üzerinden hızlıca ödeme almanızı sağlar. |

> **İpucu:** Yabancı bir sakine (`EN` seçili) Sarı WhatsApp butonuna bastığınızda mesaj otomatik olarak *"Dear Resident, Your total debt is..."* şeklinde gider.