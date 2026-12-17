---
ders: Bilişimde Teknolojik Araştırma Yöntemleri
tarih: 2026-12-01
bolum: Yönetim Bilişim Sistemleri (YBS)
konu:
title: "9- Ölçüm Hataları, Geçerlilik ve Güvenirlik"
created: 2026-12-01
draft: false
---

Bilimsel bir araştırmada konuyu daralttık, hipotezleri kurduk, değişkenleri ve ölçekleri belirledik, örneklemi seçtik ve sahadan verileri topladık. Peki şimdi hemen istatistik paket programını açıp analize geçebilir miyiz? Hayır. Zira elimizdeki veri setinin hakikaten ölçmek istediğimiz olguyu yakalayıp yakalamadığını ve yanıtlayıcıların bize sağlıklı veri sunup sunmadığını henüz ispatlamadık. Anketi eline alan katılımcıların sıkılıp tüm maddelere `1-1-1-1-1`, *"ne şiş yansın ne kebap"* refleksiyle `3-3-3-3-3` ya da kâğıtta zikzak çizerek `1-2-3-4-5-4-3-2-1` işaretlediği bir tabloda ne kadar sofistike regresyon modelleri kurarsak kuralım, elde edeceğimiz tek şey süslü bir yanılgıdır. İşte **[[Geçerlilik]]** (Validity) ve **[[Güvenirlik]]** (Reliability), veri toplama ile veri analizi arasındaki bu kritik kalite kontrol köprüsünü oluşturur; verinin bilimsel meşruiyetini hakem heyetine, jüriye ve okuyucuya kanıtlamamızı sağlar.

```mermaid
flowchart TD
    A["Araştırma Tasarımı ve Veri Toplama"] --> B["Ölçüm Hataları Süzgeci<br/>(Araç, Birim, Ortam, Ölçen, Gürültü)"]
    B --> C["Geçerlilik<br/>(Doğru şeyi mi ölçüyoruz?)"]
    B --> D["Güvenirlik<br/>(Tutarlı ölçüm mü yapıyoruz?)"]

    C --> C1["Kriter / Ölçüt Geçerliliği"]
    C --> C2["İçerik / Kapsam Geçerliliği"]
    C --> C3["Yapı Geçerliliği (Teorik Uyum)"]

    D --> D1["İç Tutarlılık (Cronbach Alfa)"]
    D --> D2["Test-Tekrar Test ve Paralel / İki Yarı"]
    D --> D3["Ters Sorular ve Puanlayıcı Tutarlılığı"]

    C1 & C2 & C3 --> E["Veri Kalitesinin İspatı"]
    D1 & D2 & D3 --> E
    E --> F["İstatistiksel Analiz ve Bilimsel Raporlama"]
```

## 1. Araştırma Sürecinin Bütününde Veri Kalitesinin Yeri

Veri kalitesini sınamadan evvel, bu aşamaya hangi zincirden geçerek geldiğimizi netleştirmek gerekir. Baştan sona yürütülen her bilimsel araştırma bir **bilimsel ürün** (araştırma çıktısı) ile sonlanır. Literatürde daha yoğun çaba ve denetim gerektiren beş temel [[ders-4#Akademik İndeks Hiyerarşisi ve Bilimsel Ürün Türleri|bilimsel ürün]] öne çıkar: **tez** (jüri denetimi), **makale** (hakem heyeti denetimi), **kitap** (editör süzgeci), **bildiri** ve **poster**. Bunların yanında bilimsel yöntem izlenerek hazırlanan ders ödevleri ve proje raporları da bilimsel hüküm taşıyan diğer çıktılar arasında yer alır.

Bu çıktılara ulaşırken izlenen omurga şu adımları birbirine bağlar:

1. **Problem Tanımlama ve Daraltma:** *"Siber güvenlik"* gibi aşırı geniş çatı kavramlar tek başına araştırma konusu olamaz; [[ders-3#Araştırma Probleminin Nitelikleri: FINER Modeli|FINER]] ve [[SMART]] ölçütleri eşliğinde [[ders-3#Konu Daraltma Aşamaları ve Boyutları|konu daraltma]] yapılarak amaç ve önem netleştirilir. Çalışmanın taslağı (eskizi) niteliğindeki birkaç sayfalık [[ders-3#Araştırma Önerisi (Research Proposal)|araştırma önerisi]] yazılır.
2. **Hipotez İnşası ve Yanlışlanabilirlik:** Süreç boyunca literatürden beslenilerek probleme yönelik geçici çözüm önerileri, yani [[ders-4#Hipotez İnşa Kuralları|hipotezler]] kurulur. *"Bu sınıfın aylık gelir ortalaması 1 milyon dolardır"* veya *"yaş ortalaması 55'tir"* gibi bariz biçimde gerçek dışı görünen ifadeler dahi yargı bildirdikleri ve sınanabildikleri için yapısal olarak birer hipotezdir. Nitekim bilim doğrulanarak değil, **yanlışlanarak** ilerler; bir hipotez yanlışlama girişimlerine karşı direndikçe kuramsal olarak güçlenir.
3. **Değişken, Ölçek, Örneklem ve Veri Toplama:** İnsan, hayvan, nesne ya da olay olabilen birimlerden hangi değişkenlerin toplanacağı belirlenir. Değişkeni ölçmenin birden fazla yolu vardır (örneğin öğrenci yaşını doğrudan ankette sormak veya öğrenci işleri kayıtlarından çekmek). Örnekleme karar verildikten sonra disipline özgü araçlar devreye girer: Beşerî bilimlerde anket, deney, gözlem ve mülakat öne çıkarken; pozitif ve teknik bilimlerde hava sıcaklığı, basınç, kan pH değeri, alyuvar sayısı ya da indirme (download) hızı kendi nesnel cihazlarıyla ölçülür.
4. **Veri Kalitesi Eşiği:** [[ders-7#Veri işlemleri döngüsü|Veri işlemleri döngüsü]] içinde veriler toplandıktan sonra düzenleme aşamasında karşımıza çıkan temel soru şudur: *"Topladığımız veriler gerçekten ölçmek istediğimiz şeyi, hatasız ve tutarlı biçimde yansıtıyor mu?"*

## 2. Ölçüm Hatalarının Kaynakları: Veri Neden Bozulur?

Basküle çıktığımızda normalde 80 kilo civarında görünen bir bireyin ekranda 150 kilogram çıktığını hayal edelim. Ortada açık bir **[[ölçüm hatası]]** vardır. Peki bu sapma nereden kaynaklanabilir? İlk akla gelen iki temel neden, ya baskülün arızalı/yanlış birimde olması (**ölçme aracı**) ya da tartılan kişinin cebine taş koyup bizi yanıltmasıdır (**ölçülen birim**). Ancak saha gerçeği bu iki unsurla sınırlı değildir. Veri kalitesini doğrudan veya dolaylı olarak bozan ölçüm hataları beş ana kaynaktan doğar:

1. **Ölçme Aracı (Instrument):** Aracın ölçmek istediği kavramı doğru yakalayamamasıdır. Bozuk baskül veya bir ankette iki ayrı özelliği tek cümleye sıkıştıran çift yönlü maddeler (örneğin *"Hoca güvenilirdir ve derse zamanında gelir"*) [[ders-7#Soru yazım kuralları ve Likert tipi skalalar|soru yazım kurallarına]] aykırı olup doğrudan araç kaynaklı hata üretir.
2. **Ölçülen Birim (Unit / Respondent):** Veri kaynağının kasıtlı ya da kasıtsız hatalı tepki vermesidir. Katılımcının soruları okumadan rastgele işaretlemesi kasıtlı bir çarpıtmayken; yorgunluk, dikkat dağınıklığı veya soruyu yanlış anlaması kasıtsız hata doğurur.
3. **Ölçme Ortamı (Environment):** Verinin toplandığı fiziksel, psikolojik veya zamansal bağlamın yanıtları bozmasıdır.
   - *Laboratuvar hassasiyeti:* *Breaking Bad* dizisinin *"Fly"* bölümünde laboratuvara giren tek bir sineğin %99 saflıktaki üretimi bozma riski taşıması, ölçüm ortamının veri kalitesine etkisini abartılı ama çarpıcı biçimde örnekler.
   - *Mekânın psikolojik baskısı:* Sokakta çevrilen bir katılımcının, üçlü paravanlarla bölünmüş tekinsiz bir apartman dairesine çıkarılıp yeni bir meşrubatı tatmasının istenmesi, manipülasyon etkisini önlemek isterken yarattığı tedirginlik yüzünden sağlıklı yanıt alınmasını imkânsız kılar.
   - *Zamanlama ve güç ilişkisi:* Hastanede tedavi altındaki hastaya doktor hakkında kalite anketi yöneltmek, final notları açıklanmadan hemen önce öğrencilerden ders hakkında samimi eleştiri beklemek veya not ekranını görmeyi 40 soruluk zorunlu bir ankete bağlamak katılımcıyı aceleci ve yapay yanıtlara iter. Açık ve kapalı oylama arasındaki davranış farkı da aynı mekanizmanın ürünüdür.
4. **Ölçen Kişi (Measurer / Interviewer):** Araştırmacının veya anketörün bilinçli ya da bilinçsiz yönlendirmelerle yanıtları kendi beklentisine doğru bükmesidir. Bu durum özellikle yüz yüze anketlerde belirginleşir; kasıtlı hâli [[ders-6#Örneklem Yanlılığı ve Yan Tutma (Sampling Bias)|örneklem yanlılığı]] (örneklem manipülasyonu) veya sonuç manipülasyonu olarak tezahür eder.
5. **Diğer Unsurlar ve Gürültü Değişkenleri (Noise):** Araştırmacının öngöremediği ve kontrol edemediği rastgele dışsal şoklardır. Seçime günler kala kusursuz örneklem ve soru tasarımıyla hazırlanmış anketlerin, adaylardan birinin (örneğin Muharrem İnce'nin) yarıştan çekilmesiyle bir anda geçersiz kalması buna somut örnektir. İktisat yazınında bu tür öngörülemez kırılmalar **[[Siyah Kuğu]]** (*Black Swan*) olarak adlandırılır.

## 3. Geçerlilik: Doğru Şeyi mi Ölçüyoruz?

**[[Geçerlilik]]**, ölçme aracının başka bir kavramla karıştırmaksızın hakikaten ölçmeyi hedeflediği niteliği ölçebilme derecesidir. Burada sıklıkla birbirine karıştırılan iki kavramı kesin biçimde ayırmak gerekir: **tutarlılık** ile **doğruluk** aynı şey değildir. Her seferinde tam 3 dakika ileriyi gösteren bir kol saati ya da evdeki baskülün eczanedeki tartıya kıyasla her ölçümde istikrarlı biçimde 2 kilogram fazla göstermesi **tutarlıdır** (güvenilirdir), gelgelelim **doğru değildir** (geçerli değildir).

Bilimsel çalışmalarda alt türleri (eş zamanlı geçerlilik, yordayıcı geçerlilik, görünüş geçerliliği gibi) bulunmakla birlikte, bir ölçme aracının geçerliliği temelde üç ana başlık altında ispatlanır:

| Geçerlilik Türü | Temel Soru | Nasıl İspatlanır? | Somut Örnek |
| :--- | :--- | :--- | :--- |
| **Kriter (Ölçüt) Geçerliliği** | Araç, doğruluğu bilinen başka bir ölçüt veya araçla uyuşuyor mu? | Farklı bir güvenilir ölçüm aracıyla kıyaslama; pozitif bilimlerde düzenli **kalibrasyon** | 150 kg gösteren baskülü ikinci bir tartıyla test etmek; Santigrat ve Fahrenheit ölçümlerini formülle karşılaştırmak |
| **İçerik (Kapsam) Geçerliliği** | Araç, ölçülen kavramın tüm alt boyutlarını eksiksiz kapsıyor mu? | Kuramsal çerçeveye dayandırma, literatürde doğrulanmış [[ders-7#Soru formu ve ölçek farkı|ölçek]] kullanma veya **uzman görüşü** alma | Check-up'ta yalnızca boy-kilo yerine 10 tıbbi parametreye bakmak; [[ders-5#Hizmet Kalitesi Modeli\|SERVQUAL]]'ın 5 boyutunu eksiksiz sormak |
| **Yapı Geçerliliği (Teorik Uyum)** | Ölçüm sonuçları yerleşik teoriyle ve kavramın iç yapısıyla uyumlu mu? | Kuramsal beklentilerle tutarlılık kontrolü ve **Faktör Analizi** (*Factor Analysis*) / KMO testi | Hizmet kalitesi arttıkça memnuniyetin artması; fiyat arttıkça talebin düşmesi; aynı boyuta ait anket maddelerinin aynı faktör altında toplanması |

### Üç Geçerlilik Türünün Uygulama Ayrıntıları

- **Kriter Geçerliliği ve Kalibrasyon:** Fizik, kimya veya mühendislik gibi pozitif bilimlerde bir olguyu ölçen tek bir hassas cihaz varsa, aracın hata payını ve hassasiyetini düzenli olarak ayarlama işlemine **[[kalibrasyon]]** denir (bir enstrümana akort yapmak da işlevsel olarak bir kalibrasyondur). Sosyal bilimlerde anketlerin mekanik bir kalibrasyonu yoktur. Burada dikkat edilmesi gereken bir ayrım bulunur: Başka bir yazarın ölçeğini kullanmak için e-posta yoluyla [[ders-7#Ölçek geliştirme, uyarlama ve izin süreçleri|ölçek kullanım izni]] almak yasal ve etik bir zorunluluktur; ölçme aracının geçerliliğini tek başına ispatlamaz.
- **İçerik Geçerliliği ve Boyut Eksikliği:** Bir bireyin sağlığını ölçmek için yapılan check-up işleminde kan tahlili, idrar testi, akciğer röntgeni, karaciğer fonksiyonları ve MR gibi 10 ayrı gösterge değerlendirilir. Sadece boy-kilo oranına bakıp *"bu kişi sağlıklıdır"* demek kapsam geçerliliğinden kalmak demektir. Benzer biçimde hizmet kalitesinin bilinen beş boyutu (*fiziksel özellikler, güvenirlik, yanıt verebilirlik, güvenlik ve empati*) varken fiziksel özelliklere dair hiç soru sormamak kapsamı eksik bırakır. Nicel ölçek kullanılmayan nitel çalışmalarda ise (örneğin 6. sınıf öğrencileri için yapay zekâ destekli dijital öyküler ve kavram karikatürleri geliştiren bir tezde) kapsam geçerliliği, alan uzmanlarından (matematik eğitimi uzmanı, sınıf eğitimi uzmanı ve öğretmenler) alınan **uzman görüşü** ile sağlanır.
- **Yapı Geçerliliği ve Faktör Analizi:** Fiyat arttıkça talebin azalması veya ortamdaki oksijen oranı arttıkça kandaki oksijen düzeyinin yükselmesi kuramsal gerçekliklerdir. Çalışmada fiyat arttıkça talebin de arttığı çıkıyorsa, bunun bir istisna (lüks mallar gibi) olduğunu ispatlayamadığınız sürece ölçme aracınız şüphe altına girer. Ampirik tezlerde yapı geçerliliği çoğunlukla **[[Faktör Analizi]]** ve **KMO** (Kaiser-Meyer-Olkin) değerleriyle test edilir. Teknoloji kabulünü inceleyen bir çalışmada *çaba beklentisi*, *bilişsel yük*, *karar yorgunluğu*, *alışkanlıklar*, *hedonik motivasyon* ve *kolaylaştırıcı koşullar* için yazılan soruların kendi faktörleri altında kümelenmesi beklenir. Şayet *kolaylaştırıcı koşullar* sorusu yanlış anlaşılıp *çaba beklentisi* faktörünün altında veya iki ayrı faktörde birden görünüyorsa, söz konusu madde ölçekten çıkarılır.

### Gerçek Dünya Vakaları ve Yöntemsel Ödünleşimler

Geçerlilik sorunları yalnızca akademik anketlere mahsus değildir; günlük hayatta ve teknoloji ürünlerinde de sıkça karşımıza çıkar:

- **Yalan Makinesi (Poligraf):** Doğrudan yalanı değil; o andaki nabız artışını, stresi ve fizyolojik uyarılmayı ölçer. Heyecanlı bir masumu yalancı, soğukkanlı bir profesyoneli ise dürüst gösterebilir.
- **Beden Kitle İndeksi (BKİ):** Yalnızca boy ve kilo üzerinden hesaplandığı için kas kütlesi yüksek sporcuları obez sınıfında gösterebilir; dolayısıyla içerik geçerliliği zayıftır.
- **Kırmızıya Boyanmış Beyaz Şarap:** Tadım deneyinde gıda boyasıyla renklendirilen beyaz şarabın uzmanlarca dahi kırmızı şarap terimleriyle tarif edilmesi, algının dış görünüşten nasıl etkilendiğini (**görünüş geçerliliği** sorunu) ortaya koyar.
- **Google Flu Trends ve Büyük Veri Yanılsaması:** Google, grip belirtilerine dair arama yoğunluğunu coğrafi olarak haritalandırıp salgın tahmini yapmaya çalışmış; gelgelelim gerçekleşen vaka sayılarının yaklaşık iki katı tahminler üretmiştir. *(Not: 2008 ile 2015 yılları arasında yürütülen bu proje, özellikle 2012-2013 grip sezonunda belirgin bir aşırı tahmin hatası vermiştir.)* Zira arama yapan herkes hasta değildir; kaygılı, meraklı veya yalnızca bilgi arayan kullanıcılar da veriye karışır. **Büyük veri hacminin artması, geçerlilik sorununu kendiliğinden çözmez.** Benzer şekilde sosyal medyadan (örneğin Twitter) yapılan ürün duygu analizlerinde kullanıcının o ürünü gerçekten satın alıp denediği bilinmez ve trol/bot gürültüsü (deprem dönemindeki sahte ihbar paylaşımları gibi) veriyi kirletir. Satın alma zorunluluğu koyan e-ticaret platformlarındaki (örneğin Trendyol) yorumlar bu yüzden daha yüksek bir doğruluk filtresi sunar.
- **Akıllı Saatlerde Kalori Ölçümü:** 2017 tarihli değerlendirme çalışmalarında akıllı saatlerin nabzı yüksek doğrulukla ölçerken, harcanan kaloriyi oldukça hatalı tahmin ettiği görülmüştür. Nedeni, kaloriyi doğrudan ölçmek yerine nabız üzerinden büyük grupların ortalamasına dayanan bir regresyon formülüyle kestirmeleridir. Bireysel farklılıkları ortalamaya indirgemenin doğurduğu bu tür ölçüm sapmaları, Todd Rose'un *Ortalamanın Sonu* (*The End of Average*) kitabında da ayrıntılı biçimde tartışılır.

Peki geçerliliği kusurlu olduğu bilinen anket, BKİ veya akıllı saat gibi araçlar neden hâlâ kullanılır? Cevap üç temel gerekçeye ve bir **ödünleşime** (*trade-off*) dayanır: Birincisi, mükemmel olmasa da makul bir ön fikir verirler. İkincisi, düşünce, algı, duygu, beğeni ve niyet gibi insana dair soyut kavramları doğrudan ölçecek başka bir mekanizma yoktur. Üçüncüsü, hız ve maliyet kısıtıdır. Kullanıcıların günlük Instagram kullanım süresini bir yazılım aracılığıyla saniyesine kadar (`4 saat 31 dakika 45 saniye`) kaydetmek kesin bir [[ders-5#Rasyo Ölçek (Ratio Scale)|oran ölçeği]] ve [[ders-8#Bilişimde Gözlem: Dijital İz (Log) Verileri|dijital iz verisi]] üretir ama teknik ve mali açıdan zahmetlidir; sorarak elde edilen *"günde birkaç saat"* yanıtı daha kaba bir [[ders-5#Ordinal Ölçek (Ordinal Scale)|sıralı ölçek]] verisi sunsa da hızlı ve ucuzdur. Araştırma yöntemlerinde her tercih bir takastır: Pilden tasarruf ettikçe sensör hassasiyetinden, maliyet ve süreden kazandıkça geçerlilik ve güvenirlikten ödün verilir.

## 4. Güvenirlik: Ölçümümüz Tutarlı mı?

**[[Güvenirlik]]**, bir ölçüm işleminin farklı zamanlarda, farklı eşdeğer formlarla veya aynı yapıyı ölçen farklı maddeler arasında ne ölçüde kararlı ve tutarlı sonuçlar ürettiğini gösterir. Sosyal bilimlerde veri kaynağının insan olması sebebiyle güvenirlik sorunları pozitif bilimlere kıyasla çok daha sık gündeme gelir.

> **Eleştirel Not (Psikometrik Kesinlik):** Öğretim pratiğinde kolay anlaşılması için geçerlilik çoğunlukla *"ölçme aracıyla"*, güvenirlik ise *"ölçülen birimle"* eşleştirilir. Gelgelelim yerleşik psikometri (Klasik Test Kuramı) literatüründe bu ayrım hata türüne göre yapılır: **Geçerlilik sistematik hataya** (yanlılık, yanlış kavramı ölçme), **güvenirlik ise rastgele hataya** (tutarlılık ve tekrarlanabilirlik kaybı) karşı hassastır. Hem ölçme aracı hem de yanıtlayıcı her iki boyutu da zedeleyebilir; örneğin anlaşılmaz yazılmış bir anket sorusu yanıtlayıcıda rastgele işaretlemeye yol açarak güvenirliği düşürürken, katılımcının sosyal beğenirlik kaygısıyla sistematik olarak hep ideal yanıtı seçmesi güvenirliği değil geçerliliği bozar.

### Güvenirliği Sınama Yöntemleri

#### 1. İç Tutarlılık ve Cronbach Alfa ($\alpha$)
İstatistiksel analizlerde (örneğin SPSS ile) en sık tercih edilen yöntemdir; zira aynı gruptan ikinci kez veri toplama zahmeti gerektirmez, tek seferlik veri seti üzerinden hızlıca hesaplanır. Literatürde yaygın kabul gören eşik değer **$\alpha \ge 0.70$** düzeyidir. Ancak sosyal bilimlerde veriyi tamamen çöpe atmaktan kaçınan araştırmacılar bazen daha esnek yorum aralıklarına başvurur (örneğin Akgül ve Çevik, 2003):

- `$0.00 - 0.40$`: Güvenilir değil
- `$0.40 - 0.60$`: Düşük güvenirlik
- `$0.60 - 0.80$`: Güvenilir
- `$0.80 - 1.00$`: Yüksek (mükemmel) güvenirlik

İki önemli istatistiksel uyarıya dikkat edilmelidir: Birincisi, **$\alpha > 0.95$** veya `1.00` gibi aşırı yüksek değerler bir başarı işareti değil, aksine maddeler arasında aşırı örtüşme (gereksiz tekrara düşen eş anlamlı sorular) bulunduğunun göstergesidir. İkincisi, istatistik yazılımları **Cronbach's Alpha if Item Deleted** (madde silinirse alfa değeri) çıktısını verir. Hatalı anlaşılmış tek bir madde genel güvenirliği aşağı çekiyorsa, o madde analiz dışı bırakılarak katsayı `0.70` üzerine taşınabilir. Bu esnekliğin kötüye kullanılması, veri analistleri arasında meşhur olan *"Veri setine yeterince işkence edersen sonunda sana istediğin yanıtı söyler"* eleştirisine kapı aralar.

> **Eleştirel Not (Dağılım ve İç Tutarlılık İlişkisi):** Günlük sezgide bir grubun dışarının soğukluğu veya sınavın zorluğu gibi ortak bir gerçeklikte belirli bir merkezî eğilim etrafında toplanması beklenir; yanıtların *"çok soğuk"* ile *"çok sıcak"* arasında tamamen dağınık çıkması sorunun yanlış anlaşıldığına (örneğin kimisinin dışarıyı, kimisinin sıcak sınıfı kastetmesine) işaret eder. Bununla birlikte matematiksel olarak Cronbach Alfa tek bir maddedeki düşük varyansı değil, **aynı boyutu ölçen birden fazla madde arasındaki ortak değişimi (kovaryans ve korelasyonu)** hesaplar. Nitekim tüm katılımcıların bir maddeye birebir aynı yanıtı vermesi durumunda varyans sıfırlanacağından kovaryans da sıfırlanır ve Cronbach Alfa hesaplanamaz hâle gelir.

#### 2. Test-Tekrar Test (Test-Retest)
Aynı ölçme aracının aynı örnekleme belirli bir zaman aralığından sonra (örneğin iki hafta sonra) yeniden uygulanması ve iki ölçüm arasındaki tutarlılığın incelenmesidir. Rastgele işaretleme yapan bir katılımcı iki hafta sonra aynı rastgele örüntüyü tekrarlayamaz. Benzer mantık bir yapay zekâ modeline aynı soruyu tekrar yöneltip yanıt tutarlılığını sınarken de işler. Bu yöntemin zorunlu [[ders-2#Varsayım (Sayıltı)|sayıltısı]], geçen sürede katılımcının görüşünü haklı olarak değiştirecek yeni bir olayın (sınav notlarının açıklanması, ders hocasının değişmesi veya bir adayın seçimden çekilmesi gibi) yaşanmamış olmasıdır.

#### 3. Paralel (Eşdeğer) Formlar ve İkiye Ayırma (Split-Half)
- **Paralel Formlar:** Aynı kavramı ölçen eşdeğer iki farklı soru formunun uygulanıp sonuçlarının tutarlılığına bakılmasıdır.
- **İkiye Ayırma (İki Yarı Güvenirliği):** Uzun bir ölçme aracının iki yarıya bölünerek (örneğin 1. soruda ve 15. soruda aynı niteliği ölçen benzer ifadelerle) iki yarıdan elde edilen puanların birbirine uyumunun test edilmesidir.

#### 4. Ters (Reverse) ve Kontrol Soruları
Katılımcının soruları gerçekten okuyup okumadığını yakalamak için aynı özelliğin biri olumlu diğeri olumsuz biçimde sorulmasıdır. Örneğin 1. maddede *"Hoca herkese eşit mesafede davranır"* ifadesine `5` veren bir öğrencinin, 8. maddede yer alan *"Hoca adil değildir"* ifadesine `1` vermesi gerekir. Öğrencilerin sırf hocayı sevdikleri için tüm maddelere `5` işaretlemesi ters soruda çelişki yaratır ve o kâğıdın güvenirliğini ele verir. Benzer şekilde ankete yerleştirilen *"Bu sorunun yanıtı 7'dir"* gibi dikkat kontrol maddeleri de özensiz yanıtları ayıklamak için kullanılır.

#### 5. Puanlayıcılar Arası ve İçi Tutarlılık
Aynı İngilizce kompozisyon kâğıdının yüzden fazla öğretmene okutulduğu klasik bir çalışmada puanların `50` ile `90` arasında değiştiği ve tutarlı puanlama oranının yaklaşık `%10` civarında kaldığı görülmüştür. Aynı öğretim üyesi dahi klasik bir sınav kâğıdını iki hafta sonra yeniden okuduğunda `90` verdiği kâğıda `85` veya `92` verebilir. Temel neden puanlama ölçütlerindeki muğlaklıktır.

Burada yine yöntemsel bir ödünleşim ortaya çıkar: Çoktan seçmeli testlerde her sorunun puanı (örneğin 25 soru x 4 puan) kesin olduğu için **puanlama güvenirliği** yüksektir; buna karşılık derinlemesine bilgi ölçümü zayıflar, tahmin ve kopya riski artar. Klasik sınav ise bilgiyi daha derin ölçer fakat puanlama tutarlılığı düşer. İşe alım mülakatları, jüri değerlendirmeleri veya Eurovision oylamaları gibi matematiksel standardı zayıf her değerlendirmede benzer öznel sapmalar görülür.

#### 6. Nitel Araştırmalarda Güvenirlik
Sayısal istatistiklerin kullanılmadığı nitel çalışmalarda güvenirlik Cronbach Alfa ile değil, sürecin şeffaflığı ve kayıt altına alınmasıyla güçlendirilir. Katılımcıların izniyle görüşmelerin **ses kaydına alınması** ve bu kayıtların eksiksiz biçimde **yazılı metne dönüştürülmesi** (*deşifre*), nitel veride tutarlılığı destekleyen temel uygulamalardandır.

## 5. Geçerlilik ve Güvenirlik İlişkisi: Dart Tahtası Analojisi

Geçerlilik ile güvenirlik arasındaki etkileşimi kavramanın en berrak yolu dart tahtası benzetmesidir. Bu benzetmede **okları atanlar** veri topladığımız birimleri (yanıtlayıcıları), **hedef tahtası** ise ölçme aracımızı temsil eder:

| Durum | Okların Konumu | Metodolojik Anlamı | Somut Karşılığı |
| :--- | :--- | :--- | :--- |
| **Güvenilir, Geçerli Değil** | Oklar hedefin ortasından uzak ama tek bir noktada sıkıca toplanmış | Birimler tutarlıdır, gelgelelim ölçme aracı sistematik hata yapmaktadır | Her seferinde tam 2 kg fazla gösteren baskül |
| **Ne Güvenilir Ne Geçerli** | Oklar hedeften uzak ve tahtanın her yerine dağınık | Hem ölçme aracı bozuktur hem de katılımcılar tutarsız/rastgele yanıt vermektedir | Anlaşılmaz sorulara rastgele `1-5-3-2` işaretlenmesi |
| **Geçerli (Ortalama), Güvenilir Değil** | Oklar merkez etrafında ama geniş alana saçılmış | Araç doğru hedefe yönelmiştir, ancak yanıtlayıcı tutarsızlığı yüzünden net sonuç çıkmaz | İyi tasarlanmış bir anketi dikkatsiz veya tutarsız kitlenin doldurması |
| **Hem Geçerli Hem Güvenilir** | Tüm oklar tam merkezde (hedefin göbeğinde) sıkıca kümelenmiş | İdeal ölçüm: Doğru araçla, doğru ve tutarlı birimlerden sağlıklı veri toplanmıştır | Kalibre edilmiş araçla veya doğrulanmış ölçekle özenli örneklemden toplanan veri |

Bu tablo kritik bir ilkeyi görünür kılar: **Güvenirlik, geçerlilik için gerekli fakat tek başına yeterli bir koşul değildir.** Bir ölçüm son derece tutarlı (güvenilir) olduğu hâlde tamamen yanlış bir şeyi ölçüyor olabilir; buna karşılık tutarsız (güvenilir olmayan) bir ölçümle pratikte geçerli ve güvenilebilir bir bilimsel bulguya ulaşılamaz.

```mermaid
flowchart LR
    T["Ölçüm Sonucu"] --> Q1{"Sonuçlar tutarlı ve<br/>tekrarlanabilir mi?"}
    Q1 -->|"Hayır"| R1["Güvenilir Değil<br/>(Geçerli de sayılamaz)"]
    Q1 -->|"Evet"| Q2{"Ölçülen şey gerçekten<br/>hedeflenen kavram mı?"}
    Q2 -->|"Hayır"| R2["Güvenilir ama<br/>Geçerli Değil"]
    Q2 -->|"Evet"| R3["Hem Geçerli Hem Güvenilir<br/>(Analize Hazır Veri)"]
```

## 6. Bilimsel Dayandırma İlkesi ve Tezlerde Uygulama

Ulusal Tez Merkezi (`tez.yok.gov.tr`) veya `DergiPark` üzerinden indirilen akademik bir tez ya da makale incelendiğinde, yöntem ve bulgular arasında mutlaka **"Geçerlilik ve Güvenirlik"** başlığı görülür. Bu bölümde araştırmacı, istatistiksel analizlere geçmeden önce her bir alt boyutun (örneğin karar yorgunluğu `0.841`, alışkanlıklar `0.896` gibi) faktör analizi ve Cronbach Alfa tablolarını sunarak verilerinin kalitesini belgeler.

Akademik yazımın tamamını taşıyan en temel kural **[[dayandırma ilkesi]]**dir. Bir tezde, makalede veya bildiride ileri sürdüğünüz hiçbir iddia ya da eşik değer (Cronbach Alfa için `0.70` almak da, `0.55` değerini kabul edilebilir saymak da, `0.40` sınırı koymak da) havada bırakılamaz. Her metodolojik karar yalnızca iki meşru zeminden birine dayandırılabilir:

1. **Kendi Ampirik İspatınız:** İlgili eşik değerin veya çıkarımın doğruluğunu kendi analiz ve kanıtlarınızla bizzat ispatlarsınız.
2. **Literatür Atfı (Kaynak Gösterme):** İlgili ölçütü daha önce bilimsel olarak ortaya koymuş bir çalışmaya atıf yaparsınız (örneğin Cronbach, 1951; Akgül ve Çevik, 2003). Bu yaklaşım bilimsel metinde *"Bana inanmıyorsan bu konuda hakemli çalışması olan şu kaynağa dayanıyorum"* güvencesini verir.

Son olarak, izin ile atıf arasındaki sınır net tutulmalıdır: Bir araştırmacının geliştirdiği **ölçme aracını (ölçeği)** kendi çalışmanızda kullanmak için yazılı **izin** almanız gerekir; buna mukabil bir araştırmacının makalesindeki bir **fikri, tanımı veya güvenirlik eşik değerini** metninizde kullanmak için izin almanız gerekmez, yalnızca kurallara uygun **atıf** yapmanız kâfidir.