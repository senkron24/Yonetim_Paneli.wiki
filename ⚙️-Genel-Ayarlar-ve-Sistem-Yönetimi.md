Ayarlar modülü, hem yöneticilerin kişisel hesap güvenliğini sağladığı hem de sitenin finansal ve idari altyapısını (kategoriler, denetçiler, ödeme bilgileri) şekillendirdiği merkezi yönetim alanıdır.

![Ayarlar Ekranı](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/settings_sample.png)

## 👤 Kişisel Profil ve Güvenlik
Her kullanıcı (Yönetici veya Denetçi), kendi hesabına ait temel bilgileri bu bölümden yönetebilir:

*   **Profil Güncelleme:** Ad-Soyad, E-posta ve Telefon numarası gibi iletişim bilgilerinin güncellenmesi.
*   **Şifre Değişimi:** Güvenlik amacıyla mevcut şifrenin doğrulanması şartıyla yeni şifre oluşturma. 
    > **Güvenlik Kuralı:** Yeni şifreler en az **6 karakter** uzunluğunda olmalı ve birbiriyle eşleşmelidir.

---

## 📁 Muhasebe Kategorileri (Gelir/Gider Kalemleri)
Sitenin finansal raporlarının temelini oluşturan kategoriler burada tanımlanır. Bu bölüm sadece **Admin (Yönetici)** yetkisine açıktır.

*   **🔴 Gider Kalemleri:** Elektrik, Su, Asansör Bakımı, Temizlik gibi harcama türleri.
*   **🟢 Gelir Kalemleri:** Aidat, Kira Geliri, Hurda Satışı gibi nakit giriş türleri.
*   **Yönetim:** Yeni kategoriler anlık olarak eklenebilir veya kullanılmayan kategoriler sistemden silinebilir.

---

## 👥 Denetçi (Auditor) Yönetimi
Şeffaf yönetim ilkesi gereği, sitenin finansal kayıtlarını inceleyecek ancak müdahale edemeyecek "Denetçi" hesapları bu bölümden yönetilir.

*   **Hesap Oluşturma:** Denetçiler için özel kullanıcı adı ve şifre tanımlanır.
*   **İzleme Yetkisi:** Denetçiler sisteme girdiklerinde tüm raporları ve işlemleri görebilirler fakat "Ekle/Sil/Güncelle" butonları onlar için pasif durumdadır.
*   **Şifre Sıfırlama:** Yöneticiler, denetçilerin şifrelerini unutmaları durumunda buradan güncelleyebilirler.

---

## 💳 Sistem Genel Ayarları (IBAN)
Sitenin resmi ödeme bilgilerinin merkezi yönetimidir.
*   **Merkezi IBAN:** Buraya girilen IBAN bilgisi, sistem genelinde (Örn: Sakin panelleri veya duyurular) ödeme adresi olarak referans alınır. Tek bir noktadan güncellenerek tüm sistemde geçerli olması sağlanır.

---

## 🛡️ Güvenlik ve Yetki Matrisi

Sistem, yetkisiz müdahaleleri engellemek için **CSRF (Cross-Site Request Forgery)** koruması ve katı bir rol ayrımı ile çalışır:

| Özellik | Admin (Yönetici) | Auditor (Denetçi) |
| :--- | :---: | :---: |
| Kendi Profilini Düzenleme | ✅ | ✅ |
| Kendi Şifresini Değiştirme | ✅ | ✅ |
| Gelir/Gider Kategorisi Ekleme-Silme | ✅ | ❌ |
| Denetçi Hesabı Tanımlama | ✅ | ❌ |
| Sistem IBAN Bilgisini Güncelleme | ✅ | ❌ |

---

> [!IMPORTANT]
> **Güvenlik Notu:** Tüm form gönderimleri `validateCSRF()` fonksiyonu ile denetlenmektedir. Bu sayede tarayıcı üzerinden yapılabilecek dış kaynaklı saldırılar engellenir.

> [!TIP]
> **Kategori Silme:** Bir kategoriyi silmeden önce, o kategoriye bağlı geçmiş işlem olup olmadığını muhasebe kayıtlarından kontrol etmeniz önerilir.