# İstanbul Ev Fiyatı Tahmini

Satılık konut ilanlarından bir evin fiyatını özelliklerine bakarak tahmin eden bir model.

> **Durum:** İlk sürüm. Veri temizliği, özellikler, iki model ve hata analizi tamam.

## Veri

- Kaynak: [Kaggle – House Price Dataset](https://www.kaggle.com/datasets/aselasel/house-price-dataset). Bir emlak ilan sitesinden Mart 2022'de toplanmış, ön işleme yapılmamış ilan verisi.
- İstanbul'un 39 ilçesinden 25.155 satılık konut ilanı, 37 sütun.
- İlanların son güncellenme tarihi Eylül 2021 ile Mart 2022 arasında; fiyatlar o dönemin fiyatları.

## Veri temizliği

Her madde aynı sırayı izliyor: sorun ne, ne yaptım, düzeldiğini nasıl anladım.

- **Fiyat:** Fiyatlar `3,100,000TL` biçiminde metin olarak geliyor. 1333 ilanda sitedeki indirim rozetinin metni fiyata yapışmış: `34,550,000TLarrow_downward%3`. Sondaki `%3` indirim oranı, fiyatın parçası değil. Bu yüzden `TL`'den önceki kısmı alıp virgülleri sildim ve sayıya çevirdim. İki biçim için de test yazdım.
- **Metrekare** (brüt, net, hol, WC, banyo, balkon): Değerler `160 m2` biçiminde metin. Burada nokta ondalık değil, binlik ayırıcı: `2.250 m2` aslında 2250 m². Doğrudan sayıya çevrilince 2,25 m² okunuyor; bu, brüt alanda 246, net alanda 140 ilanı etkiliyor. Noktaları silip çevirdim. Noktalı 387 değerin hepsinde noktadan sonra tam üç rakam geldiğini kontrol ettim, yani ondalıklı metrekare yok. İlk versiyonumda bu hata vardı ve 105 ilanda net alan brütten büyük görünüyordu; düzeltmeden sonra hiç yok.
- **Tekrar eden satırlar:** Veride birebir aynı 171 satır vardı. Aynı ilanın bir kopyası eğitim, diğeri test verisine düşerse model cevabı önceden görmüş olur ve başarısı olduğundan iyi görünür. Hepsini attım; ardından tekrar eden satır kalmadığını kontrol ettim.
- **Aykırı değerler:** Üç kural koydum:
  1. Brüt m² fiyatı 1.000–150.000 TL dışında kalan 160 ilan. Bunlar 120 m²'lik bir eve 16 milyar TL gibi giriş hataları.
  2. Brüt alanı netin 3 katından büyük 138 ilan. Bunlarda alanlardan biri yanlış girilmiş (73 m² net, 9720 m² brüt gibi).
  3. Brüt alanı 1.000 m²'den büyük 219 ilan. Bir kısmı 1 oda ya da 2+1 gibi alanla çelişen hatalı girişler, bir kısmı gerçek büyük mülkler; modeli 1.000 m²'ye kadar konutla sınırladım.

  Bazı ilanlar birden fazla kurala takıldığı için üçü birlikte 438 ilanı (%1,8) attı; geriye 24.546 ilan kaldı. Fiyat ile brüt metrekare arasındaki korelasyon temizlikten önce 0,03'tü, sonra 0,62'ye çıktı: aradaki ilişki aykırı değerler yüzünden görünmüyordu.
- **Bina ilanları:** 426 ilan tek bir konut değil, bütün bir binanın satışı. Bunların çoğunda oda ve banyo alanları boş geçilmiş ("1 Oda", banyo "Yok"). Model tek bir evin fiyatını tahmin ettiği için hepsini attım; geriye 24.120 ilan kaldı.

## Özellikler

Modele dokuz sütun giriyor. Fiyat ve fiyattan türeyen hiçbir sütun girmiyor; bunu notebook'ta bir test kontrol ediyor.

- **Oda ve salon:** `2+1`, `2.5+1`, `1 Oda`, `8+ Oda`, `Stüdyo` biçimlerini iki sayıya ayırdım. `2.5+1`'deki nokta ondalık, silinmiyor. Stüdyo 1+0 sayılıyor. "8+ Oda"da alt sınırı (8) aldım.
- **Boş salon ve banyo:** "1 Oda", "5 Oda", "8+ Oda" ilanlarında salon sayısı yazmıyor (181 ilan). 39 ilanda banyo "Yok" yazıyor, ama bunlar 135 m²'lik 3+1 gibi normal evler, yani alan boş bırakılmış. İkisini de 0 değil boş sayıp, aynı oda sayısındaki evlerde en sık görülen değerle doldurdum. 8+ odalı evlerin hiçbirinde salon yazmadığı için onlara en yakın grup olan 7 odalılara baktım.
- **Bina yaşı:** Değerler `0 (Yeni)`, `1`–`4`, `5-10`, `11-15`, `16-20`, `21 Ve Üzeri` biçiminde. Aralıklarda orta noktayı (5-10 → 7,5), üst sınırı olmayanlarda alt sınırı (21 ve üzeri → 21) aldım.
- **Binanın kat sayısı:** Zaten sayı, boş değer yok. 30 katta bir yığılma var (804 ilan); baktım, çoğu Sarıyer'deki birkaç büyük kule projesinin ilanları, yani gerçek veri.
- **Isıtma:** 15 farklı değeri 6 gruba indirdim (Kombi, Merkezi, Yerden, Soba, Yok, Diğer). Birkaç ilanlık tiplerden model bir şey öğrenemez.
- **Emlak tipi:** Adresten çıkardım ve 14 tipi 6 gruba indirdim (Daire, Residence, Villa, Müstakil, Yalı ve Köşk, Diğer). Köşk ve yalıları ayrı tuttum, çünkü medyan fiyatları 13-52 milyon TL; Daire'nin medyanı 1,2 milyon.
- **İlçe:** 39 ilçe, temiz, olduğu gibi kullandım.
- **Brüt metrekare:** Temizlenmiş haliyle.

Yazı sütunlarını (ilçe, ısıtma, emlak grubu) 0/1 sütunlarına çevirdim; modelin girdisi 24.120 satır ve 54 sütun.

## Model

- Veriyi %80 eğitim (19.296 ilan), %20 test (4.824 ilan) olarak ayırdım. Model test verisini eğitim sırasında hiç görmüyor.
- İki model denedim: kıyas çizgisi olarak doğrusal regresyon, güçlü model olarak varsayılan ayarlarla Random Forest.
- İki ölçü kullandım:
  - **Ortalama mutlak hata (MAE):** Model ortalama kaç TL yanılıyor.
  - **Medyan yüzde hata:** Her ev için |tahmin − gerçek| / gerçek × 100, sonra bunların medyanı. 1 milyonluk evde 100 bin TL yanılmakla 20 milyonluk evde 100 bin TL yanılmak farklı şeyler; yüzde hata bunu dengeliyor.

## Sonuç

| Model | MAE | Medyan yüzde hata |
|---|---|---|
| Doğrusal regresyon | 1.628.104 TL | %60,9 |
| Random Forest | 864.136 TL | %19,9 |

Doğrusal regresyon her ek metrekareye her ilçede aynı değeri veriyor (yaklaşık 37 bin TL). Oysa metrekare fiyatı Esenyurt'ta 5 bin, Beşiktaş'ta 47 bin TL civarında. Random Forest önce ilçeye, sonra metrekareye bakan ağaçlarla bu farkı yakaladığı için medyan yüzde hatayı %61'den %20'ye indirdi. Doğrusal regresyon test evlerinin 807'sine eksi fiyat bile tahmin etti; Random Forest hiçbirine etmedi.

MAE'nin 864 bin TL gibi büyük görünmesinin sebebi birkaç milyon TL'lik evler: en pahalı %10'luk dilim toplam hatanın yarısını üretiyor, ama yüzde olarak model orada da diğer evlerdeki kadar (%21) yanılıyor.

### Modelin en çok yanıldığı evler

- **Yüzde olarak:** En çok yanıldığı on evin hepsinde model gerçek fiyattan yüksek tahmin etti. Bu evlerin metrekare fiyatı ilçelerinin normalinin %10-50'si kadar. Muhtemelen imar sorunu ya da yıkılacak bina gibi, modelin göremediği özel durumları var; model bu evleri normal bir ev gibi değerlendirdiği için yüksek tahmin ediyor.
- **Neden hep yüksek tahmin:** Model düşük tahmin ettiğinde yüzde hata en fazla %100 olabilir (eve 0 TL demek). Yüksek tahminde sınır yok. Bu yüzden yüzde hataya göre sıralayınca listenin başı hep yüksek tahminlerle doluyor; bu modelin değil, ölçünün özelliği.
- **TL olarak:** Model çok pahalı evlerde çuvallıyor. Üsküdar'daki 132 milyonluk bir yalıya 40 milyon dedi. Eğitim verisindeki 19.296 evden yalnızca 58'i 50 milyon TL ve üstünde; Random Forest benzer evlerin ortalamasını aldığı için bu kadar uca ulaşamıyor.

## Bildiğim eksikler

- Fiyatlar 2021-2022'ye ait. Aradaki enflasyon yüzünden model bugünkü fiyatları tahmin etmek için kullanılamaz.
- Fiyatlar ilanlarda istenen fiyatlar, gerçekleşen satış fiyatları değil.
- Veride tapu durumu, hasar ya da imar bilgisi yok. Bu yüzden normalinden çok ucuz satılan evleri model açıklayamıyor.
- Çok pahalı evlerden az örnek var; model test verisinde 20 milyon TL ve üstündeki 76 evin 60'ını düşük tahmin etti.
- İlanların beşte biri (%20,5) bina yaşında "5-10" aralığında; model bu evlerin 5 mi 10 mu yaşında olduğunu ayırt edemiyor.
- Boş salon ve banyoları eğitim/test ayrımından önce, bütün veriye bakarak doldurdum. Doldururken fiyata bakmadığım için tahmin edilen şey sızmıyor, ama en titiz yol bu değerleri yalnızca eğitim verisinden hesaplamak olurdu.
- Metrekare temizliği bu verinin biçimine göre yazıldı. Ondalıklı metrekare içeren bir veride kontrol hata verir.
- Aykırı değer kurallarından biri fiyatı kullanıyor. Yeni bir ilanın fiyatı bilinmediği için bu kural tahmin sırasında uygulanamaz.
- Random Forest varsayılan ayarlarla çalışıyor; ayar denemesi yapmadım.
- İlan tarihi ve mahalle bilgisi kullanılmıyor.
