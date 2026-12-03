# Görev 1 — İnsan ve taşıt verisinin kontrolü

3 Aralık 2026 tarihinde VisDrone2019-VID veri setinin eğitim ve doğrulama
bölümleri, havadan insan ve taşıt tespiti için incelendi.

| Bölüm | Video dizisi | Toplam kare | İnsan veya taşıt etiketi içeren kare |
|---|---:|---:|---:|
| Eğitim | 56 | 24.201 | 24.198 |
| Doğrulama | 7 | 2.846 | 2.846 |
| Toplam | 63 | 27.047 | 27.044 |

Sayımda yaya ve insan etiketleri insan sınıfına; otomobil, van, kamyon,
otobüs ve motosiklet etiketleri taşıt sınıfına eşlendi. Her kare, içerdiği
nesne sayısından bağımsız olarak kendi video dizisi içinde bir kez sayıldı.
Bisiklet ve üç tekerlekli araç etiketleri bu sayımın dışında bırakıldı.

Eğitim bölümünde tek başına 24.198 etiketli kare bulunması, takımın
belirlediği en az 10.000 kare hedefini karşılamaktadır. Eğitim ve doğrulama
klasörlerinde ortak video dizisi adına rastlanmadı. Sayılar video karelerini
ifade eder; ardışık kareler benzer sahneler içerebilir.

Bu kontrol insan ve taşıt tespitini kapsar. UAP ve UAİ alanlarının türü,
kutu konumu ve inişe uygunluk etiketleri ayrı veri kaynağında incelenmektedir.

Kaynak: https://github.com/VisDrone/VisDrone-Dataset
Sınıf kapsamı: TEKNOFEST 2026 Havacılıkta Yapay Zekâ Teknik Şartnamesi,
Tablo 2, s. 10.
