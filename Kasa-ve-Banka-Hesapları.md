## 🏦 Kasa & Banka Hesapları

Kasa ve Banka modülü, sitenin tüm nakit varlıklarını (TL, USD, EUR) merkezi bir noktadan yönetmenizi sağlar. Sistem, fiziksel kasalarınız ile banka hesaplarınızı birbirinden ayırarak gerçek zamanlı bakiye takibi yapar.

![Kasa ve Banka Yönetimi](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/accounts_sample.png)

## 💳 Hesap Türleri ve Yönetimi

Sistem iki temel hesap türünü destekler:

1.  **💵 Nakit Kasa:** Yönetim ofisindeki fiziksel nakit mevcudunu temsil eder. (Örn: Merkez Kasa, Küçük Kasa)
2.  **🏛️ Banka Hesabı:** Bankalardaki vadesiz hesapları temsil eder. Banka hesapları için **IBAN** ve **Şube Adı** gibi ek bilgiler tanımlanabilir.

---

## 📊 Bakiye Hesaplama Mantığı

Sistem, hesap bakiyelerini veritabanında dinamik olarak takip eder. Her bir hesap kartı üzerinde şu veriler anlık olarak gösterilir:

*   **Açılış Bakiyesi (Devir):** Hesabın sisteme tanımlandığı andaki (geçmiş dönemden devreden) başlangıç tutarıdır.
*   **Giren (+):** O hesaba yapılan tüm tahsilat ve gelirlerin toplamıdır.
*   **Çıkan (-):** O hesaptan yapılan tüm gider ve maaş ödemelerinin toplamıdır.
*   **Güncel Bakiye:** `Açılış Bakiyesi + Giren - Çıkan` formülüyle elde edilen net paradır.

> [!TIP]
> **Çoklu Para Birimi Desteği:** Sistem sadece TL değil, USD ve EUR hesaplarını da destekler. Ancak "Toplam Varlık" kartı, sadece TL cinsinden olan varlıkların toplamını göstererek karmaşayı önler.

---

## 🛠️ Temel Özellikler

*   **Yeni Hesap Ekleme:** Hesap türü, para birimi ve açılış bakiyesi girilerek saniyeler içinde yeni hesap tanımlanabilir.
*   **IBAN Kopyalama:** Banka hesapları için tanımlanan IBAN numaraları, yönetim kolaylığı için "tıkla-kopyala" (font-monospace) formatında gösterilir.
*   **İstatistiksel İzleme:** Her hesap kartı, o hesaba giren ve çıkan toplam parayı ayrı ayrı raporlar.

---

## 🛡️ Veri Güvenliği ve Silme Kuralları

Sistem, finansal verilerin silinerek muhasebe bütünlüğünün bozulmasını engellemek için şu korumayı içerir:

> [!IMPORTANT]
> **Silme Koruması:** Eğer bir hesap üzerinde daha önceden yapılmış tek bir işlem hareketi (gelir veya gider) bile varsa, o hesap **SİLİNEMEZ**. Bu durumda sistem hata uyarısı vererek kayıtların korunmasını sağlar. Silme işlemi sadece hiç işlem görmemiş hatalı hesaplar için mümkündür.

---

## 🔐 Yetkilendirme ve Roller

| Rol | Yetki Seviyesi | İşlem Yetkisi |
| :--- | :--- | :--- |
| **Admin (Yönetici)** | 🟢 Tam Yetki | Hesap açabilir, güncelleyebilir ve (işlem yoksa) silebilir. |
| **Auditor (Denetçi)** | 🟡 Görüntüleme | Tüm hesap bakiyelerini ve giren/çıkan istatistiklerini izleyebilir. |

---

### Teknik Not:
Kod içerisinde `PDOException` yakalama mekanizması kullanılmıştır. Veritabanı seviyesinde bir hata (Örn: mükerrer hesap adı) oluşması durumunda kullanıcıya anlaşılır hata mesajları gösterilir.