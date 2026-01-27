# 📚 Toplu Borçlandırma (Aidat ve Gider Dağıtımı)

Toplu borçlandırma modülü, yüzlerce daireye saniyeler içinde aidat, demirbaş veya ek gider yansıtmanıza olanak tanıyan profesyonel bir araçtır. Tek tek işlem yapma zahmetini ortadan kaldırır ve veri giriş hatalarını minimize eder.

![Toplu Borçlandırma Ekranı](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/bulk_debt_sample.png)

## 🎯 Esnek Hedefleme Seçenekleri
Borçlandırma yaparken tüm siteye yüklenmek zorunda değilsiniz. Sistem üç farklı hedefleme katmanı sunar:

*   **🏢 Tüm Daireler (Site Geneli):** Sitedeki istisnasız tüm aktif sakinlere borç yazar. Genel aidat dağıtımları için idealdir.
*   **🏙️ Blok Bazlı Seçim:** Sadece belirli bir bloğu (Örn: Sadece A Blok) seçerek borçlandırabilirsiniz. Sadece o bloğu ilgilendiren tamirat veya temizlik giderleri için kullanılır.
*   **👤 Tek Bir Daire:** Belirli bir daireye hızlıca özel bir borç (Örn: Klima bakım ücreti) yansıtmak için kullanılır.

---

## 📅 Akıllı Takvim ve Dönem Yönetimi
Sistem, borçları oluştururken takvim hatalarını kod düzeyinde otomatik olarak düzeltir:

*   **🗓️ Çoklu Ay Seçimi:** Tek seferde bir daireye 12 aylık aidatı birden yansıtabilirsiniz.
*   **⌛ Vade Belirleme (Son Ödeme Günü):** "Her ayın 20'si" gibi bir kural belirlediğinizde, sistem seçilen tüm aylar için vade tarihlerini otomatik ayarlar.
*   **🛠️ Artık Yıl ve Şubat Kontrolü:** Eğer vade gününü 30 olarak seçerseniz, sistem Şubat ayı için bunu otomatik olarak **28 veya 29 Şubat** olarak revize eder. (Hatalı tarih oluşumunu engeller).

---

## 🛡️ Veri Tutarlılığı ve Güvenlik

Sistem, yanlışlıkla mükerrer (çift) borç yazılmasını önlemek için gelişmiş kontrol mekanizmalarına sahiptir:

> [!TIP]
> **Mükerrer Kayıt Engelleme:** Aynı daireye, aynı yıl ve ay için, aynı kategoride (Örn: 2024 Mart Aidatı) zaten borç yazılmışsa, sistem bunu fark eder ve o kaydı **tekrar oluşturmaz**. Bu sayede "Yanlışlıkla iki kere tıkladım" endişesi ortadan kalkar.

*   **İşlem Kaydı:** Her borçlandırma işlemi `transactions` tablosuna `income` (alacak) tipinde ve `is_paid = 0` (ödenmedi) durumuyla kaydedilir.
*   **Güvenlik:** Tüm toplu işlemler **CSRF Token** koruması ve **PDO Transaction** (İşlem bütünlüğü) yapısı ile korunur. Eğer bir dairede hata oluşursa, sistem tüm işlemi geri alır (Rollback).

---

## 🛠️ Nasıl Kullanılır? (Adım Adım)

1.  **Hedefi Seçin:** Site geneli, blok veya kişi seçimi yapın.
2.  **Kategoriyi Belirleyin:** Aidat, Yakıt, Demirbaş vb. bir kategori seçin.
3.  **Tutarı Girin:** Yansıtılacak tutarı (TL) yazın.
4.  **Ayları İşaretleyin:** Borç yazılacak ayları (tek veya çoklu) seçin.
5.  **Vade Gününü Yazın:** Her ayın kaçında ödeme yapılması gerektiğini belirtin.
6.  **İşlemi Başlat:** "Borçları Oluştur ve Dağıt" butonuna basın. Sistem size kaç kayıt oluşturulduğunu ve kaç tanesinin mükerrer olduğu için atlandığını raporlayacaktır.

---

## 🔐 Yetkilendirme
Bu modül yüksek finansal risk taşıdığı için sadece **Admin (Yönetici)** rolündeki kullanıcılara açıktır. Denetçiler veya sakinler bu ekrana erişemez, toplu işlem yapamazlar.

---

> [!IMPORTANT]
> **Uyarı:** Toplu borçlandırma işlemi veritabanında aynı anda çok sayıda satır oluşturur. İşlem tamamlandıktan sonra "Raporlar" veya "Dashboard" üzerinden doğruluğunu kontrol etmeniz önerilir.