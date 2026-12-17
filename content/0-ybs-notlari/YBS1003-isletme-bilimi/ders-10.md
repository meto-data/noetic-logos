---
created: 2026-11-27
title: 10- Üretim Sistemlerinde İş Tasarımı, Planlama ve Kontrol
---


Üretim sistemini kurmak donanımı yerleştirmekle bitmez. Önce insanın sistemdeki yerini, iş yapma yöntemini ve çalışma ortamını belirlemek gerekir. Ardından orta dönemli talep tahminlerinden başlayıp günlük çizelgelere kadar inen hiyerarşik bir planlama kurulur. Sistem işlemeye başladığında ise maliyet bütçesinin içinde kalmak için stoklar, kalite ve verimlilik sürekli denetlenir.

```mermaid
flowchart TD
    A["Sistem ve Görev Tasarımı<br/>(İş Analizi, İş Etüdü, Ergonomi)"] --> B["Hiyerarşik Üretim Planlaması<br/>(Bütünleşik Plan -> MPS -> MRP -> Çizelgeleme)"]
    B --> C["Üretimin Kontrolü"]
    C --> D["Miktar ve Stok Kontrolü<br/>(ABC, Q/P Sistemleri, EOQ)"]
    C --> E["Kalite Kontrolü<br/>(8 Boyut, İstatistiksel Kontrol, Maliyetler)"]
    C --> F["Verimlilik ve Performans<br/>(Ekonomiklik, Etkinlik, Etkililik, MES)"]
```

## 1. Üretim Sisteminde İnsan Faktörü: Görev Tasarımı, İş Etüdü ve Ergonomi

### 1.1 Görev Tasarımı ve İş Analizi

İş yeri düzeninin ve süreç akışının yanında insan faktörünün de sistem içindeki yerini planlamak gerekir. Üretim hattındaki işçinin de ofisteki pazarlama uzmanının da görev sınırları net çizilmelidir. Bu süreç, yatay farklılaşma ve bölümleme ilkeleri doğrultusunda yapılan [[İş Analizi|iş analizleri]] ile başlar; ardından her pozisyonun iş kapsamı tasarlanır.

Görev tasarımının yönetimi iki alana bölünür. İşletmedeki insan kaynağının genel takibi [[İnsan Kaynakları|insan kaynakları]] fonksiyonuna giderken, işin fiilen nasıl yürütüleceği üretim başta olmak üzere ilgili birimin yönetimine kalır.

### 1.2 İş Etüdü (*Work Study*)

İş kapsamı belirlendikten sonra özellikle üretimde çalışma ortamının yapısı, iş yapma yöntemi ve süresi standartlaştırılır. Aynı işin her seferinde aynı biçimde yapılması yalnızca çalışanların uzmanlaşması için istenmez. İşi standartlaştırmadan kıyaslanabilir ölçüm yapılamaz; kapasite, tamamlanma süresi ve çizelge hesapları çıkarılamaz. Bu amaçla yapılan [[İş Etüdü|iş etüdü]] (*work study*) iki alt çalışmadan oluşur:

- **Metot ve Hareket Etüdü (*Motion Study*):** İşin standart yapılma yöntemini belirler. İki el hareket şeması ve mikro düzeyde parmak hareketleri bu kapsamda analiz edilir. Günlük kullanılan klavye düzeni bile daktilo dönemindeki hareket etüdünden doğmuştur: Daktilo tuşlarının sertliği nedeniyle on parmak yazımında her parmağın gücü ve hareket biçimi, dildeki harf sıklığı ile harfler arası geçiş mesafesi hesaplanarak tuşlar yerleştirilmiş, aynı düzen bilgisayar klavyesine aktarılmıştır.
- **İş Ölçümlemesi ve Standart Zaman:** Zaman etüdü ve iş örneklemesi gibi yöntemlerle işin süresini hesaplar.

**Not:** Bu alanın temel kaynaklarından biri Dünya Çalışma Örgütü adıyla da anılan Uluslararası Çalışma Örgütünün (ILO) *Work Study* (*İş Etüdü*) kitabıdır. Türkiye'de Sanayi Bakanlığına bağlı eski Verimlilik Genel Müdürlüğü yayınlarında ücretsiz Türkçe kaynakları bulunur.

#### Standart Zamanın Hesaplanması

Kronometre tutup bir kişiyi veya on kişiyi ölçerek ortalama almak [[Standart Zaman|standart zamanı]] vermez. Ölçüm sırasında çalışan gözlendiği için hızlanabilir ya da ileride performans beklentisini düşük tutmak amacıyla bilerek yavaş çalışabilir. Ölçülen süre bu performans değerlendirmesinden geçirilerek normal zamana dönüştürülür.

Dokuz saatlik mesai boyunca aynı nesneyi aralıksız taşımanın imkânı yoktur. Mola, yemek, kişisel ihtiyaçlar, beklenen gecikmeler ve yorulma kaynaklı kayıplar hesaba katılıp toplam çalışma süresi içindeki tekrar sayısıyla ilişkilendirilerek standart zaman bulunur.

### 1.3 Ergonomi ve İş Güvenliği

[[Ergonomi]], insan yapısıyla çalışma ortamı arasındaki etkileşimi inceleyen bilim dalıdır. Çalışanın oturma veya ayakta durma pozisyonu, cihazlara uzanma ve eğilme mesafesi, cihazın eğimi, baskı kuvveti ve dayanımı bu kapsamda ele alınır. Aynı masa etrafında çalışacak yedi farklı boydaki kişi için tek bir ideal masa yüksekliği bulunamaması, fiziksel ortamı insan ölçülerine uydurmanın önemini gösterir.

Ergonomi kimi zaman tüketici davranışını yönlendirmekte de kullanılır. Fast food restoranlarında sandalyeler müşterinin en fazla 10-15 dakika rahat oturabileceği, sonrasında rahatsız olup yerini yeni müşteriye bırakacağı biçimde tasarlanır. Üretim ortamında ise dönen çarklar, saç dökülmesini önleyen boneler ve kaygan zemin levhaları gibi önlemler doğrudan [[İş Güvenliği|iş güvenliğine]] bağlanır. Yasal yükümlülüklerin ötesinde, pres tezgâhı kazaları gibi ağır risklere karşı sistemin hataya izin vermeyecek biçimde tasarlanması, sürekli denetlenmesi ve güvenli çalışmanın alışkanlık hâline getirilmesi gerekir.

## 2. Hiyerarşik Üretim Planlaması ve Kapasite Dengesi

Üretim planlaması genel çerçeveden özele inen hiyerarşik ve parçalı bir yapıda yürütülür. Her alt planlama düzeyi kendi kapasite denetimiyle birlikte işler; alt aşama üst planla uyuşmazsa üst kademeye dönülüp plan yeniden dengelenir.

```mermaid
flowchart TD
    T["Talep Tahmini<br/>(Çok Düzeyli ve Sürekli)"] --> A["Bütünleşik Üretim Planlaması<br/>(6-18 Ay, Aylık, Toplam Ürün)"]
    A <--> B["Ana Üretim Programlaması - MPS<br/>(10-12 Hafta, Haftalık, Ürün Çeşidi)"]
    B <--> C["Genel Kapasite Planlaması<br/>(Rough-Cut Capacity Planning)"]
    B <--> D["Malzeme Gereksinim Planlaması - MRP"]
    D <--> E["Detaylı Kapasite Planlaması<br/>(Donanım ve İşçi İş Yükü)"]
    D --> F["Çizelgeleme - Scheduling<br/>(Günlük ve Saatlik İş Dağılımı)"]
    F --> G["Üretimin Kontrolü"]
```

### 2.1 Talep Tahmini ve Bütünleşik Üretim Planlaması (*Aggregate Planning*)

Planlamanın ilk girdisi, birden fazla zaman düzeyinde sürekli yenilenen [[Talep Tahmini|talep tahminlemesidir]]. Üretim döngüsüne bağlı olarak genellikle 6-18 aylık orta dönem ve aylık tahminlerle işe başlanır; alt aşamalara inildikçe daha kısa dönemli ve ayrıntılı tahminler gerekir.

Bu tahminler üzerinden kurulan ilk aşama [[Bütünleşik Üretim Planlaması|bütünleşik üretim planlamasıdır]] (*aggregate planning*). Planlama ufku boyunca aylık olarak talebin hangi üretim imkânlarıyla karşılanacağını belirler ve toplam üretim bütçesini en aza indirmeyi amaçlar.

Ürün çeşitlerinin her biri için ayrı orta dönem tahmini yapıldığında belirsizlik birikimli olarak büyür. Bu sapmayı azaltmak için aynı üretim imkânlarıyla üretilen ve ortak birimle ifade edilebilen ürünler topluca planlanır. Örneğin on farklı kalem üreten bir işletme, bu aşamada çeşit ayrıntısına girmeden toplam kalem miktarı üzerinden plan yapar.

Makine yatırımı gibi sabit üretim imkânları uzun dönemli yatırım kararlarıdır ve değiştiğinde birim maliyet yapısını bozduğu için bu dönemde sabit varsayılır; kapasite artışının gerçekleştiği dönem ayrı hesaplanır. Orta dönemde yönetilebilen değişken araçlar şunlardır:

- **Normal mesai:** Mevcut çalışma düzeninde üretebilecek miktarı kullanmak.
- **Fazla mesai:** Ek ücret ödeyerek çalışma süresini uzatmak.
- **İşçi sayısını değiştirme:** İşçi alma, geçici işçi çıkarma veya yarı zamanlı (*part-time*) çalıştırma.
- **Atıl kapasite bırakma:** Talep düştüğünde üretimi kısmak. Günde 1.000 birim üretebilen tesiste 300 birim üretilse bile kalan sürede işçilerin yemek, elektrik ve ısıtma giderleri sürdüğü için kullanılmayan kapasitenin de maliyeti oluşur.
- **Stok bulundurma:** Üretim planlaması açısından geçmiş dönem kapasitesini bugünkü talep için kullanmak.
- **Fason üretim (taşeron):** Kapasite yetmediğinde ceket üretimi gibi bir işin tamamını veya bir bölümünü başka bir işletmeye yaptırıp kendi markası ve sorumluluğu altında satmak.
- **Talebi karşılamama veya geç karşılama:** Müşterinin bir bölümüne yok demek müşteri kaybı ve tazminat doğurabilir. Müşteriyi haftaya erteleyen geç karşılama stratejisi de tazminat maliyetine yol açsa da kimi zaman bilinçli olarak seçilir.

### 2.2 Ana Üretim Programlaması (MPS) ve Genel Kapasite Planlaması

Zaman yaklaştıkça genel plan ürün çeşitlerine ayrıştırılır. Program, plandan daha kısa dönemli ve ayrıntılıdır. [[Ana Üretim Programlaması|Ana üretim programlamasında]] her ürün çeşidi için ayrı dallanan programlar kurulur; kalem örneğindeki her çeşit için genellikle 10-12 haftalık (yaklaşık üç aylık) haftalık üretim planı yapılır.

Siparişin verilmesinden teslimata kadar geçen [[Tedarik Süresi|tedarik süresi]] içinde (örneğin 4 hafta) kesinleşmiş müşteri siparişleri esas alınır; bu sürenin ötesinde ise kesin siparişlerle talep tahminleri birlikte değerlendirilir. Eş zamanlı yürütülen [[Genel Kapasite Planlaması|genel (kaba) kapasite planlaması]] (*rough-cut capacity planning*), ilgili haftada tüm çeşitlerden planlanan toplam miktarın (örneğin 1., 3. ve 5. kalemlerden toplam 1.200 adedin) mevcut makine ve işçilik kapasitesine sığıp sığmadığını denetler.

### 2.3 Malzeme Gereksinim Planlaması (MRP) ve Detaylı Kapasite Planlaması

Üretim programı hazırlandığında gerekli malzemelerin vaktinde elde bulunup bulunmadığı belirlenmelidir. Stok belli bir düzeye inince sipariş veren geleneksel stok yönetimi yüksek stok maliyeti doğurur. Bunun yerine mümkünse [[Malzeme Gereksinim Planlaması|malzeme gereksinim planlaması (MRP)]] kullanılır.

MRP, gelecekteki üretim tarihinden geriye giderek hangi girdinin ne zaman sipariş edileceğini takvime bağlar. Örneğin 5. haftadaki bir üretim için malzeme 2. haftada gerekiyorsa sipariş hemen değil, tam 2. hafta geldiğinde verilir. Böylece gereksiz stok taşıma maliyetinden kaçınılır ve talep tahmini aşağı yönlü saparsa fazladan malzeme alınmamış olur. 1970'lerde MRP ile başlayan bu yaklaşım zamanla MRP II, [[Kurumsal Kaynak Planlaması|ERP]] ve ERP II sistemlerinin temelini oluşturmuştur.

Dışarıdan alınan malzemelerin yanında işletme içinde üretilen yarı mamuller de bulunduğu için MRP ile eş düzeyde [[Detaylı Kapasite Planlaması|detaylı kapasite planlaması]] yapılır. Donanım ve işçi bazında iş yükü tablolarıyla haftalık ve diğer işlerle ortak kapasite yeterliliği denetlenir.

### 2.4 Çizelgeleme (*Scheduling*) ve Ölçeklenebilirlik Gerçeği

Son planlama adımında günlük ve saatlik [[Çizelgeleme|çizelgeleme]] yapılarak hangi çalışanın hangi malzemeyle hangi işe ne zaman başlayıp bitireceği belirlenir.

Tüm bu planlama ve sistem tasarımı süreçlerinde teknik ve ekonomik fizibilite belirleyicidir. Övgüye kapılmak yerine sistemin nereden bozulacağını arayan eleştirel bakış açısı, eksik kurulan bir MRP yazılımında açık noktaları erken yakalamayı sağlar. Kâğıt üstünde parlak görünen projeler [[Ölçeklenebilirlik|ölçeklenebilirlik]] engeline takılabilir:

- Kafelere ücretsiz reklamlı Amerikan servis dağıtma fikrinde 40.000 adet tek haftalık ihtiyacı karşılıyorsa ve kafe sahibi aynı baskıyı 10.000 liraya topluca yaptırıp reklamı kendi satabiliyorsa iş modeli yürümez.
- Dağınık sistemlerden küçük miktarlarda çıkan atıkları ürüne dönüştüren bir kimya projesinde laboratuvar başarısı yetmez; seri üretim için günde 10 ton atığı toplayacak lojistiğin ekonomik ve teknik açıdan işletilebilmesi gerekir. Elon Musk'ın PayPal öncesi dört başarısız girişiminde olduğu gibi, kötümser engellere gerçekçi çözüm bulunabildiğinde iş hayata geçirilir.

## 3. Üretimin Kontrolü: Miktar ve Stok Yönetimi

Planlar tamamlandıktan sonra bütünleşik planlamada belirlenen maliyet bütçesi içinde kalmak amacıyla üretim kontrolüne geçilir. Kontrolün ilk ayağı üretim miktarlarını ve stokları izlemektir.

### 3.1 Stok Kavramı ve Stok Tutma Zorunluluğu

Ana ve yan ham maddeler, montaj bileşenleri, yarı mamuller, mamuller, bakım-onarım parçaları, hatta yazıcı toneri, sabun ve tuvalet kâğıdı bile birer [[Stok Kalemi|stok kalemidir]]. Su şişeleyen bir işletmede bile şişe, kapak, etiket ve makine bakım parçalarıyla yüzlerce kalem oluşur; otomotiv fabrikasında çeşit sayısı binleri geçer.

Dünya genelinde toplam ürün stoğunun küresel talebin iyimser tahminle 5, kötümser tahminle 12 katı büyüklüğünde olduğu öngörülür. Parayı bağladığı için istenmeyen bir maliyet olmasına karşın stok bulundurmak iki nedenle zorunludur: Talep anıyla üretim anı çakışmaz (tüketici su istediğinde ürün hazır olmalıdır) ve üretim coğrafi olarak dağınıktır. Bir plastik su şişesinin ham maddesi, plastiği, etiketi ve mürekkebi için bileşenler dolum tesisine gelene kadar dünyayı en az iki kez dolaşır.

### 3.2 Stok Politikası, Fiziksel Sayım ve ABC Analizi

Stok politikası hangi üründen ne kadar tutulacağını, nasıl izleneceğini ve ne zaman sipariş verileceğini belirler. Barkod, RFID ve ERP sistemleri kullanılsa da işletmeler yılda en az bir kez yasal fiziksel stok sayımı yapmak zorundadır.

Binlerce kalemin her birini aynı sıklıkla denetlemek pahalı olacağından [[ABC Analizi|ABC analizi]] (*Always Better Control*) uygulanır. Toplam harcama içindeki parasal payı yüksek olan A grubu kalemler yakın ve sıkı kontrol altında tutulurken, toplam harcamada küçük paya sahip B ve C grubu kalemler daha gevşek yöntemlerle izlenir.

### 3.3 Stok Yenileme Modelleri: Q ve P Sistemleri

Stok modelleri belirlilik varsayımında deterministik, olasılık koşullarında stokastik olarak ikiye ayrılır. Uygulamada iki temel yenileme sistemi öne çıkar:

- **Q Sistemi (Sürekli Kontrol / Sabit Sipariş Miktarı):** Stok düzeyi anlık takip edilir. Stok [[Yeniden Sipariş Noktası|yeniden sipariş noktasına]] (R, *replenishment*) indiğinde toplam maliyeti en düşük kılan sabit Q miktarı sipariş edilir. A grubu kalemlerde tercih edilir. Talep hızı veya teslimat süresi değişebildiğinden stoksuz kalma riskine karşı fazladan [[Güvenlik Stoğu|güvenlik stoğu]] eklenir (stokastik modeller).
- **P Sistemi (Periyodik Gözden Geçirme):** Eşit zaman aralıklarında (örneğin her pazartesi saat 11.00'de) stok kontrol edilir. Düzey R noktasının altındaysa önceden belirlenen en yüksek stok seviyesine tamamlayacak kadar sipariş verilir. Sipariş miktarı her dönem değişir ve gözden geçirme aralığında stoksuz kalma riski oluşur; bu nedenle daha gevşek izlenen B ve C grubu kalemlerde uygulanır.

### 3.4 Stok Maliyetleri ve Ekonomik Sipariş Miktarı (EOQ)

| Maliyet Kalemi | Değişim Kaynağı | İçerik ve Örnek |
| :--- | :--- | :--- |
| **Edinme Maliyeti** | Miktar indirimi varsa değişir, yoksa sabittir | Satın alma veya üretim bedeli (ör. 50 telefon × 10.000 TL = 500.000 TL; 100 alımda birim fiyat 9.500 TL'ye inebilir) |
| **Sipariş Verme Maliyeti** | Sipariş sayısıyla artar, parti büyüklüğüyle ters ilişkilidir | Tedarikçi bulma, evrak, numune, kabul ve uluslararası ticarette bankadan ödeme güvencesi sağlayan [[Akreditif|akreditif (*letter of credit*)]] açma |
| **Stok Bulundurma Maliyeti** | Ortalama stokla, yani parti büyüklüğüyle artar | Depo kurma ve işletme, fire/bozulma, stoğa bağlanan sermayenin faiz ve alternatif maliyeti |
| **Stoksuzluk Maliyeti** | Eksik stok miktarı ve süresi | Talep sapmasından doğan planlanmamış stoksuzluk veya stok tutmak müşteri kaçırmaktan pahalıysa bilinçli yok deme/geç karşılama biçimindeki planlı stoksuzluk |

Sipariş verme ve stok bulundurma maliyetlerinin toplamı bir çukur oluşturur; stoksuzluk da eklendiğinde üç boyutlu bir çanak yüzeyi ortaya çıkar. Bu toplam maliyetin en düşük olduğu noktaya [[Ekonomik Sipariş Miktarı|ekonomik sipariş miktarı (EOQ)]] denir. Hesaplama 621.032 birim gibi pratikte anlamsız bir sayı verse bile gerçek katkısı şudur: Miktarı sağa ya da sola çekmenin toplam maliyeti nasıl etkilediğini ve tedarikçiden gelen miktar indirimi tekliflerinin toplam bütçeyi gerçekten düşürüp düşürmediğini gösterir. İçeride üretim yaparken parti büyüklüğü hesabında sipariş verme yerine üretime hazırlık maliyeti kullanılır; matematiksel yapı değişmez.

## 4. Kalite Yönetimi ve Kontrolü

### 4.1 İşletmede Kalitenin Yeri ve 8 Boyut

Üretimin maliyet düşürme, satış artırma ve kârlılığı büyütme hedefleri müşterinin ürünü kabul etmesine, yani beklentisini karşılayan [[Kalite|kaliteye]] ulaşmasına bağlıdır. Müşteri fiziksel bir ürünün kalitesini sekiz boyutun birleşimiyle değerlendirir:

1. **Performans:** Ürünün vaat ettiği temel işlevi yerine getirmesi (telefonda hız, çekim gücü veya kamera başarımı).
2. **Özellikler:** Ana faydanın yanında sunulan ek faydalar.
3. **Dayanıklılık:** Ürünün kullanım ömrünün uzunluğu.
4. **Güvenilirlik:** Kullanım ömrü boyunca performansın kesintisiz sürmesi ve ürünün zarar vermemesi (güvenlik).
5. **Estetik:** Ağırlık, renk, şekil, konfor, dokunma hissi ve koku gibi duyusal özellikler.
6. **Standartlara Uygunluk:** Düzenleyicilerin veya işletmenin koyduğu asgari koşulları sağlama. Tek başına kalite için yeterli değildir, ancak standart dışı ürün kaliteli sayılmaz.
7. **Servis Görme Yeteneği:** Satış sırası ve sonrasında tamir ile destek hizmetine erişim kolaylığı (mal ve hizmet karması).
8. **Algılanan Kalite:** İmaj, pazarlama ve kullanım deneyiminden beslenen algı. Ferrari'yi Lotus'la kıyaslayıp beğenmeyen sürücü örneğinde yüksek, ekmekte ise görece düşük etkiye sahiptir.

Fiyat bu sekiz boyutun içinde yer almaz. Fiyat kaliteyi belirlemez; maliyet ve müşteri ödeme isteğiyle denge içinde durur (pazarlamada prestij fiyatlaması algıyı etkilese bile her müşteri bunu kabul etmez).

### 4.2 Kalitenin Üç Aşaması

- **Tasarım Kalitesi:** Pazarlama geri bildirimi ve Ar-Ge/mühendislik süreçleriyle müşteri beklentisinin ürün tasarımına doğru yansıtılmasıdır.
- **Uygunluk Kalitesi:** Tasarımda belirlenen özelliklerin üretim süreçleriyle ürüne kazandırılmasıdır; üretim kontrolünün odak noktasıdır.
- **Performans (Kullanım) Kalitesi:** Ürünün müşterinin gerçek kullanımında gösterdiği kalitedir. Tasarım ve uygunluk tek başına yetmez; olası yanlış kullanımlar görsel uyarı ve müşteri eğitimiyle önlenmelidir. ABD'de mikrodalga fırında kedisini kurutan kullanıcının açtığı milyon dolarlık tazminat davası sonrası kullanım kılavuzlarına bu uyarının eklenmesi buna örnektir. Kaybedilen müşteriyi geri kazanmak, yeni müşteri kazanmaktan yaklaşık 10 kat daha pahalıdır.

### 4.3 İstatistiksel Kalite Kontrolü

Üretilen her parçayı tek tek inceleyen %100 muayene çok pahalı, yavaş veya test ürünü bozuyorsa (tahrip edici test) imkânsızdır. Bu yüzden örnekleme yoluyla karar veren [[İstatistiksel Kalite Kontrolü|istatistiksel kalite kontrolü]] uygulanır:

- **Kabul Muayenesi:** Ön kontrol (girdi) ve son kontrol (çıktı) aşamalarında yığından alınan örnekle yığının tamamı hakkında kabul veya ret kararı verilmesidir.
- **Süreç İçi Kontrol ve Kontrol Grafikleri:** Nihai üründe istenen özellikleri doğuran iç süreç değişkenlerinin hedef değer ile alt ve üst kontrol sınırları arasında izlenmesidir. Sistemin kendi yapısından gelen titreşim gibi kaçınılmaz salınımlar **genel neden**, gevşemiş vida ya da işçinin parçayı kaydırması gibi müdahale gerektiren sapmalar **özel neden** sayılır. Grafikte sınır dışına çıkıldığında veya çıkma eğilimi görüldüğünde sürece müdahale edilir.

### 4.4 Kalite Maliyetleri, Optimum Düzey ve İyileştirme

| Ana Grup | Alt Kalem | Kalite Düzeyi Arttıkça Seyri | Örnekler |
| :--- | :--- | :--- | :--- |
| **Kaliteyi Sağlama Maliyetleri** | Önleme maliyetleri | Artar | Kalite sistemi kurma, test prosedürü geliştirme, eğitim, donanım alımı |
| **Kaliteyi Sağlama Maliyetleri** | Ölçme ve değerleme maliyetleri | Artar | Örnek alma, test işçiliği ve malzemesi, tahrip olan numuneler, stok sayımı |
| **Başarısızlık Maliyetleri** | İç başarısızlık maliyetleri | Azalır | Müşteriye gitmeden yakalanan fire, yeniden işleme (*rework*), kapasite kaybı, gecikme |
| **Başarısızlık Maliyetleri** | Dış başarısızlık maliyetleri | Azalır | Müşteride çıkan iade, tazminat, ceza, yeniden gönderim, otomobil geri çağırma, itibar ve müşteri kaybı |

Sağlama ve başarısızlık maliyetleri toplandığında toplam maliyet önce düşer, belirli bir eşikten sonra yeniden yükselir. Bu dip noktaya [[Optimum Kalite Düzeyi|optimum kalite düzeyi]] denir. Bu eğri nedeniyle "%100 koşulsuz müşteri memnuniyeti" söylemi ekonomik olarak sınırsız biçimde uygulanamaz.

Kalite beklentisi hem müşteriler arasında hem aynı müşteride zamanla (aynı markadan ikinci otomobili alırken olduğu gibi) yükselir. Bu nedenle iyileştirme zorunludur. [[Kaizen]] çalışan geri bildirimlerini katarak küçük adımlarla sürekli iyileştirme sağlar; süreçlerin tıkandığı noktada ise köklü yenileme getiren [[Değişim Mühendisliği|değişim mühendisliği (BPR)]] devreye girer.

**Not:** BPR ve BPM zaman zaman birlikte anılsa da yerleşik literatürde BPM (*Business Process Management*) süreçlerin sürekli yönetimini, BPR (*Business Process Reengineering*) ise süreçlerin kökten yeniden tasarımını ifade eder. Müşterinin eğitilmesi ve akıllı cihazlardan gelen geri bildirimlerin toplanması da iyileştirme döngüsünü besler.

## 5. Verimlilik, Ekonomiklik, Performans Ölçümü ve Üretim Bilişimi

### 5.1 Verimlilik (Fiziksel Ölçüm)

[[Verimlilik]], birim girdi başına elde edilen fiziksel çıktıdır (`Çıktı / Girdi`). Örneğin 10 adam-saatte 100 ürün üretmek 10 adet/adam-saat, aynı sürede 120 ürün üretmek 12 adet/adam-saat (%20 verimlilik artışı) sağlar. İşçinin saat ücreti 10 TL'den 12 TL'ye yükseldiğinde parasal oran iki durumda da 1 adet/TL görünür; oysa fiziksel verimlilik %20 arttığı için ücret artışına karşın birim maliyet artmamıştır. Parasal ölçüm verimliliği maskeler.

Tek bir faktörün (işgücü veya enerji) ölçümü *kısmi verimlilik*, tüm faktörlerin birlikte ölçümü *toplam faktör verimliliği*dir. Adam-saat, makine-saat ve kilogram gibi farklı birimleri toplamak için ortak birim olarak para kullanılsa bile dönemler arası karşılaştırmada aynı baz fiyatlar kullanılarak fiyat değişiminin maskeleyici etkisi temizlenir.

Verimlilik endeksi matematiksel olarak beş biçimde yükselir: Çıktı artarken girdinin azalması (pratikte en zoru), çıktı sabitken girdinin azalması, girdi sabitken çıktının artması, çıktının girdiden hızlı artması ve girdinin çıktıdan hızlı azalması. Uygulamada bunu uzmanlaşma, iş bölümü, eğitim (öğrenme eğrisi), bakım ve teknoloji/otomasyon yatırımları, motivasyon araçları (ikramiye, sosyal olanaklar, adalet duygusu), daha kaliteli malzeme ve fireyi azaltan ürün tasarımı (parçaları yuvarlak yerine dikdörtgen kesmek) sağlar. Bu yatırımların neredeyse tamamı değişken değil **sabit maliyetleri** artırır.

### 5.2 Rantabilite ve Ekonomiklik İlişkisi

[[Rantabilite]] (`Kâr / Sermaye`) yatırılan sermayenin getirisini ölçer. [[Ekonomiklik]] ise dönemlik satış gelirinin üretim faktörleri harcamasına oranıdır ve üretilenin tamamının satıldığı teorik durumda verimliliğin parasal ifadesine dönüşür:

`Ekonomiklik = (Üretim Miktarı × Ürün Fiyatı) / (Faktör Miktarı × Faktör Fiyatı) = Verimlilik × (Ürün Fiyatı / Faktör Fiyatı)`

Bu denklem iki önemli sonucu gösterir: Verimlilik artsa bile faktör fiyatları çok yükselirse ekonomiklik düşebilir, ancak verimlilik artmasaydı işletme daha ağır zarar ederdi. Tam tersine verimlilik düştüğü hâlde ürün fiyatı yükselip faktör fiyatı düşerse ekonomiklik artabilir; bu durumda işletme şans kârı elde etmiş, kaynaklarını ise kötü kullanmıştır.

### 5.3 Etkinlik (*Efficiency*) ve Etkililik (*Effectiveness*)

- **Etkinlik:** Bir kaynağın standart performansı ile gerçek performansı arasındaki orandır. Günlük standardı 100 birim olan makine 150-200 birim çıkarıyorsa standart yanlış hesaplanmıştır ya da kaliteden ödün veriliyordur; 50 birim çıkarıyorsa arıza veya talep kısıtı vardır.
- **Etkililik:** Planlanan performans ile gerçek performans arasındaki orandır. Makineden 50 birim üretmesi planlanıp 55 birim alınması kontrolsüzlük ve israf, 45 birim alınması ise teslimat ve stok riski doğurur.

**Not:** Klasik yönetim literatüründe *efficiency* kaynak kullanım verimini (işi doğru yapmak), *effectiveness* ise hedefe ulaşmayı (doğru işi yapmak) tanımlar; üretim kontrolünde ise bu kavramlar standart-gerçek ve plan-gerçek oranlarıyla operasyonel hâle getirilir. Bu ölçütler iktisattaki [[Ölçeğe Göre Getiri|ölçeğe göre getiri]] (artan, azalan, sabit getiri) kavramıyla da dolaylı biçimde ilişkilidir.

### 5.4 Çağdaş Üretim Kontrol Sistemleri (MES)

İş güvenliği ve çalışan performansının denetimi tarihsel olarak ayrı kalite birimleriyle yürütülürken günümüzde bilgi teknolojileri ve büyük veri sistemleriyle desteklenmektedir. Kurumsal kaynak planlaması (ERP) yazılımlarından bağımsız ya da onlarla bütünleşik çalışabilen [[Üretim Yürütme Sistemleri|Üretim Yürütme Sistemleri (MES - *Manufacturing Execution Systems*)]], üretimin sahada fiilen yürütülmesini anlık izler ve kontrol eder.