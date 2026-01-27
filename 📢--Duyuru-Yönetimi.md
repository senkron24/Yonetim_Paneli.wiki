Duyuru sistemi, site yönetimi ile sakinler arasındaki iletişimi dijitalleştiren ve hızlandıran en kritik araçtır. Sadece bir ilan panosu değil, aynı zamanda tüm sakinlere anlık ulaşan bir **Toplu Mesajlaşma (Broadcast)** merkezidir.

![Duyuru Yönetimi Ekranı](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/announcements_sample.png)

## 📲 Akıllı WhatsApp Entegrasyonu

Sistemin en güçlü özelliği, yayınlanan her duyurunun eş zamanlı olarak tüm sakinlerin telefonuna WhatsApp üzerinden iletilmesidir. 

*   **Otomatik Formatlama:** Duyurular WhatsApp'a özel formatta (Başlıklar kalın `*`, tarih ve imza eklenmiş şekilde) gönderilir.
*   **Toplu Gönderim Kuyruğu:** Sistem, rehberdeki tüm sakinleri (rolü `user` olan ve telefonu kayıtlı kişiler) otomatik olarak tarar.
*   **Performans Koruması:** Toplu gönderim sırasında sunucunun yorulmaması için `set_time_limit(300)` (5 dakikalık çalışma izni) ve mikro-bekleme (`usleep`) mekanizmaları kullanılarak mesajların sağlıklı iletilmesi sağlanır.

---

## 🛠️ Duyuru Yayınlama ve Yönetimi

### 1. Yeni Duyuru Oluşturma
*   **Başlık:** Duyurunun ana konusu (Örn: "Su Kesintisi", "Genel Kurul Toplantısı").
*   **Mesaj:** Sakinlere iletilmek istenen detaylı metin. 
*   **Yayınla ve Gönder:** Bu butona basıldığında işlem iki aşamalı gerçekleşir:
    1.  Duyuru veritabanına kaydedilir (Panelde görünmesi için).
    2.  WhatsApp API tetiklenerek rehberdeki herkese mesaj atılır.

### 2. Duyuru Arşivi
*   Geçmişe dönük tüm duyurular tarih ve saat bazlı olarak listelenir.
*   Hatalı veya süresi geçmiş duyurular listeden kaldırılabilir.

---

## 🔐 Güvenlik ve Rol Yönetimi

Sistem, duyuru yayınlama yetkisini sadece en üst düzeye tanımlamıştır:

| İşlem | Admin (Yönetici) | Auditor (Denetçi) |
| :--- | :---: | :---: |
| Duyuru Oluşturma | ✅ | ❌ |
| WhatsApp Yayını | ✅ | ❌ |
| Duyuru Silme | ✅ | ❌ |
| Geçmişi Görüntüleme | ✅ | ✅ |

*   **CSRF Koruması:** Duyuru yayınlama ve silme işlemleri, oturum güvenliğini sağlayan özel tokenlar (CSRF) ile korunmaktadır.
*   **Denetçi Modu:** Denetçiler sadece yayınlanan duyuruları ve tarihlerini görebilir; sistemi etkileyecek bir işlem yapamazlar.

---

## 🚀 Teknik Özellikler
*   **Responsive Tasarım:** Yönetici, acil bir durumu cep telefonu üzerinden panelden yayınlayarak tüm siteye anında WhatsApp mesajı gönderebilir.
*   **Performans:** `usleep(20000)` ayarı ile mesajlar arasına saniyenin küçük bir parçası kadar boşluk konularak spam filtrelerine yakalanma riski minimize edilmiştir.

---

> [!TIP]
> **WhatsApp Notu:** Mesajların başarılı gitmesi için sakinlerin telefon numaralarının ülke koduyla birlikte (Örn: 905XXXXXXXXX) kaydedilmiş olması önerilir.

> [!IMPORTANT]
> **Uyarı:** "Yayınla" butonuna basıldığı anda geri dönüş yoktur; mesajlar tüm sakinlerin telefonuna saniyeler içinde ulaşmaya başlar. Lütfen mesaj içeriğini kontrol ederek onaylayın.