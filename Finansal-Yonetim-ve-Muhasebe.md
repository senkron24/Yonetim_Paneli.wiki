⚖️ Bütçe ve İşletme Projesi
Bu modül, sitenin gelecekteki giderlerini tahmin etmek ve bu giderlere dayanarak daire başı düşecek aidat miktarını yasal bir zeminde (İşletme Projesi) hesaplamak için kullanılır.
![alt text](https://raw.githubusercontent.com/senkron24/Yonetim_Paneli/refs/heads/main/budget_sample.png)
(Varsa görsel linkini buraya ekle)
📑 İşletme Projesi Nedir?
Kat Malikleri Kanunu'na göre yönetimin bir sonraki dönem için hazırladığı tahmini bütçedir. Sistemimiz bu süreci şu adımlarla yönetir:
1. Tahmini Gider Kalemleri
Bütçe hazırlarken sistemdeki mevcut gider kategorileri üzerinden yıllık tahminler girilir:
Personel Giderleri: Maaş, SGK ve kıdem tazminatı fonu.
Enerji Giderleri: Ortak alan elektrik, su ve doğalgaz.
Bakım Onarım: Asansör bakımı, havuz kimyasalları vb.
Beklenmedik Giderler: Acil durumlar için ayrılan %10'luk ihtiyat payı.
2. Otomatik Aidat Hesaplama
Sistem, girdiğiniz toplam yıllık gider tahminini şu formülle işler:
(Yıllık Toplam Gider / Daire Sayısı) / 12 Ay = Daire Başı Aylık Aidat
Bu sayede sitenin bütçe açığı vermemesi için gereken minimum aidat tutarı bilimsel olarak ortaya çıkar.
🚦 Bütçe Durumları (Statüler)
Bütçeler üç farklı aşamada takip edilebilir:
⚪ TASLAK (Draft): Hazırlık aşamasındaki bütçe. Üzerinde değişiklik yapılabilir.
🔵 GENEL KURUL ONAYLI: Toplantıda kabul edilmiş ancak henüz yürürlüğe girmemiş bütçe.
🟢 KESİNLEŞMİŞ (AKTİF): Şu an uygulanan, aidat tahakkuklarının dayandırıldığı resmi bütçe.
🖨️ Resmi Raporlama ve Yazdırma
Modülün en güçlü yanlarından biri Yazdırma (Print) özelliğidir.
Hazırlanan bütçe "Yazdır" butonuyla resmi bir belgeye dönüşür.
Belgenin altında Yönetim Kurulu Başkanı ve Divan Başkanı için imza alanları otomatik olarak oluşturulur.
Bu çıktı, apartman karar defterine yapıştırılmaya uygun formatta tasarlanmıştır.
🔐 Yetkilendirme
Yönetici (Admin): Yeni bütçe taslağı oluşturabilir, kalemleri düzenleyebilir ve bütçeyi onaylayarak kesinleştirebilir.
Denetçi (Auditor): Mevcut ve geçmiş bütçeleri, daire başı hesaplamaları ve kalem dağılımlarını şeffaf bir şekilde inceleyebilir ancak müdahale edemez.
[!IMPORTANT]
Yasal Uyarı: Bir bütçeyi "Kesinleşmiş" duruma getirmeden önce mutlaka kat malikleri kurulunda ibra edilmesi veya itiraz süresinin dolması beklenmelidir.
