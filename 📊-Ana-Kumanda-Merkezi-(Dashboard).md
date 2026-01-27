# 📊 Ana Kumanda Merkezi (Dashboard)

Yönetim paneline giriş yaptığınızda sizi karşılayan bu ekran, sitenizin finansal sağlığını tek bakışta görmeniz için tasarlanmıştır. Karmaşık raporlara girmeden anlık nakit durumunu buradan yönetebilirsiniz.

![Dashboard Genel Görünüm](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/index2.png)
*(Yukarıdaki alana `index2.png` görselini ekleyin)*

## 🚀 Özet Kartlar (KPIs)

En üstte bulunan 4 ana kart, sistemin anlık nabzını tutar:

1.  **NET VARLIK (Kasa + Banka):** O an itibarıyla cebinizde olan toplam nakit paradır. Tahakkuk eden borçlar değil, sadece fiziksel olarak kasada ve bankada olan parayı gösterir.
2.  **BU AY TAHSİLAT:** İçinde bulunduğumuz ay kasaya giren toplam sıcak paradır (Aidat + Ek Gelirler).
3.  **AKTİF SAKİN:** Sitede oturan ve borçlandırma yapılan güncel hane sayısı.
4.  **BEKLEYEN İŞLEM:** Sakinlerden gelen ödeme bildirimleri veya onay bekleyen işlemler.

---

## 📈 Grafikler ve Finansal Analiz

Sistem, verileri analiz ederek size stratejik bilgiler sunar:

### 1. Tahsil Edilecekler (Alacak Pasta Grafiği)
Sakinlerden alacağınız parayı risk durumuna göre ikiye ayırır:
* 🟦 **Mavi (Vadesi Gelmemiş):** Henüz son ödeme tarihi geçmemiş, normal aidatlar.
* 🟥 **Kırmızı (Geciken):** Son ödeme tarihi geçmiş, riskli alacaklar. Yönetici önceliği buraya vermelidir.

### 2. Ödenecek Borçlar (Borç Pasta Grafiği)
Yönetimin dışarıya olan borçlarını kategorize eder:
* 🟧 **Turuncu:** Elektrik, su, asansör firması gibi tedarikçi faturaları.
* 🟪 **Mor:** Personel maaş hakedişleri ve içeride biriken personel alacakları.

### 3. Nakit Akışı (Çubuk Grafik)
Son 6 ayın **Gelir (Mavi)** ve **Gider (Pembe)** dengesini yan yana kıyaslar. Sitenin hangi aylarda bütçe açığı verdiğini görmenizi sağlar.

---

## ⚡ Hızlı İşlemler Modülü

Dashboard'un sağ üst köşesindeki **"İşlem Ekle"** butonu, sizi 3 sekmeli özel bir pencereye götürür. Burası menüler arasında kaybolmadan en sık yapılan işlemleri kaydetmek içindir.

![Hızlı İşlemler Ekranı](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/hizliislem.png)
*(Yukarıdaki alana `image_22ee1f.png` görselini ekleyin)*

### Sekme 1: Aidat ve Sakin Tahsilatı
* **Blok ve Daire Seçimi:** Seçim yaptığınız anda sistem, o dairenin güncel bakiyesini ekrana getirir ("Borçlu" veya "Alacaklı" uyarısı verir).
* **Kasa Entegrasyonu:** Tahsilatın hangi kasaya (Nakit/Banka) gireceğini seçersiniz.

### Sekme 2: Personel Maaş/Avans Yönetimi
Personel cari takibi için kritik bir modüldür. İki farklı işlem türü sunar:
1.  **🟢 Ödeme Yap (Kasadan Düş):** Personele maaş veya avans verdiğinizde kullanılır. Kasadan para çıkar, personelin alacağı düşer.
2.  **🟡 Hakediş Gir (Borçlan):** Ay sonu geldiğinde personelin maaşını tahakkuk ettirmek için kullanılır. Kasa bakiyesi değişmez, personel sisteme alacaklı olarak kaydedilir.

### Sekme 3: Genel Gelir / Gider
* **Gelir:** Hurda satışı, kiralama geliri, sponsorluk gibi aidat dışı gelirler.
* **Gider:** Fatura ödemeleri, temizlik malzemesi alımı.
* **Ödeme Durumu:** "Ödendi" seçerseniz kasadan anında düşer. "Borç Yaz" seçerseniz tedarikçiye borçlanırsınız (Veresiye).