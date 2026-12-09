# Sözün Krallıkları — Test ve doğrulama

## Oyun testleri

| WebKitGTK tarayıcısında yapılan kontrol | Sonuç |
|---|---|
| Soru bankası | 240 benzersiz kimlik. 5, 6, 7 ve 8. sınıfların her birinde 20 kolay, 20 orta ve 20 zor soru var. |
| Cevap anahtarları | 240 sorunun tamamında doğru seçenek, sıralama veya eşleştirme oyun tarafından kabul edildi. 168 dört seçenekli soruda A, B, C ve D konumlarına 42’şer doğru cevap düşüyor. |
| Yerleşim | 1366×768 çözünürlükte 240 sorunun her birinde panel joker çubuğunun üzerinde kaldı. 1920×1080 çözünürlükte eşleştirme ekranı da kaydırma gerektirmedi. |
| Ders akışı | Yeni oyun, yanlış yanıt, sürenin dolması, süresiz oyun, altı joker, yetersiz kristal, hazine, beraberlik, ek tur ve rapor üretimi denendi. |
| Öğretmen paneli | Panel açıkken süre durdu. Puan ve kristal düzenleme, soru ekleme, düzenleme, silme, JSON içe aktarma ve aynı dosyanın tekrar içe aktarılması denendi. |
| Devam etme ve çıktı | Sayfa yeniden yüklendiğinde soru ve takım korundu. Sonuç raporu ve CSV içeriği üretildi. |
| Çevrimdışı kullanım | Yerel HTML dosyası web sunucusu olmadan açıldı. Oyun başlatıldı, sıra değişti, ilerleme kaydedildi. |

Fiziksel akıllı tahta, parmakla dokunma, yazıcı çıktısı ve Chrome, Edge, Firefox'un ayrı sürümleri test edilmedi. Zorluk etiketlerinin öğrencilerin gerçek başarı oranlarıyla uyumu ölçülmedi.

## Düzeltilen maddeler

- 7-1-8 numaralı eşleştirmede yakın anlamlı iki deyim farklı çiftler gerektiriyordu. “Kılı kırk yarmak” yerine “kulak ardı etmek” kondu.
- 7-6-4 numaralı soruda yüzücünün düzenli çalışması iki atasözüne uyuyordu. Yeni örnek, çalışıp kazandığı parayla okul ihtiyaçlarını karşılayan bir öğrenciyi anlatıyor.
- “Danışan dağı aşmış, danışmayan düz yolda şaşmış.” sözünün yazımı ve sözcük sıralama anahtarı MEB materyalindeki biçime getirildi.
- 6-6-10 numaralı sorunun örneği, her iki atasözündeki uygun zaman düşüncesini kapsayacak şekilde değiştirildi.
- Üç görsel ipucu ayrıştırıldı. İki sıralama ve üç eşleştirme sorusunun başlangıç düzeni cevabı önceden göstermeyecek şekilde değiştirildi.

## Sözlerin kaynakları

24 deyim ve 26 atasözü tarandı. Son iki atasözü karşılaştırma sorularında geçiyor. Aşağıda her söz için bir başvuru kaynağı yer alıyor. Bazı kaynaklar anlamı açıklar, bazıları sözün kullanımını veya bir varyantını örnekler. TDK Güncel Türkçe Sözlük, MEB materyalleri ve ikincil sözlükler ayrı ayrı belirtilmiştir. TDK Atasözleri ve Deyimler Sözlüğü üzerinden 50 sözün tamamı için doğrudan madde doğrulaması yapılamadı.

| Tür | Söz | Kaynak |
|---|---|---|
| Deyim | Etekleri zil çalmak | [kelimelen.com](https://kelimelen.com/deyim/etekleri-zil-%C3%A7almak) |
| Deyim | Kulak kesilmek | [sivasarge.meb.gov.tr](https://sivasarge.meb.gov.tr/meb_iys_dosyalar/2017_10/09102342_atadey.pdf#page=84) |
| Deyim | Eli ayağına dolaşmak | [nihoo.meb.k12.tr](https://nihoo.meb.k12.tr/meb_iys_dosyalar/25/09/750408/dosyalar/2025_01/06130043_deyimlerveatasozleri.pdf?CHK=b331499803822ee88fc537482737abc4#page=4) |
| Deyim | Ağzı açık kalmak | [kelimelen.com](https://kelimelen.com/deyim/a%C4%9Fz%C4%B1-a%C3%A7%C4%B1k-kalmak) |
| Deyim | Göz kulak olmak | [f.eba.gov.tr](https://f.eba.gov.tr/flippingbook/05-sozlukler/05-sozlukler-deyimler/files/assets/basic-html/page205.html) |
| Deyim | Kolları sıvamak | [kelimelen.com](https://kelimelen.com/deyim/kollar%C4%B1-s%C4%B1vamak) |
| Deyim | İpe un sermek | [sozluk.gov.tr](https://sozluk.gov.tr/gts?ara=ipe+un+sermek) |
| Deyim | Gözden düşmek | [sehiterhanartml.meb.k12.tr](https://sehiterhanartml.meb.k12.tr/meb_iys_dosyalar/66/09/209733/dosyalar/2024_03/11133501_deyimler.pdf#page=14) |
| Deyim | Dört gözle beklemek | [tdk.gov.tr](https://tdk.gov.tr/wp-content/uploads/2019/12/T%C3%BCrk%C3%A7enin-Ekranla-%C4%B0mtihan%C4%B1-SON.pdf#page=106) |
| Deyim | Dil dökmek | [sso.meb.k12.tr](https://sso.meb.k12.tr/meb_iys_dosyalar/58/01/975381/dosyalar/2017_03/07025209_atadey2.pdf#page=68) |
| Deyim | Küplere binmek | [cerkestokioo.meb.k12.tr](https://cerkestokioo.meb.k12.tr/meb_iys_dosyalar/18/03/702369/dosyalar/2021_10/10195309_Anlam-Bilgisi.pdf?CHK=e4108293aeecdcbaddb7e492020ade31#page=13) |
| Deyim | Can kulağıyla dinlemek | [kecioreneml.meb.k12.tr](https://kecioreneml.meb.k12.tr/meb_iys_dosyalar/06/15/230766/dosyalar/2024_05/27130017_aileyasambecerileri.pdf?CHK=4b4984f31c16e09795f08ae3dd56e2e6#page=7) |
| Deyim | Göz boyamak | [tr.wiktionary.org](https://tr.wiktionary.org/wiki/g%C3%B6z_boyamak) |
| Deyim | Pireyi deve yapmak | [kelimelen.com](https://kelimelen.com/deyim/pireyi-deve-yapmak) |
| Deyim | Ağzından kaçırmak | [nihoo.meb.k12.tr](https://nihoo.meb.k12.tr/meb_iys_dosyalar/25/09/750408/dosyalar/2025_01/06130043_deyimlerveatasozleri.pdf?CHK=b331499803822ee88fc537482737abc4#page=1) |
| Deyim | Taşın altına elini koymak | [kelimelen.com](https://kelimelen.com/deyim/ta%C5%9F%C4%B1n-alt%C4%B1na-elini-koymak) |
| Deyim | İnce eleyip sık dokumak | [tr.wiktionary.org](https://tr.wiktionary.org/wiki/ince_eleyip_s%C4%B1k_dokumak) |
| Deyim | Göz atmak | [tr.wiktionary.org](https://tr.wiktionary.org/wiki/g%C3%B6z_atmak) |
| Deyim | İki arada bir derede kalmak | [istanbul.meb.gov.tr](https://istanbul.meb.gov.tr/meb_iys_dosyalar/2025_09/05152935_yasambecerilerietkinlikkitapcigi.pdf#page=27) |
| Deyim | Dili tutulmak | [tr.wiktionary.org](https://tr.wiktionary.org/wiki/dili_tutulmak) |
| Deyim | Nabız yoklamak | [kelimelen.com](https://kelimelen.com/deyim/nab%C4%B1z-yoklamak) |
| Deyim | Ayak diremek | [odsgm.meb.gov.tr](https://odsgm.meb.gov.tr/meb_iys_dosyalar/2017_01/12195732_AOO_1_OTURUM.pdf#page=17) |
| Deyim | Kılı kırk yarmak | [kelimelen.com](https://kelimelen.com/deyim/k%C4%B1l%C4%B1-k%C4%B1rk-yarmak) |
| Deyim | Kulak ardı etmek | [kelimelen.com](https://kelimelen.com/deyim/kulak-arkas%C4%B1-etmek) |
| Atasözü | Damlaya damlaya göl olur | [ramazanoglu.meb.k12.tr](https://ramazanoglu.meb.k12.tr/meb_iys_dosyalar/01/01/725623/dosyalar/2023_05/17151254_MAYIS-GAZETE-2023.pdf?CHK=118ad8d8b32a4213727a920d2bce3a0e#page=35) |
| Atasözü | Bir elin nesi var, iki elin sesi var | [sevindikliortaokulu.meb.k12.tr](https://sevindikliortaokulu.meb.k12.tr/meb_iys_dosyalar/41/06/701952/dosyalar/2019_03/27092545_birlikberaberlik.pdf#page=3) |
| Atasözü | Ağaç yaşken eğilir | [sozluk.gov.tr](https://sozluk.gov.tr/kelime/a%C4%9Fa%C3%A7%20ya%C5%9Fken%20e%C4%9Filir) |
| Atasözü | Ayağını yorganına göre uzat | [siirt.meb.gov.tr](https://siirt.meb.gov.tr/meb_iys_dosyalar/2021_01/11133732_3.pdf#page=2) |
| Atasözü | Dost kara günde belli olur | [kelimelen.com](https://kelimelen.com/deyim/dost-kara-g%C3%BCnde-belli-olur) |
| Atasözü | Ne ekersen onu biçersin | [kelimelen.com](https://kelimelen.com/deyim/ne-ekersen-onu-bi%C3%A7ersin) |
| Atasözü | Sakla samanı, gelir zamanı | [kelimelen.com](https://kelimelen.com/deyim/sakla-saman%C4%B1-gelir-zaman%C4%B1) |
| Atasözü | İşleyen demir ışıldar | [tr.wiktionary.org](https://tr.wiktionary.org/wiki/i%C5%9Fleyen_demir_%C4%B1%C5%9F%C4%B1ldar) |
| Atasözü | Acele işe şeytan karışır | [sozluk.gov.tr](https://sozluk.gov.tr/?ara=acele+i%C5%9Fe+%C5%9Feytan+kar%C4%B1%C5%9F%C4%B1r) |
| Atasözü | Akıl akıldan üstündür | [kelimelen.com](https://kelimelen.com/deyim/ak%C4%B1l-ak%C4%B1ldan-%C3%BCst%C3%BCnd%C3%BCr) |
| Atasözü | Birlikten kuvvet doğar | [kelimelen.com](https://kelimelen.com/deyim/birlikten-kuvvet-do%C4%9Far) |
| Atasözü | Tatlı dil yılanı deliğinden çıkarır | [kelimelen.com](https://kelimelen.com/deyim/tatl%C4%B1-dil-y%C4%B1lan%C4%B1-deli%C4%9Finden-%C3%A7%C4%B1kar%C4%B1r) |
| Atasözü | Ak akçe kara gün içindir | [kelimelen.com](https://kelimelen.com/deyim/ak-ak%C3%A7e-kara-g%C3%BCn-i%C3%A7indir) |
| Atasözü | Gülü seven dikenine katlanır | [kelimelen.com](https://kelimelen.com/deyim/g%C3%BCl%C3%BC-seven-dikenine-katlan%C4%B1r) |
| Atasözü | Taşıma su ile değirmen dönmez | [sozluk.gov.tr](https://sozluk.gov.tr/?ara=ta%C5%9F%C4%B1ma+su+ile+de%C4%9Firmen+d%C3%B6nmez) |
| Atasözü | Üzüm üzüme baka baka kararır | [sozluk.gov.tr](https://sozluk.gov.tr/?ara=%C3%BCz%C3%BCm+%C3%BCz%C3%BCme+baka+baka+karar%C4%B1r) |
| Atasözü | Demir tavında dövülür | [tr.wiktionary.org](https://tr.wiktionary.org/wiki/demir_tav%C4%B1nda_d%C3%B6v%C3%BCl%C3%BCr) |
| Atasözü | Emek olmadan yemek olmaz | [sozluk.gov.tr](https://sozluk.gov.tr/gts?ara=emek+olmadan+yemek+olmaz) |
| Atasözü | Yalnız taş duvar olmaz | [kitap.eba.gov.tr](https://kitap.eba.gov.tr/panel/dosyalar/upload/2938/0/U_0_21_09_2022_22_48_05_937.pdf#page=34) |
| Atasözü | Görünen köy kılavuz istemez | [tr.wiktionary.org](https://tr.wiktionary.org/wiki/g%C3%B6r%C3%BCnen_k%C3%B6y_k%C4%B1lavuz_istemez) |
| Atasözü | Bugünün işini yarına bırakma | [orgm.meb.gov.tr](https://orgm.meb.gov.tr/meb_iys_dosyalar/2023_12/21151051_turkce1.pdf#page=23) |
| Atasözü | Zararın neresinden dönülse kârdır | [leylaturgutanadolulisesi.meb.k12.tr](https://leylaturgutanadolulisesi.meb.k12.tr/meb_iys_dosyalar/06/25/964899/dosyalar/2025_05/15085653_atasozlerivedeyimler1.pdf?CHK=17d54392de71a22fc9d63c9492ef8ebb#page=12) |
| Atasözü | Dikensiz gül olmaz | [kelimelen.com](https://kelimelen.com/deyim/dikensiz-g%C3%BCl-olmaz) |
| Atasözü | Danışan dağı aşmış, danışmayan düz yolda şaşmış | [odsgm.meb.gov.tr](https://odsgm.meb.gov.tr/meb_iys_dosyalar/2021_02/14141751_4.sinif_Turkce_1ve2.unite.pdf#page=83) |
| Atasözü | Her çok azdan olur | [tr.wiktionary.org](https://tr.wiktionary.org/wiki/her_%C3%A7ok%2C_azdan_olur) |
| Atasözü | Zahmetsiz rahmet olmaz | [sso.meb.k12.tr](https://sso.meb.k12.tr/meb_iys_dosyalar/58/01/975381/dosyalar/2017_03/07025209_atadey2.pdf#page=62) |
