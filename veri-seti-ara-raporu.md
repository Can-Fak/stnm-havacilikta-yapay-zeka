# Görev 1 — Veri seti hazırlık ara raporu

**3 Aralık 2026 · STNM · Nesne tespiti ve güvenli iniş**

## İnsan ve taşıt görüntüleri

VisDrone2019-VID veri setinde en az bir kullanılabilir insan veya taşıt etiketi içeren 24.198 eğitim karesi ve 2.846 doğrulama karesi sayıldı. Eğitimde 56, doğrulamada 7 video dizisi bulunuyor. İki bölüm arasında ortak dizi adı bulunmadı. Eğitim bölümü tek başına takımın istediği 10.000 kare eşiğini aşıyor. Aynı videonun ardışık kareleri bu sayıya dahildir.

## İniş alanı etiketleri

Roboflow üzerinde yayımlanan teknofest v1 veri seti iniş alanı örnekleri için incelendi. Kaynak veri setinin sınıf numaraları korundu. Eğitim için hazırlanan iki düzeltme, kaynak görüntü kimliği üzerinden izleniyor.

| Kaynak kare | Görsel bulgu | Uygulanan düzeltme | Eğitim etiketi dosyası |
|---|---|---|---:|
| DJI_0197-10 | Mavi UAP alt kenarda kısmen görünüyor. | UAP (5) → NUAP (2) | 3 |
| DJI_0211-30 | Kırmızı UAİ üst kenarda kesiliyor. Solundaki kişinin görünen kısmı etiketsiz. | UAI (4) → NUAI (1). Görünen insan için kutu eklendi. | 3 |

Altı dosya iki ayrı kaynak kareye karşılık geliyor. Düzeltmelerin ayrı eğitim klasöründe çekim başına üçer dosya olarak bulunduğu doğrulandı.

Değerlendirme için ayrılan dört çekimde toplam 186 aday kare bulunuyor. Bunların 37’sinde düzeltilmiş etiket dosyası, 149’unda kaynak etiket dosyası kullanılıyor. Bu sayım tek başına bütün etiketlerin görsel olarak doğrulandığını göstermiyor.

## Kalan çalışma

- Belirsiz mavi alan örneklerini (DJI_0196-303, DJI_0197-18 ve DJI_0197-47) inceleme kaydında tutmak ve karar verilene kadar eğitim seçimine almamak.
- Diğer iniş alanı örneklerinden farklı çekimleri kapsayan eğitim seçimini tamamlamak. İnsan, taşıt ve iniş alanı etiketlerini ortak eğitim şemasında eşlemek.
- Eğitim ve değerlendirme listelerini çekim bazında kontrol etmek, artırılmış kopyaları aynı bölümde tutmak ve kullanılacak son dosyaları kayıt altına almak.

Model eğitimi ve başarı ölçümü sonraki aşamadır.

## Veri kaynakları

- [VisDrone proje deposu](https://github.com/VisDrone/VisDrone-Dataset)
- [Roboflow teknofest v1 — solar-panel-oiuab](https://universe.roboflow.com/solar-panel-oiuab/teknofest-hypqb/dataset/1)
