# 💰 Cari Hesap ve Akıllı Detay Yönetimi

Her sakinin kendine ait finansal karnesidir. Borçlar, ödemeler, gecikme faizleri ve kalan bakiyeler burada şeffaf bir şekilde listelenir.

## 📊 Akıllı Bakiye Sistemi

Sistem, klasik muhasebe programlarından farklı olarak **"Akıllı Eşleştirme" (FIFO)** yapar.
* Eğer sakin parça parça ödeme yapıyorsa, sistem bu ödemeleri en eski borçtan başlayarak kapatır.
* Ekstrenin en altında bulunan **Durum Kartı**, sakinin güncel durumunu gösterir:
    * 🔴 **Kırmızı:** Borçlu (Ödeme yapması gerekiyor)
    * 🟢 **Yeşil:** Alacaklı (Fazla ödemesi var, sonraki aydan düşülecek)
    * 🔘 **Gri:** Borcu Yok (Hesap dengede)

![Borç Listesi ve Etiketler](image_24a8b7.png_LINKINI_BURAYA_YAPISTIR)
*(Yukarıdaki `image_24a8b7.png` görselini buraya ekleyin - Etiketlerin göründüğü güzel bir örnek)*

---

## 🧾 Dijital Makbuz ve Tahsilat

Kağıt israfına son! Tahsilat süreçleri tamamen dijitalleştirilmiştir.

### 1. Tahsilat Ekleme (Ödeme Alma)
"Tahsilat Gir" butonuna tıkladığınızda:
* Ödemenin hangi kasaya (Nakit/Banka) gireceğini seçersiniz.
* Tutar ve açıklama girersiniz.
* İşlem onaylandığında sakinin bakiyesinden anında düşer ve kasa bakiyesi artar.

### 2. Tek Tuşla Makbuz Gönderimi
Yapılan her tahsilatın yanında bulunan butonlar sayesinde:
* **WhatsApp İkonu:** Sakinin telefonuna, indirilebilir PDF linki içeren dijital bir makbuz mesajı gönderir.
* **Yazıcı İkonu:** Klasik A4 veya Termal yazıcı çıktısı almak için resmi formatta makbuz oluşturur.

---

## 📋 Ekstre Tablosunu Okuma

Tabloda her işlem satırı kategorisine göre renklendirilmiştir ve detaylandırılmıştır:

* **Sarı Etiketler (Aidat, Demirbaş vb.):** Site sakinine tahakkuk ettirilen borçlardır. Üzerinde borcun türü yazar.
* **Yeşil Satırlar:** Sakinin yaptığı ödemelerdir.
* **Kırmızı Tarih:** Vadesi geçmiş ve ödenmemiş borçları gösterir.

> **Güvenlik Notu:** Gönderilen dijital makbuz linkleri **şifreli (token)** yapıdadır. Linki sadece sakin ve yönetici görüntüleyebilir, dışarıdan erişilemez.