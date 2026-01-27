## ⚖️ Bütçe ve İşletme Projesi

Bu modül, sitenin gelecekteki giderlerini tahmin etmek ve bu veriler ışığında **daire başına düşecek aidat miktarını** yasal bir zeminde (İşletme Projesi) hesaplamak için kullanılır.

![İşletme Projesi Ekranı](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/budget_sample.png)

### 📑 İşletme Projesi Nedir?
634 Sayılı Kat Malikleri Kanunu'na göre yönetimin bir sonraki dönem için hazırladığı tahmini bütçedir. Sistem bu süreci şu adımlarla yönetir:

#### 1. Tahmini Gider Kalemleri
Bütçe oluşturulurken sistemdeki mevcut gider kategorileri baz alınarak yıllık tahminler girilir:
* **👥 Personel Giderleri:** Maaş, SGK primleri ve kıdem tazminatı fonu.
* **⚡ Enerji Giderleri:** Ortak alan elektrik, su ve doğalgaz tüketim tahminleri.
* **🛠️ Bakım Onarım:** Asansör, havuz, jeneratör gibi demirbaşların periyodik bakımları.
* **⚠️ Beklenmedik Giderler:** Acil durumlar ve hesapta olmayan arızalar için ayrılan (genelde %10) ihtiyat payı.

#### 2. Otomatik Aidat Hesaplama
Sistem, girdiğiniz toplam yıllık gider tahminini işletme projesi mantığına göre otomatik işler:

> **Hesaplama Formülü:**
> `(Yıllık Toplam Gider / Daire Sayısı) / 12 Ay = Daire Başı Aylık Aidat`

Bu sayede sitenin bütçe açığı vermemesi için gereken minimum aidat tutarı **matematiksel ve bilimsel** olarak ortaya çıkar.

---

### 🚦 Bütçe Durumları (Statüler)
Bütçeler yaşam döngüsü boyunca üç farklı aşamada takip edilir:

1. ⚪ **TASLAK (Draft):** Hazırlık aşamasındaki bütçedir. Kalemler üzerinde değişiklik yapılabilir, henüz kimseye yansıtılmamıştır.
2. 🔵 **GENEL KURUL ONAYLI:** Toplantıda görüşülüp kabul edilmiş ancak henüz yürürlüğe (muhasebeye) girmemiş bütçedir.
3. 🟢 **KESİNLEŞMİŞ (AKTİF):** Şu an uygulanan, aidat tahakkuklarının ve dağıtımların dayandırıldığı resmi bütçedir.

---

### 🖨️ Resmi Raporlama ve Yazdırma
Modülün en güçlü yanlarından biri, hazırlanan veriyi resmi evraka dönüştürmesidir.
* **Tek Tıkla Çıktı:** Hazırlanan bütçe "Yazdır" butonuyla A4 formatında dökülür.
* **İmza Alanları:** Belgenin altında **Yönetim Kurulu Başkanı** ve **Divan Başkanı** için imza sirküleri alanları otomatik oluşturulur.
* **Karar Defteri:** Çıktı formatı, apartman karar defterine yapıştırılmaya uygun tasarlanmıştır.

### 🔐 Yetkilendirme
* **Yönetici (Admin):** Yeni bütçe taslağı oluşturabilir, kalemleri düzenleyebilir ve bütçeyi onaylayarak kesinleştirebilir.
* **Denetçi (Auditor):** Mevcut ve geçmiş bütçeleri, hesaplama mantığını ve kalem dağılımlarını inceleyebilir ancak müdahale edemez.

> [!IMPORTANT]
> **Yasal Uyarı:** Bir bütçeyi "Kesinleşmiş" duruma getirmeden önce; Kat Malikleri Genel Kurulu'nda ibra edilmesi veya yasal itiraz süresinin dolması beklenmelidir. Kesinleşen bütçe, hukuki olarak icra takibine dayanak teşkil eder.