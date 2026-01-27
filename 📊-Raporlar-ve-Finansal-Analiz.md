Raporlar modülü, sitenizin mali durumunu anlık ve dönemsel olarak analiz eden, denetim kurullarına ve kat maliklerine sunulabilecek profesyonelliktedir. Sistem, ham verileri işleyerek otomatik bir **Mizan ve Nakit Akış Raporu** oluşturur.

![Raporlar Genel Görünüm](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/reports_sample.png)

## ⚖️ Genel Mali Durum (Anlık Mizan)
Sistem, sayfanın en üstünde sitenin anlık "Özkaynak" durumunu gösterir:

*   **🔵 Nakit Varlık (Kasa):** Tüm kasa ve banka hesaplarındaki toplam sıcak para.
*   **🟡 Alacaklar (Sakinler):** Sakinlerin ödemediği aidat ve gecikme zamlarının toplamı.
*   **🔴 Toplam Borçlar:** Sitenin dış piyasaya (tedarikçiler) ve personele (ödenmemiş maaşlar) olan toplam borcu.
*   **🟢 Net Değer:** `(Nakit + Alacaklar) - Borçlar` formülü ile hesaplanan gerçek mali güç.

---

## 📈 Raporlama Modülleri (Sekmeler)

### 1. Genel Özet ve Analiz
*   **Dönemsel Nakit Akışı:** Seçtiğiniz tarih aralığında kasaya giren ve çıkan parayı karşılaştırır.
*   **Gider Dağılımı:** Harcamaların kategorik yüzdelerini (Örn: %40 Enerji, %30 Personel) görselleştirerek bütçe disiplinini sağlar.

### 2. Borçlu Sakinler Listesi
Sadece borcu olan sakinleri, en yüksek borçtan başlayarak listeler. Bu liste, icra takibi ve toplu duyurular için temel dayanaktır.

### 3. Tedarikçi (Satıcı) Cari Listesi
Sitenin çalıştığı dış firmalara (Asansörcü, Elektrikçi vb.) olan borç durumunu gösterir. Kimlere ödeme yapılması gerektiğini tek ekrandan yönetmenizi sağlar.

### 4. Kasa Ekstresi (Defter-i Kebir)
Belirlenen tarihler arasındaki her bir kuruşun hangi kasadan çıktığını, kime gittiğini ve açıklamasını içeren detaylı dökümdür.

### 5. Dijital Evrak Arşivi
Sisteme yüklenen fatura, makbuz ve dekont görsellerini tarih sırasına göre listeler. "Görüntüle" butonu ile evraklara her yerden ulaşılabilir.

---

## 🖨️ Resmi Rapor Çıktısı ve Denetim
Raporlar sayfası **"Yazdırma Dostu" (Print-Friendly)** olarak tasarlanmıştır:
*   **Filtreleme:** İstediğiniz tarih aralığını seçerek geçmişe dönük rapor alabilirsiniz.
*   **Resmi Format:** Yazdır butona basıldığında, sayfanın altında **Muhasebe**, **Site Müdürü** ve **Denetim Kurulu** için imza alanları otomatik olarak eklenir.
*   **A4 Uyumu:** Tablolar ve grafikler A4 kağıt formuna tam uyumlu olarak dökülür.

---

## 🔐 Yetkilendirme ve Roller

| Rol | Yetki Seviyesi | İşlem Yetkisi |
| :--- | :--- | :--- |
| **Admin (Yönetici)** | 🟢 Tam Yetki | Tüm raporlara erişim, filtreleme ve çıktı alma. |
| **Auditor (Denetçi)** | 🟢 Tam Yetki | Şeffaflık ilkesi gereği tüm raporlara tam erişim hakkı vardır. |

---

> [!TIP]
> **Hata Önleme:** Eğer "Net Değer" kartınızda beklenmedik bir rakam görüyorsanız, personelin ödenmemiş hakedişlerini veya girilmemiş faturaları kontrol etmeniz önerilir.

> [!IMPORTANT]
> **Veri Güvenliği:** Raporlar sayfası doğrudan veritabanındaki `transactions` tablosunun sentezidir. Elle müdahale edilemez, bu da raporların manipüle edilmesini engeller.