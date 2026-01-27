# 💸 Finansal Yönetim ve Muhasebe

Sitenin tüm gelir-gider akışının, kasa hesaplarının ve aidat dağıtımlarının yönetildiği merkezdir.

## ⚡ Toplu Borçlandırma (Aidat Dağıtımı)

Her ay yüzlerce daireye tek tek borç girmek yerine, "Toplu Borçlandırma" modülü ile saniyeler içinde tüm siteyi borçlandırabilirsiniz.

1.  **Hedef Seçimi:** Borcu kime yansıtacaksınız?
    * 🏢 **Tüm Site:** Aidat gibi genel giderler için.
    * 🏙️ **Blok Bazlı:** Sadece A Blok asansör tamiri gibi durumlarda.
2.  **Kategori ve Tutar:** Gider türünü (Aidat, Demirbaş, Yakıt) ve tutarı belirleyin.
3.  **Çoklu Ay Seçimi:** İsterseniz Ocak'tan Aralık'a kadar **12 aylık aidatı tek seferde** yansıtabilirsiniz. Sistem her ay için ayrı bir işlem kaydı oluşturur.

> **Otomatik Kontrol:** Sistem, mükerrer kaydı önler. Eğer bir daireye o ayın aidatı zaten girilmişse, tekrar borçlandırmaz.

---

## 🧾 Muhasebe ve İşlem Kayıtları

`Muhasebe` sayfası, sitedeki tüm finansal hareketlerin (Giren/Çıkan) dökümüdür.

![Muhasebe Ekranı](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/main/images/image_30ee99.png)
*(Yukarıdaki alana `image_30ee99.png` görselini ekleyin)*

* **Renkli Etiketler:** Gelirler (Aidat, Demirbaş) sarı, Giderler (Fatura, Tamirat) kırmızı, Tahsilatlar yeşil etiketle gösterilir.
* **Faiz İşle (Gecikme Zammı):** Tek tuşla, vadesi geçen ve ödenmeyen aidatlara belirlenen oranda (Örn: %5) gecikme faizi uygular.
* **Bakiyeleri Onar:** Sistemdeki olası tutarsızlıkları tarar ve kasa bakiyelerini işlem geçmişine göre yeniden hesaplar.

---

## 🏦 Kasa ve Banka Hesapları

Sitenin nakit ve banka varlıklarını sınırsız sayıda hesap açarak yönetebilirsiniz.
* **Nakit Kasa:** Elden alınan paraların tutulduğu hesap.
* **Banka Hesapları:** IBAN ve Şube bilgileriyle kaydedilen hesaplar.
* **Devir Bakiyesi:** Geçen yönetimden veya yıldan devreden paraları "Açılış Bakiyesi" olarak girebilirsiniz.

---

## 📊 Raporlar ve Analiz

Yönetimin hesap verebilirliğini sağlayan detaylı rapor ekranıdır.

* **Genel Özet:** Kasa, Alacaklar ve Borçların net durumunu gösterir.
* **Borçlu Listesi:** Hangi dairenin/dükkanın ne kadar borcu olduğunu, borcun detaylarıyla (Aidat mı, Yakıt mı?) birlikte listeler.
* **Kasa Ekstresi:** Belirli iki tarih arasındaki tüm para giriş-çıkışlarını kronolojik olarak döker.

![Raporlar Özeti](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/main/images/image_2eb025.png)
*(Yukarıdaki alana `image_2eb025.png` görselini ekleyin)*