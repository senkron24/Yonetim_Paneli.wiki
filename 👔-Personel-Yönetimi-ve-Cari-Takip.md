Personel modülü, sitenizde görevli çalışanların özlük bilgilerini, izin süreçlerini ve finansal hakedişlerini yöneten profesyonel bir İK ve ön muhasebe aracıdır. Personelin sadece bilgilerini tutmakla kalmaz, borç/alacak dengesini kuruşu kuruşuna takip eder.

![Personel Yönetimi Ekranı](https://github.com/senkron24/Yonetim_Paneli/blob/main/Personel.png)
![Personel Yönetimi Ekranı Detay](https://github.com/senkron24/Yonetim_Paneli/blob/main/personel2.png)


## 👤 Özlük Bilgileri ve Kart Yönetimi
Her personel için detaylı bir dijital kart oluşturulur. Bu kart şunları içerir:
*   **İletişim & Görev:** Ad-Soyad, Görev (Kapıcı, Güvenlik vb.), Telefon ve E-posta.
*   **Resmi Bilgiler:** TC Kimlik No, SGK Sicil No ve İşe Giriş Tarihi.
*   **Banka Bilgileri:** Maaş ödemelerinde hata yapılmaması için **IBAN** bilgisi.
*   **Finansal Tanım:** Personelin aylık net maaş tutarı.

---

## 💰 Personel Cari Hesap Mantığı
Sistem, personel ödemelerini yönetirken çift taraflı bir muhasebe mantığı kullanır:

### 1. Hakediş (Borçlandırma)
Ay sonu geldiğinde veya prim/ikramiye durumunda kullanılır. 
*   **Mantık:** Personelin siteye hizmet vererek para hak ettiğini sisteme işler.
*   **Kasa Etkisi:** Kasadan para çıkmaz. Sadece personelin "Alacaklı" olduğu sisteme kaydedilir.

### 2. Ödeme Yapma (Kasadan Düşme)
Personelin hak ettiği paranın fiziksel olarak ödenmesi işlemidir.
*   **Mantık:** Seçilen bir kasa veya banka hesabından para çıkışı yapılır.
*   **Kasa Etkisi:** Seçilen hesabın bakiyesi anında azalır ve personelin içerideki alacağı düşer.

> [!TIP]
> **Avans Takibi:** Eğer personele hakedişinden daha fazla ödeme yaparsanız, sistem bunu otomatik olarak **"Avans"** badge'i ile göstererek personelin siteye borçlu olduğunu belirtir.

---

## 📅 İzin ve Devamsızlık Yönetimi
Sistem, 4 farklı izin türünü ve bunların finansal etkilerini yönetir:

*   **🌴 Yıllık İzin:** Personelin biriken izin bakiyesinden düşer. (Not: 1 yıl kıdemi dolmayan personel için sistem yıllık izin girişine izin vermez).
*   **🔴 Ücretsiz İzin:** Maaş kesintisine yol açan izin türüdür.
*   **🟡 Raporlu:** SGK üzerinden takip edilen ve maaş hesaplamasında dikkate alınan izin türüdür.
*   **⚪ Mazeret İzni:** Personelin bakiyesini etkilemeyen kısa süreli izinler.

### 📉 Akıllı Maaş Kesintisi (Deduction)
Sistem, ilgili ay içinde girilen **Ücretsiz İzinleri** otomatik olarak tarar. Hakediş girişi sırasında:
*   Personelin günlük maaşını hesaplar.
*   Ücretsiz izin gün sayısı ile çarpar.
*   **"Kesintili Maaş Önerisi"** sunarak yöneticinin hata yapmasını önler.

---

## 🛠️ Personel Gider Kalemleri
Yönetici, personele ait harcamaları kategorize etmek için özel kalemler ekleyebilir (Örn: Maaş, Yemek Kartı, Prim, Yol Yardımı, Kıdem Tazminatı Fonu). Bu kalemler sayesinde yıl sonunda personelin hangi kalemden ne kadar maliyet oluşturduğu raporlanabilir.

---

## 🔐 Yetkilendirme ve Roller

| İşlem | Admin (Yönetici) | Auditor (Denetçi) |
| :--- | :---: | :---: |
| Personel Ekleme / Silme | ✅ | ❌ |
| Hakediş ve Ödeme Girişi | ✅ | ❌ |
| İzin Kaydı Oluşturma | ✅ | ❌ |
| Cari Hareketleri İzleme | ✅ | ✅ |
| İzin Geçmişi Görüntüleme | ✅ | ✅ |

---

> [!IMPORTANT]
> **Kıdem Tazminatı Notu:** Personelin işten ayrılması durumunda, geçmişe dönük tüm hakediş ve ödeme dökümü "Cari Hareketler" sekmesinden PDF olarak alınabilir ve ibranameye ek teşkil edebilir.