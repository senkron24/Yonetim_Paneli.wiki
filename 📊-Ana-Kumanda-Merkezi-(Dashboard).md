# 📊 Ana Kumanda Merkezi (Dashboard)

Yönetim paneline giriş yaptığınızda sizi karşılayan bu ekran, sitenizin finansal sağlığını tek bakışta görmeniz için tasarlanmıştır. Karmaşık raporlara girmeden anlık nakit durumunu buradan yönetebilirsiniz.

> [!NOTE]
> **🔐 Rol Bazlı Erişim Kontrolü**
> Bu panel akıllı yetkilendirme sistemi ile çalışır.
> * **Yöneticiler (Admin):** Tüm düzenleme, ekleme ve silme yetkilerine sahiptir.
> * **Denetçiler (Auditor):** Sistemi sadece "İzleme" modunda görüntüler, finansal verilere müdahale edemez. Bu sayede şeffaf bir denetim mekanizması sağlanır.

![Dashboard Genel Görünüm](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/index2.png)

---

## 🚀 Özet Kartlar (KPIs)

En üstte bulunan 4 ana kart, sistemin anlık nabzını tutar:

1.  **NET VARLIK (Kasa + Banka):** Muhasebe tahakkukları değil, **harcanabilir gerçek nakit gücüdür.** O an itibarıyla fiziksel kasanızda ve banka hesaplarınızda (`is_active=1`) bulunan sıcak parayı gösterir.
2.  **BU AY TAHSİLAT:** İçinde bulunduğumuz ay kasaya giren toplam nakit paradır (Aidat + Ek Gelirler).
3.  **AKTİF SAKİN:** Sitede oturan ve borçlandırma yapılan güncel hane sayısı.
4.  **BEKLEYEN İŞLEM:** Sakinlerden gelen ödeme bildirimleri veya onay bekleyen işlemler.

---

## 📈 Grafikler ve Finansal Analiz

Sistem, verileri arka planda analiz ederek size stratejik bilgiler sunar:

### 1. Tahsil Edilecekler (Akıllı Alacak Yönetimi)
Sakinlerden alacağınız parayı vade durumuna göre ikiye ayırır:
* 🟦 **Mavi (Vadesi Gelmemiş):** Henüz son ödeme tarihi geçmemiş, normal aidatlar.
* 🟥 **Kırmızı (Geciken + Faizli):** Son ödeme tarihi geçmiş alacaklardır.
    > [!IMPORTANT]
    > **Gecikme Zammı Mantığı:** Sistem, geciken borçlar için sadece ana parayı değil, belirlenen orandaki **Gecikme Zammını (Faiz)** da otomatik hesaplar (`amount + accrued_interest`). Grafikte gördüğünüz kırmızı alan, faizler dahil toplam riskinizi gösterir.

### 2. Ödenecek Borçlar (Borç Pasta Grafiği)
Yönetimin dışarıya olan yükümlülüklerini kategorize eder:
* 🟧 **Turuncu (Piyasa):** Elektrik, su, asansör firması gibi tedarikçi faturaları.
* 🟪 **Mor (Personel):** Personel cari hesap bakiyesidir.
    > **Hesaplama Formülü:** `(Toplam Hakedişler + İkramiyeler) - (Yapılan Maaş/Avans Ödemeleri)` formülü ile personelin içeride kalan net alacağını anlık gösterir.

### 3. Nakit Akışı (Çubuk Grafik)
Son 6 ayın **Gelir (Mavi)** ve **Gider (Pembe)** dengesini yan yana kıyaslar. Sitenin hangi aylarda bütçe açığı verdiğini görmenizi sağlar.

---

## 📋 Son İşlemler (Canlı Akış)

Dashboard'un sağ alt köşesinde, sistemde gerçekleşen son 5 finansal hareket listelenir. Renk kodları ile işlemi okumak kolaylaşır:

| İşlem Türü | Renk Kodu | Anlamı |
| :--- | :--- | :--- |
| **Ödeme (Tahsilat)** | 🟢 `Yeşil` | Kasaya para girdi (Aidat vb.) |
| **Gider (Fatura)** | 🔴 `Kırmızı` | Kasadan para çıktı (Elektrik, Su vb.) |
| **Borçlanma** | 🟡 `Sarı` | Sakine borç yazıldı veya Personel hakedişi girildi |

---

## ⚡ Hızlı İşlemler Modülü

Dashboard'un sağ üst köşesindeki **"İşlem Ekle"** butonu, sizi 3 sekmeli özel bir pencereye götürür. Menüler arasında kaybolmadan en sık yapılan işlemleri buradan yönetebilirsiniz.

![Hızlı İşlemler Ekranı](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/hizliislem.png)

### Sekme 1: Aidat ve Sakin Tahsilatı
* **Akıllı Bakiye Kontrolü:** Blok ve Daire seçtiğiniz anda sistem, o dairenin güncel bakiyesini (varsa faiziyle birlikte) ekrana getirir. "Ne kadar borcu vardı?" diye aramanıza gerek kalmaz.
* **Kasa Entegrasyonu:** Tahsilatın hangi kasaya (Nakit/Banka) gireceğini seçersiniz.

### Sekme 2: Personel Maaş/Avans Yönetimi
Personel cari takibi için kritik bir modüldür. İki farklı işlem türü sunar:
1.  **🟢 Ödeme Yap (Kasadan Düş):** Personele maaş veya avans verdiğinizde kullanılır. Kasadan para çıkar, personelin alacağı düşer.
2.  **🟡 Hakediş Gir (Borçlan):** Ay sonu geldiğinde personelin maaşını tahakkuk ettirmek için kullanılır. **Kasa bakiyesi değişmez**, personel sisteme alacaklı olarak kaydedilir.

### Sekme 3: Genel Gelir / Gider
* **Gelir:** Hurda satışı, kiralama geliri, sponsorluk gibi aidat dışı gelirler.
* **Gider:** Fatura ödemeleri, temizlik malzemesi alımı.
* **Ödeme Durumu:**
    * `Ödendi` seçerseniz kasadan anında düşer.
    * `Borç Yaz` seçerseniz kasadan para çıkmaz, tedarikçiye "Veresiye" olarak borçlanırsınız.