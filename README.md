# STNM | Havacılıkta Yapay Zekâ

## Görev 1 — Nesne Tespiti ve Güvenli İniş

Bu projede hava görüntülerindeki taşıtları, insanları, Uçan Araba Park (UAP)
ve Uçan Ambulans İniş (UAİ) alanlarını tespit eden bir sistem geliştiriyorum.
Sistem ayrıca taşıtların hareket durumunu ve iniş alanlarının uygunluğunu
belirleyecek.

## Güncel durum

İnsan ve taşıt tespiti için VisDrone’da 24.198 etiketli eğitim karesi doğrulandı.
Güvenli iniş için üç çekimden 124 kare eğitim adayı olarak seçildi.
Sıradaki adım, etiketleri ortak biçime getirip ilk model eğitimini başlatmak.

- [Veri seti sonuç raporu](veri-seti-sonuc-raporu.md)
- [İniş alanı sınıf dağılımı](inis-sinif-dagilimi-124.csv)

## Veri seti incelemesi

1 Aralık 2026 tarihinde Roboflow `teknofest-hypqb` veri setinin v1 sürümünü
YOLOv8 biçiminde inceledim.

| Ölçüm | Sonuç |
|---|---:|
| Eğitim görüntüsü | 60.054 |
| Doğrulama görüntüsü | 4.586 |
| Hazır test görüntüsü | 0 |
| Etiket dosyası eksik görüntü | 0 |
| Dosya adına göre farklı kaynak sayısı | 24.603 |
| En az bir geçerli kutu içeren farklı kaynak adı | 22.883 |

Görüntü sayıları çoğaltılmış örnekleri içerir. Kaynak sayımında aynı dosya
adından üretilen kopyalar birlikte sayılmıştır. Geçerli kutu sayımında sınıf
numarası, etiket biçimi ve kutu koordinatları kontrol edilmiştir.

## Kaynaklar

- [TEKNOFEST Havacılıkta Yapay Zekâ Yarışması resmî reposu](https://github.com/TEKNOFEST-YARISMALAR/havacilikta-yapay-zeka-yarismasi)
- [Roboflow veri seti — teknofest-hypqb v1, CC BY 4.0](https://universe.roboflow.com/solar-panel-oiuab/teknofest-hypqb/dataset/1)
