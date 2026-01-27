# 📦 Demirbaş ve Envanter Takibi

Demirbaş modülü, sitenize ait tüm taşınır varlıkların (el aletleri, temizlik makineleri, jeneratörler, mobilyalar vb.) kayıt altına alınmasını, mali değerlerinin izlenmesini ve personele/sakinlere zimmetlenmesini sağlar.

![Demirbaş Yönetimi Ekranı](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/fixtures_sample.png)

## 📊 Envanter İstatistikleri

Sistem, envanterin sağlığını üç ana metrik üzerinden anlık olarak hesaplar:
*   **🔵 Toplam Envanter:** Sistemdeki tüm ürünlerin toplam adet sayısı.
*   **🟢 Toplam Mali Değer:** Tüm demirbaşların alış fiyatları üzerinden hesaplanan güncel toplam varlık değeri.
*   **🔴 Arızalı / Bakımda:** Şu an kullanılabilir durumda olmayan, tamir bekleyen ürün sayısı.

---

## 🛠️ Demirbaş Kayıt ve Takip Detayları

Bir demirbaş kaydedilirken sadece ismi değil, yaşam döngüsü için gerekli tüm veriler tutulur:

*   **🔍 Kimlik Bilgileri:** Ürün adı, açıklama ve garanti takibi için kritik olan **Seri Numarası**.
*   **📍 Konum Takibi:** Ürünün fiziksel olarak nerede bulunduğu (Örn: A Blok Depo, Güvenlik Kulübesi).
*   **💰 Satın Alım Detayları:** Satın alma tarihi, birim fiyatı ve ürünün tedarik edildiği **Firma (Tedarikçi)** bilgisi.

---

## 🤝 Zimmet Sistemi (Assignment)

Envanterdeki ürünler, sorumluluk bilincini artırmak amacıyla sisteme kayıtlı kişilere atanabilir:
*   **Personel Zimmeti:** Temizlik makineleri veya el aletleri gibi ürünler ilgili personelin üzerine kaydedilir.
*   **Sakin Zimmeti:** Ortak kullanım alanlarındaki anahtarlar veya geçici verilen ekipmanlar daire sakinlerine zimmetlenebilir.
*   **Görsel Ayrım:** Sistem, zimmet listesinde personeli (Sarı İkon) ve sakinleri (Mavi İkon) otomatik olarak ayrıştırır.

---

## 🚦 Durum ve Yaşam Döngüsü

Demirbaşların güncel kullanılabilirlik durumları renk kodlu badge'ler ile takip edilir:
*   ✅ **Sağlam:** Kullanıma hazır, aktif envanter.
*   🛠️ **Tamirde / Arızalı:** Bakım sürecinde olan, geçici olarak kullanım dışı.
*   ⚫ **Kayıp / Hurda:** Envanterden çıkan ancak kaydı geçmiş amaçlı tutulan ürünler.

---

## 🔐 Yetkilendirme ve Roller

| Rol | Yetki Seviyesi | İşlem Yetkisi |
| :--- | :--- | :--- |
| **Admin (Yönetici)** | 🟢 Tam Yetki | Envanter ekleme, zimmetleme, durum güncelleme ve silme. |
| **Auditor (Denetçi)** | 🟡 Görüntüleme | Envanter listesini, mali değerleri ve zimmet durumlarını izleme. |

---

> [!TIP]
> **Tedarikçi Entegrasyonu:** Eğer bir ürün arızalanırsa, demirbaş detayındaki "Tedarikçi" bilgisine bakarak garanti işlemleri veya teknik servis için ilgili firma ile hızlıca iletişime geçebilirsiniz.

> [!IMPORTANT]
> **Mali Değer Notu:** Toplam mali değer, `Alış Fiyatı * Adet` formülü ile hesaplanır. Envanterden silinen ürünler bu maliyet toplamından otomatik olarak düşülür.