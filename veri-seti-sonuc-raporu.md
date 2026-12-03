# Görev 1 — Veri seti seçim raporu
STNM · Havacılıkta Yapay Zekâ · 3 Aralık 2026

## Amaç ve sonuç

Takımın ilk aşama hedefi, nesne tespiti ve güvenli iniş görevi için en az 10.000 örnek içeren veri kaynağı bulmak ve seçimi belgelemekti. VisDrone2019-VID eğitim bölümünde insan veya taşıt etiketi içeren 24.198 kare sayıldı. Bu sayı tek başına takımın nicelik hedefini karşılıyor. Yarışmaya özgü iniş alanları için ayrıca teknofest v1 kaynağından adaylar seçildi.

## İnsan ve taşıt verisi

| Bölüm | Video dizisi | Toplam kare | Kullanılabilir insan veya taşıt etiketi içeren kare |
|---|---:|---:|---:|
| Eğitim | 56 | 24.201 | 24.198 |
| Doğrulama | 7 | 2.846 | 2.846 |

Yerel kontrolde ortak eğitim ve doğrulama dizi adı, eksik dizi etiketi veya görüntüsü bulunamayan etiket kaydı saptanmadı. Sayım video kareleri üzerindendir. Aynı videodaki ardışık kareler birbirine benzeyebilir.

## İniş alanı seçimi

DJI_0196, DJI_0197 ve DJI_0211 çekimlerinden kaynak kare başına bir kopya seçildi. 193 aday görüntü ve karşılık gelen etiket dosyalarının yolları doğrulandı. Alanın görünürlüğü, kenardaki engel veya kaynak etiketinin gerekçesi konusunda yeniden inceleme gereken 69 kare ayrıldı. Kalan 124 kare eğitim adayı olarak kaydedildi.

| Çekim | Aday kare | UAP uygun | UAP uygun değil | UAİ uygun | UAİ uygun değil |
|---|---:|---:|---:|---:|---:|
| DJI_0196 | 58 | 40 | 9 | 23 | 23 |
| DJI_0197 | 20 | 10 | 10 | 13 | 7 |
| DJI_0211 | 46 | 0 | 0 | 7 | 39 |
| Toplam | 124 | 50 | 19 | 43 | 69 |

Sütunlar ilgili etiketi içeren kare sayısını gösterir. Aynı kare iki farklı alan içerebilir. En az temsil edilen durum olan uygun olmayan mavi UAP örneklerinin 10’unda alan kadrajdan taşmaktadır, 6’sında dallar alanı örtmektedir, 3’ünde kişi alanın kenarıyla örtüşmektedir. Bu 19 kare içinde açık bir taşıt engeli örneği görülmedi.

## Etiket denetimi ve değerlendirme

Görsel incelemede kadrajdan taşan alanların uygunluk etiketleri ve eksik veya yanlış insan kutuları için düzeltmeler yapıldı. Örneğin DJI_0211-31 karesinde üst kenardaki kısmi insan için kutu eklendi ve yerdeki bir nesneye verilmiş insan kutusu kaldırıldı. Güncel dosya yolları yerel v4 aday listesinde kayıtlıdır. 124 adayın insan ve taşıt kutuları önizlemede incelendi. Özellikle küçük nesneler için ayrıntılı kontrol sürmektedir.

DJI_0121, DJI_0123, DJI_0126 ve DJI_0128 çekimlerinden 186 kare değerlendirme adayı olarak ayrı tutuldu. Bu grupta 37 düzeltilmiş ve 149 kaynak etiket dosyası bulunuyor. Nihai değerlendirmeden önce benzer sahneler ve bölümler arası veri örtüşmesi ayrıca kontrol edilecektir.

## Model eğitimine geçiş

Seçim ve sayım tamamlandı. İlk eğitim çalıştırmasından önce nesne sınıfları modelin okuyacağı ortak biçime eşlenecek, iniş uygunluğu bilgisi korunacak ve seçilen görüntü–etiket çiftleri veri yükleyicisiyle sınanacaktır. Eğitim sonuçları, hız ve başarı ölçümleri eğitim ve test aşamalarında raporlanacaktır.

## Veri kaynakları

- [VisDrone2019-VID proje deposu](https://github.com/VisDrone/VisDrone-Dataset)
- [Roboflow Universe, solar-panel-oiuab, teknofest v1](https://universe.roboflow.com/solar-panel-oiuab/teknofest-hypqb/dataset/1)
