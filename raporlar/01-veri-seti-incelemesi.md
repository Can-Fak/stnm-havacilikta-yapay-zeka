# Görev 1 — Veri Seti İncelemesi

**İnceleme tarihi:** 1 Aralık 2026

## Amaç ve veri kaynağı

STNM ekibinin belirlediği en az 10.000 görüntü hedefini kontrol etmek ve veri
setinin nesne tespiti ile güvenli iniş görevini ne ölçüde kapsadığını incelemek
için Roboflow üzerindeki `teknofest-hypqb` veri setinin v1 sürümünü kullandım.
Seti, havadan çekilmiş görüntülerde insan, taşıt, UAP ve UAİ alanlarına ait
nesne kutuları içermesi nedeniyle seçtim. Etiketleri YOLOv8 biçiminde indirdim.

## Görüntü ve etiket kontrolü

| Ölçüm | Sonuç |
|---|---:|
| Eğitim görüntüsü | 60.054 |
| Doğrulama görüntüsü | 4.586 |
| Hazır test görüntüsü | 0 |
| Toplam görüntü | 64.640 |
| Aynı adlı etiket dosyası eksik olan görüntü | 0 |
| Sıfır baytlık etiket dosyası | 4.372 |

Çoğaltılmış görüntüler aynı kaynak kareden üretilebildiği için dosya adlarının
`.rf.` öncesindeki bölümünü kullanarak sayımı tekrarladım. Eğitimde 20.017,
doğrulamada 4.586 farklı kaynak adı buldum. İki bölümde ortak kaynak adına
rastlamadım.

Toplam 24.603 farklı kaynak adının 22.883’ünde en az bir geçerli nesne kutusu
bulundu. Böylece kaynak adına göre yapılan sayım, 10.000 hedefini karşıladı.
Aynı görüntünün farklı adlarla kaydedilmiş olma ihtimali ayrıca incelenecek.

## Sınıf dağılımı

| Veri seti etiketi | Geçerli kutu | Etiketi içeren farklı kaynak adı |
|---|---:|---:|
| Insan | 221.914 | 11.265 |
| Tasit | 523.274 | 18.470 |
| UAP | 1.512 | 918 |
| NUAP | 877 | 613 |
| UAI | 1.863 | 967 |
| NUAI | 873 | 645 |

Bir kare birden fazla sınıf içerebilir. Kutu sayıları çoğaltılmış görüntüleri
de kapsar. Toplam 750.313 kutuyu etiket biçimi, sınıf numarası ve koordinatlar
açısından kontrol ettim. Hatalı satır veya belirlenen toleransı aşarak görüntü
sınırlarının dışına taşan kutu bulunmadı.

## Görev açısından değerlendirme

- Dört iniş alanı etiketinde toplam 5.125 kutu var. Bunlar tüm kutuların
  yaklaşık %0,68’ini oluşturuyor. Model testinde iniş alanlarının başarısı
  sınıf bazında ayrıca raporlanacak.
- İncelenen bir `NUAI` örneğinde kırmızı ambulans iniş alanının üzerinde
  ayrıca etiketlenmiş bir kişi görüldü. Bu örnek, inişe uygun olmayan bir
  alanla tutarlı. `N` önekinin kullanımı farklı çekimlerde de kontrol edilecek.
- İncelenen örnek karede dört taşıtın kutusu vardı. Hareketli veya hareketsiz
  olduklarını belirten bir alan bulunmadı. Hareket değerlendirmesi için sıralı
  kareler ve doğrulanmış hareket etiketleri gerekecek.
- Veri setinde hazır test görüntüsü bulunmuyor. Eğitimden önce, aynı uçuşun
  benzer karelerinin eğitim ve teste dağılmasını önleyecek bir ayrım yapılacak.

## Kaynaklar

1. [Roboflow — teknofest-hypqb v1, CC BY 4.0](https://universe.roboflow.com/solar-panel-oiuab/teknofest-hypqb/dataset/1)
2. [TEKNOFEST — Havacılıkta Yapay Zekâ Yarışması resmî reposu](https://github.com/TEKNOFEST-YARISMALAR/havacilikta-yapay-zeka-yarismasi)
