Muhasebe modülü, sitenizin tüm finansal hareketlerinin (aidat tahakkukları, tahsilatlar, fatura ödemeleri ve personel maaşları) merkezi defteridir. Sadece bir kayıt tutucu değil, aynı zamanda otomatik faiz hesaplayan ve kasa dengesini koruyan akıllı bir yönetim aracıdır.

![Muhasebe Genel Görünüm](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/transactions_sample.png)

## 📊 Finansal Durum Paneli

Sayfanın üst kısmında, filtrelediğiniz döneme ait üç ana gösterge yer alır:
*   **🟢 Net Varlık:** Aktif kasa ve banka hesaplarınızdaki toplam nakit mevcudu.
*   **🔴 Toplam Ödenecek:** Henüz ödenmemiş faturalar ve personel hakedişlerinin toplamı.
*   **🟡 Bekleyen Alacaklar:** Sakinlerden henüz tahsil edilmemiş aidat ve ek gelirlerin (varsa gecikme zammı dahil) toplamı.

---

## ⚙️ Gelişmiş Muhasebe Araçları

Sistem, manuel hesaplama yükünü ortadan kaldıran iki ana otomasyona sahiptir:

### 1. 🕒 Faiz İşleme (Gecikme Zammı)
"Faiz İşle" butonu ile tek tıkla tüm geciken alacaklara yasal gecikme zammı uygulanır. 
*   **Hesaplama:** Aylık %5 oranı baz alınarak günlük olarak hesaplanır (`0.05 / 30`).
*   **Akıllı Takip:** Sistem son faiz işletilen tarihi hatırlar ve mükerrer (çift) faiz hesaplanmasını önler.
*   **Sıfırlama:** Gerektiğinde bir işlemin faizi tek tıkla silinerek tekrar hesaplanması sağlanabilir.

### 2. 🔄 Bakiyeleri Onar (Sync)
Veritabanı üzerinde beklenmedik bir tutarsızlık oluşması durumunda, tüm işlem geçmişini baştan sona tarayarak kasa/banka bakiyelerini fiziksel hareketlerle %100 eşitleyen bir onarım mekanizmasıdır.

---

## 🏷️ İşlem Türleri ve Anlamları

Sistemdeki her işlemin bir karakteri ve renk kodu vardır:
*   🔶 **Borç/Aidat (Income):** Sakine yazılan borçtur. Kasa bakiyesini etkilemez, alacak hanesine eklenir.
*   ✅ **Tahsilat Makbuzu (Payment):** Sakinden alınan paradır. Kasa bakiyesini artırır.
*   🔻 **Gider (Expense):** Elektrik, su, bakım gibi dış ödemelerdir. Kasadan para düşürür.
*   🔹 **Maaş/Borç (Liability):** Personel hakedişidir. Ödendiğinde kasadan para düşürür.

---

## 🛠️ İşlem Yönetimi

### Yeni İşlem Ekleme
*   **Genel İşlem:** Hızlıca gelir veya gider girişi yapılabilir. "Borç Yaz" seçeneğiyle işlem veresiye (bekliyor) durumunda kaydedilebilir.
*   **Maaş Ödeme:** Personel seçilerek, doğrudan ilgili kasadan düşecek şekilde maaş ödemesi yapılabilir.

### Akıllı Silme ve İptal
Sistem silme işlemlerinde veri kaybını önlemek için şu mantıkla çalışır:
*   **Tahsilat İptali:** Ödenmiş bir aidatı sildiğinizde sistem onu yok etmez; kasadaki parayı geri düşer ve borcu tekrar "Bekliyor" durumuna getirir.
*   **Gider Silme:** Ödenmiş bir gider silindiğinde, kasadan çıkan para otomatik olarak hesaba geri iade edilir.

---

## 🔐 Yetkilendirme ve Roller

| Rol | Yetki Seviyesi | Yapabildikleri |
| :--- | :--- | :--- |
| **Admin (Yönetici)** | 🟢 Tam Yetki | İşlem ekleme, silme, faiz işletme ve bakiye onarma. |
| **Auditor (Denetçi)** | 🟡 Görüntüleme | Tüm defter kayıtlarını, faiz detaylarını ve kasa durumunu izleme. |

---

> [!TIP]
> **Filtreleme:** Üst kısımdaki Ay/Yıl filtresini kullanarak geçmiş dönemlere ait muhasebe kayıtlarına hızlıca ulaşabilir, "Tümü" seçeneği ile yıllık bazda döküm alabilirsiniz.