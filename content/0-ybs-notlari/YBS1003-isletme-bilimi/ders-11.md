---
created: 2026-12-4
title: "11- Yalın Düşünce, Pazarlama Sistemi, Tüketici Davranışı ve Ürün Stratejisi"
---

# Yalın Düşünce, Pazarlama Sistemi, Tüketici Davranışı ve Ürün Stratejisi

## Bütüncül Çerçeve: Değerden Müşteriye Akış

Üretim sistemi müşterinin ihtiyacını karşılayan çıktıyı yaratır; ancak işletmenin yaşaması iki ayağa bağlıdır. İçeride müşteriye fayda katmayan her türlü israf **[[Yalın Üretim|yalın düşünce]]** ile ayıklanır, dışarıda ise ürün doğru yer, zaman ve mülkiyet koşullarıyla **[[Pazarlama|pazarlama sistemi]]** üzerinden müşteriye ulaştırılır. Bu akış; yalın ilkelerden stratejik pazarlamaya, oradan veri sistemleri, tüketici psikolojisi, pazar bölümleme ve 4P karmasının ilk ayağı olan toplam ürün tasarımına uzanır.

```mermaid
flowchart TD
    A["Yalın Düşünce ve Üretim<br/>(Muda, Mura, Muri, Çekme, Kanban)"] --> B["Pazarlama Sistemi ve Strateji<br/>(Zaman, Yer, Mülkiyet + SWOT)"]
    B --> C["Pazarlama Bilgi Sistemi<br/>(Müşteri Bilgisi, CRM, Büyük Veri)"]
    C --> D["Tüketici Davranışı<br/>(Neden ve Nasıl Alır? + Pişmanlık)"]
    D --> E["Pazar Yaklaşımı ve Bölümleme<br/>(Kitlesel, Farklılaştırma, Hedef)"]
    E --> F["4P Karması: Toplam Ürün<br/>(Nitelik, Ambalaj, Etiket, Marka, Hizmet)"]
    F -.->|"Geri Bildirim"| C
```

---

## 1. Yalın Düşünce ve Yalın Üretim

### 1.1 Özü, Tarihsel Kökeni ve Fordizm Karşıtlığı

İngilizce *lean* kavramından gelen **[[Yalın Düşünce|yalın düşünce]]**, basitlik demek değildir; yalın bir sistem teknik olarak karmaşık olabilir. Temel kuralı nettir: **Müşteriye değer yaratmayan tüm unsurların sistemden çıkarılması.** Değeri tanımlayan müşteridir (bkz. [[1- İşletme, Değer-Bedel Dengesi ve Üretim Faktörleri#Değer (Value) ve Bedel (Cost/Total Sacrifice) Dengesi|değer-bedel dengesi]]). Buna karşın işletmelerde değer üretmeyen adımlar üç nedenle birikir:

1. Zamanında değer için kurulan sistemin değişime uyum sağlayamaması.
2. Sistemin iyi planlanıp yönetilmemesi.
3. Yapıyı bozmadan çıkarılamayan ama yapılmak zorunda olunan ara işler.

Temeli **[[Toyota Üretim Sistemi]]** (*Toyota Production System*) olan bu model Türkiye'ye **Tam Zamanında Üretim** (*Just-in-Time*), ABD'de genelleştirilerek dünyaya **Yalın Üretim** adıyla yayıldı. Üçü pratikte aynı yapıyı anlatır; bugün ofis ve hizmet süreçlerinde **yalın yönetim** adıyla uygulanır.

II. Dünya Savaşı sonrası ordu beslemesi yasaklanan Japonya, askerî harcamaların ekonomik döngüsünden yoksun kalınca dış ticaretle büyümeye mecbur kaldı. Toyota'nın yıllık üretimi Ford'un aylık üretiminin altındaydı ve Japon malları kalitesiz algılanıyordu. Amerikalı **W. Edwards Deming** Japonya'da kalite yönetimini yayarken Toyota da Ford'u yerinde inceledi. Geniş kıtaya ve bol kaynağa dayanan Fordist seri üretim, fiziki alanı ve kaynağı kıt ada ülkesi Japonya'ya uymadı. Fordizmin dar noktasal uzmanlaşması ve bireyselliğine karşı yalın sistem, birden fazla işi yapabilen **çok fonksiyonlu, esnek çalışanlar** ve **takım çalışması** üzerine kuruldu.

*Saha Örnekleri:*
- **PET Şişe Üretimi:** 2,5 litrelik kola şişeleri ham granül plastikten enjeksiyonla küçük ön form hâlinde üretilir. Dolum tesisinde kapağı hariç gövdesi ısıtılıp iki parçalı soğuk kalıba alınır; boru aşağı bastırırken 10-15 bar hava verir, dibe inince basınç 40 bara çıkar ve şişe kalıp duvarında soğuyup son şeklini alır (bkz. [[Üretim İşlevi, Sistem Tasarımı ve İşyeri Düzeni#1.1 Üretimin Tanımı ve Şekil Faydası|şekil faydası]]).
- **[[Karanlık Fabrika]]:** Üretim alanında insan bulunmadığı için ışığa ihtiyaç duymayan tam robotik tesislerdir (bkz. [[1- İşletme, Değer-Bedel Dengesi ve Üretim Faktörleri#Üretim Faktörleri Mimarisi|emek ve otomasyon]]). Türkiye'de ilki Gaziantep'te, ikincisi Manisa'da cam ve beyaz eşya alanında (Çağdaş Cam) faaliyete geçmiştir.

### 1.2 İsrafın Üç Boyutu: Muda, Mura ve Muri

| Kavram | Anlamı | Temel Kaynakları ve Etkisi |
| :--- | :--- | :--- |
| **[[Muda]]** | Doğrudan israf (değer yaratmayan faaliyetler) | **İç taşıma:** Az sayıdaki katma değerli taşıma dışında tüm taşımalar israftır, olabildiğince azaltılır. **Hata ve yeniden işleme (*rework*):** Baştan doğru yapılmayan iş hem harcanan kaynağı hem düzeltme maliyetini boşa çıkarır, kapasiteyi düşürür. **Stok:** Müşteri ihtiyacı olan tek şişeyi ister; 1 milyon şişe stok değer üretmez. Geçiş kayıpları ve kullanılmayan yetenekler de muda sayılır. |
| **[[Mura]]** | Dengesiz üretim / iş akışı | Bir gün 100, ertesi gün 500, sonra 300 adet üretmek gibi dalgalı akış. Kapasite dengesizliği yanında hızı değiştirmek için harcanan ek kaynaklar maliyeti büyütür. |
| **[[Muri]]** | Aşırı yükleme | Çalışanın veya donanımın iş yükünün yapabileceği sınırların ötesinde ya da sürekli zorlayıcı eşikte tanımlanması. Arızaya, iş kazasına ve maliyet artışına yol açar; sürdürülebilir değildir. |

### 1.3 Temel İlkeler, Çekme Sistemi ve Kümelenme

- **Dengeli Üretim, Parti Büyüklüğü ve SMED:** Yalın sistem sabit hızda dengeli üretim ve idealde **tek parça akışı** hedefler. Bir üretim döngüsünde tek üründen üretilecek miktar olan **[[Parti Büyüklüğü|parti büyüklüğü]]** büyüdükçe hem stok (muda) artar hem de bir hata çıktığında çok daha fazla ürün bozulur. Çok çeşitli üretimde partiyi küçültmenin engeli, saatlerden günlere süren **setup (üretime hazırlık)** kayıplarıdır (bkz. [[Üretim İşlevi, Sistem Tasarımı ve İşyeri Düzeni#2.4 Süreç Örgütlenmesine Göre Sistemler|parti tipi üretim]]). Teknoloji yanında **[[SMED]]** (*Single-Minute Exchange of Dies*) tekniğiyle kalıp değişimi ve hazırlıklar **10 dakikadan kısa süreye** (tek haneli dakika) indirilerek çeşitlilik stok şişirmeden yönetilir. Bunun için ürün tasarımı ile üretim sistemi tasarımı baştan uyumlu kurulmalıdır.
- **İtme Yerine Çekme Sistemi ve Kanban:** Geleneksel *itme* sisteminde önceki aşama bitirip sonrakine iter, arada yarı mamul stoğu birikir. Yalın **[[Çekme Sistemi|çekme sisteminde]]** sonraki aşama ihtiyacı doğrultusunda önceki aşamadan çeker; idealde akış müşterinin talebiyle başlar. Bunu işleten Japonca "kart" anlamındaki **[[Kanban]]** (eskiden kart, bugün dijital), istasyon mevcut işini bitirmeden önceki aşamaya ne kadar ürünün hangi saatte gerekeceğini bildirerek stoksuz akış sağlar.
- **Sıfır Stok İdeali, Tedarikçi İlişkisi ve Kümelenme:** Sıfır stok pratikte idealize bir hedeftir ve stok yükünü tedarikçiye yıkmak demek değildir; tedarikçilerin de küçük partilerle, yakın etkileşimle çalışması gerekir. Kocaeli'deki **Hyundai** fabrikası otomobil koltuklarında yalnızca **2 saatlik stokla** çalışır; çünkü koltuk fabrikası hemen karşıdadır. Aynı sektöre hizmet eden firmaların belirli bir bölgede toplanmasına **[[Kümelenme|kümelenme]]** denir. İzmir Altındağ'daki MTK Sitesi (tekstil-konfeksiyon) ve Işıkkent Ayakkabıcılar Sitesi (deri, taban, dikiş bir arada) sektörel kümelenme örnekleridir. Günümüzde Uzak Doğu bağımlılığı ve ölçek baskısı yerel kümelenmeleri zorlarken, Avrupa'da bir otomotiv fabrikasının kapanması çevresindeki yan sanayiyi de yıkmaktadır. Avrupa'nın gümrük duvarlı **"Made in Europe"** politikası bu kümelenmeyi kıta ölçeğinde koruma çabasıdır.

### 1.4 Destekleyici Araçlar

- **[[Kaizen]]:** Değişen müşteri beklentilerine uyum için hattaki çalışanların küçük önerileri dâhil tüm süreçlerin sürekli iyileştirilmesidir (bkz. [[Üretim Sistemlerinde İş Tasarımı, Planlama ve Kontrol#4.4 Kalite Maliyetleri, Optimum Düzey ve İyileştirme|kalite iyileştirme]]).
- **[[Değer Akışı Haritalama]]:** Her süreç adımının müşteriye nasıl değer kattığını matematiksel olarak analiz edip iyileştirme hesabı yapar.
- **[[5S]]:** Japonca *Seiri, Seiton, Seiso, Seiketsu, Shitsuke* adımlarından oluşan iş yeri düzenidir. Amaç, ortamda gereksiz eşya bırakmamak ve gereken her şeye **10 saniye içinde** erişmektir: Sınıflandır/ayıkla (gereksizleri çıkar, nadir gerekenleri uzağa koy), düzenle (her şeyin yeri belli), temizle (temiz ortam kalite hatalarını görünür kılar), standartlaştır ve sürdür.
- **[[6 Sigma|Altı Sigma]]:** 1 milyon işlemde beklenen hata sayısını **3,4'e** indiren kalite mükemmelliği düzeyidir. Saf matematiksel karşılığı milyarda ~7 iken, süreç kayma potansiyeli eklenerek milyonda 3,4 hesaplanır.

---

## 2. Pazarlama İşlevi, Sistem Yapısı ve Stratejik Planlama

### 2.1 Üç Temel Fayda ve Kapsam

Üretilen malı satmak zorunludur, ama **[[Pazarlama|pazarlama]]** yalnızca satış yapmak değildir. Üretim *şekil faydası* sağlarken pazarlama üç fayda yaratır:

1. **Yer Faydası:** Aydın Nazilli'de dolan suyun veya Çin'de üretilen telefonun tüketicinin bulunduğu yere ulaşması.
2. **Zaman Faydası:** Üretim ile tüketim zamanının örtüştürülmesi (haftalar önce dolan suyun bugün içilmesi, sabah 4-5'te pişen ekmeğin öğlen hazır beklemesi).
3. **Mülkiyet Faydası:** Teklif talebi, teklif, anlaşma, sözleşme, teslimat ve ödeme yoluyla sahipliğin ve kullanım hakkının yasal devri.

Müşteriye en yakın birim olan pazarlama; ihtiyacın tespitinden ürünün tanımlanmasına, pazarda yer alma koşullarının (**pazarlama karması**) kurulmasından satış sonrası takibe kadar uzanır. Yalnızca mallar değil; **hizmetler, fikirler ve örgütler** de pazarlanır (siyasi görüşler, Galatasaray taraftarlığı, hatta dersin işletmeciliği benimsetmesi). Her zaman para karşılığı yapılmaz; formel ve informel biçimleri vardır.

### 2.2 Pazarlama Sistemi ve Müşteri Sadakati Ekonomisi

Pazarlama sistemi şu bileşenlerden oluşur:
- **Girdiler:** Fiziksel ve parasal kaynaklar yanında **en önemli girdi müşteri bilgisidir** (kimdir, nerededir, ne ister).
- **Süreçler:** Satış ve tutundurma (*promotion*: reklam, mağazada görevlinin ikna ettiği **kişisel satış** vb.).
- **Aracılar:** Distribütör ve perakendeciler gibi dağıtım kanalı unsurları.
- **Çıktılar:** Satışlar ve **müşteri memnuniyeti**.
- **Geri Bildirim:** Aracı performansını ve satış oranlarını izleyerek sistemi düzeltir.

Müşteri memnuniyeti doğrudan maliyet hesabıdır: Kaybedilmiş, kızgın bir müşteriyi geri kazanmak, yeni müşteri kazanmaktan literatür ortalamasına göre **10 kat** (1'e 10) daha pahalıdır. Memnun müşteri deneyimini ortalama **4 kişiye**, memnun olmayan ise ortalama **14 kişiye** aktarır; sosyal medyada bu etki takipçi sayısıyla katlanır.

### 2.3 Pazar Kavramı ve Pazar Türleri

İktisatta pazar alıcılarla satıcıların buluştuğu yerdir; işletme özelinde ise satıcı tektir. Dolayısıyla pazarlamada **pazar**, işletmenin **mevcut ve potansiyel müşterilerinden** oluşan alandır (potansiyel müşteriler kâr artışı için dâhil edilir). İki temel pazar türü farklı alt sistemler gerektirir (bkz. [[3- İşletmelerin Tipolojisi: Sektörel, Mülkiyet, Ölçek ve Hukuki Statü Dinamikleri#2. Hedef Müşteri Kitlesine Göre Sınıflandırma|müşteri sınıflandırması]]):

| Ölçüt | [[Tüketici Pazarı]] | [[Endüstriyel Pazar]] (Örgütsel) |
| :--- | :--- | :--- |
| **Alım Amacı** | Bireysel kullanım | Başka bir üretimde girdi olarak kullanım |
| **Sayı ve Hacim** | Çok müşteri, tekil alım (1 şişe su) | Az müşteri, büyük alım (koliyle su) |
| **Koşullar ve Mecra** | Standart sunum; TV, kitle medyası reklamları | Özel ürün tanımı, farklı ödeme/nakliye; sektörel dergi, fuar |

### 2.4 Stratejik Pazarlama Planlaması ve SWOT (GZFT)

İşletme stratejisi pazarlama stratejisini çizer (bkz. [[6- Kapasite Planlaması#Yönetim kademeleri ve kararlar|karar düzeyleri]]). Planlama; hedef pazarı ve **[[Pazarlama Karması|4P karmasını]]** (*Product* [Ürün], *Price* [Fiyat], *Place* [Yer/Dağıtım], *Promotion* [Tutundurma]) belirler. Analizde **[[SWOT Analizi|SWOT (GZFT)]]** (Güçlü/Zayıf yanlar, Fırsatlar/Tehditler) kullanılır, ama kâğıdı dörde bölüp madde yazmak yetmez; ilişkiler kurulmalıdır:

- **Dış Çevre (Fırsatlar/Tehditler):** [[2- Dış Çevre, Amaçlar ve İşletmelerin Sınıflandırılması#Dış Çevre Analizi (5+1 Modeli)|5+1 dış çevre modeli]] (ekonomik, sosyo-kültürel, yasal-politik, teknolojik, doğal + uluslararası çevre).
- **İç Çevre (Güçlü/Zayıf Yanlar):** Pazarlamanın kendi imkânları yanında diğer işletme fonksiyonları sınırları çizer; üretim kapasitesi, finansman ya da personel olmadan "pazarın %90'ını alma" stratejisi yürümez.
- **İşletme Dışı Unsurlar:** Pazarlama sistemi %100 işletme kontrolünde değildir. Suyu satan yurt kantini veya market işletmeye ait olmasa da dağıtım kanalının parçasıdır; dolayısıyla güçlü ve zayıf yanlar kısmen bu dış aracılardan da doğar.

---

## 3. Pazarlama Bilgi Sistemi, CRM ve Büyük Veri

Müşteri bilgisini toplayıp işleyen ve sistem performansını izleyen yapı **[[Pazarlama Bilgi Sistemi|pazarlama bilgi sistemidir]]**. Başlıca yazılım ve sistem aracı olan **[[CRM]]**, müşterinin kim olduğunu, ne zaman, neyi, ne kadar ve ne sıklıkla aldığını izleyerek hem kişiselleştirilmiş sunum hem tekrar satış sağlar ("tekrar alma zamanınız geldi" bildirimleri). Belirli konularda derinleşmek için ayrıca **[[Pazar Araştırması|pazar araştırması]]** (paneller, deneme kullanımları) yapılır.

Veri temelde **gözlem** demektir. **Geleneksel veride** sabit periyotlar vardır (iki ölçüm arası değişim görülmez) ve analiz araştırmacının kurduğu ön varsayıma ("sıcaklık ile nem ilişkilidir") dayanır. **[[Büyük Veri|Büyük veride]]** ise periyot neredeyse anlığa iner, veri eş zamanlı çok katmanlı akar ve ön varsayım olmadan yeni ilişkiler çıkarılır. Böylece çevrim dışı simülasyonlar kolaylaşır, hangi reklamın hangi mecrada ne zaman etki edeceği kesine yakın tahmin edilir.

Kasada telefona gelen onay kodları, kişisel verilerin "üçüncü taraf iş ortaklarıyla paylaşımı" iznidir (hizmet kişisel veri gerektirmiyorsa vermeme hakkı vardır). Sıradan bir telefonda bile 12-13 sensör veri üretir; tarayıcıda aranan veya konuşulan ürünün sosyal medyada çıkması bu paylaşımın sonucudur. Tüketicinin bu bombardımana alışması **kurbağa benzetmesiyle** açıklanır: Yavaşça ısınan sudaki kurbağa değişimi fark etmeden uyum sağlar. Sosyal medya ve *influencer* pazarlaması tutundurmayı değiştirmiştir; ama Instagram'da porselen tabakta görünen yemeğin restoranda metal tabakta kâğıt üstünde gelmesi gibi, reklam algısı ile gerçek ürün her zaman örtüşmez.

---

## 4. Tüketici Davranışı: Müşteri Neden ve Nasıl Alır?

### 4.1 Satın Alma Nedenleri

İhtiyacın yanında satın alma nedenini üç grup faktör şekillendirir:

1. **Sosyal Faktörler:** Sosyal sınıf, alt sınıf ve kültür (Türkiye'de müteahhitlerin benzer araçlara yönelmesi, bölgesel zeytinyağı ve et alışkanlıkları) ile **referans gruplar** (aile, arkadaş çevresi, ünlüler, sporcular; "onda var bende de olsun").
2. **Psikolojik Faktörler:** (Birbirinden ayrı değil, iç içe çalışırlar.)
   - **Algılama:** Zannetmek (inanç) değil, duyularla veri almaktır. Markette ızgara sucuk kokusu/tadımı, Ebebek mağazalarındaki bebek pudrası kokusunun beyinde bebek bakımıyla eşleşmesi, hızlı tüketim yerlerinde hızlı / uzun kalınması istenen yerlerde yavaş müzik çalınması (spor salonunda hızlı müziğin devamlılığı desteklemesi) ve marka adlarında harf-ses dizilimi algı yönetimine örnektir.
   - **Öğrenme:** Fayda ve kullanım öğrenildikçe alım kolaylaşır (reklamlar, tadımlar, otomobil deneme sürüşü).
   - **Tutum ve İnançlar:** Tutum (*attitude*), bir nesneye karşı bakış açısı, algı ve davranışlar kümesidir. İnançlar pazarı sınırlar ("Müslüman mahallesinde salyangoz satılmaz", domuz eti).
   - **Kişilik ve Zaman Baskısı:** Acelecilik gibi kişilik özellikleri doğrudan **"neden"** değil, **"nasıl"** satın alındığını etkiler; "neden" üzerinde yalnızca algıyı değiştirerek (örneğin keskin damak tadı) dolaylı rol oynar. Zaman baskısı da "nasıl" sürecinde etkilidir.
3. **Durumsal Faktörler:** **Satın almayı yapan ile kararı veren kişi farklı olabilir.** AVM'lerde yönü çoğunlukla çocuklar belirler; bu yüzden çocuk etkinlikleri ve kadınlara/çocuklara dönük reklamlar erkeklere yönelik olanlardan çok daha fazladır. Elektrikli el aleti gibi istisnalar hariç otomobil ve beyaz eşyada bile karar verici ile alıcı ayrışabilir.

### 4.2 Satın Alma Karar Süreci ve Bilişsel Pişmanlık

Kolayda mallarda (ekmek, su) hızla geçilen, beğenmeli, özellikli ve aranmayan mallarda derinleşen satın alma süreci beş aşamada işler:

```mermaid
flowchart LR
    S1["1. İhtiyacın Doğması"] --> S2["2. Alternatifleri Belirleme<br/>(İnternet ve YZ Etkisi)"]
    S2 --> S3["3. Alternatifleri Değerlendirme"]
    S3 --> S4["4. Satın Alma Kararı"]
    S4 --> S5["5. Alım Sonrası Davranış<br/>(Bilişsel Pişmanlık)"]
```

İnternet ve yapay zekâ sayesinde tüketici çok daha fazla alternatifi ayrıntılı kıyaslayabilmekte, bu da pazarlamayı araç bakımından kolaylaştırırken rekabet bakımından zorlaştırmaktadır. Süreç kasada bitmez: Telefon, bilgisayar veya otomobil alan müşterinin kutuyu açmadan "Keşke diğerini alsaydım" demesi ya da arkadaşının "Bu çöp" yorumuyla ürünü iade etmeye yönelmesi **[[Bilişsel Pişmanlık|bilişsel pişmanlıktır]]** (*cognitive dissonance*). Ekmekte pek yaşanmayan bu davranış alım sonrası süreçlerle yönetilmelidir.

---

## 5. Pazar Yaklaşımları ve Pazar Bölümleme

İşletme pazara üç yaklaşımdan biriyle girer:
- **[[Kitlesel Pazarlama]] (Yığın):** Tüm müşterilere aynı standart ürünü sunmak.
- **[[Ürün Farklılaştırması]]:** Aynı amaca yönelik farklı özellik/boyutlar sunup seçimi müşteriye bırakmak (0,5 L, 1,5 L, 5 L su; bir otomobilin onlarca donanım versiyonu). Kitlesel olarak pazarlanabilir.
- **[[Hedef Pazarlama]]:** Sınırlı bir kesim seçip tüm kaynakları ve tasarımı ona odaklamak (hamile giyim; yalnızca gıda sektörüne ya da bebek ürünü üreticilerine özel hijyenik çelik sac üretimi).

Hedef pazar için önce pazarı rasyonel, belirgin ve erişilebilir parçalara ayıran **[[Pazar Bölümleme|pazar bölümleme]]** yapılır: **demografik** (yaş, cinsiyet, gelir, sınıf), **coğrafi**, **davranışsal** (organik ürün için ekstra çaba harcayanlar) veya **endüstriyel/sektörel**. Seçimde üç ölçüt aranır: **(1) kâr potansiyeli**, **(2) devamlılık ve büyüme potansiyeli**, **(3) erişilebilirlik.** Hedef pazarlama kaynakları odakladığı için yüksek etkinlik sağlar; ancak aynı dar alana daha büyük kaynakla giren rakip pazarı hızla ele geçirebilir.

---

## 6. Pazarlama Karmasının İlk Unsuru: Ürün (*Product*)

### 6.1 Katmanlı Yapı ve Tutsak Ürün Ayrımı

Ürün soğan gibi üç katmandan oluşan bir **[[Toplam Ürün|toplam üründür]]**:
1. **Öz Ürün:** Beklenen temel fayda (suda susuzluğu gidermek).
2. **Gerçek Ürün:** Faydayı sunan fiziksel varlık (şişe, miktar, ambalaj; telefon kutusundan çıkan kablo ve adaptör).
3. **Genişletilmiş Ürün:** Ürünü destekleyen ek hizmet ve güvenceler (buzdolabında teslimat, kurulum, servis ve garanti).

Kutudan çıkmayan, ama kullanımın sürmesi için ayrıca alınması gereken yazıcı kartuşu ve tıraş bıçağı yedeği gibi bağlantılı ürünler genişletilmiş ürün değil **[[Tutsak Ürün|tutsak üründür]]** (fiyatlamada *tutsak ürün fiyatlaması* olarak ele alınır; bazen makineyle kartuş birlikte, tek kartuştan ucuza satılır).

### 6.2 Toplam Ürün Kararları

1. **Ürün Nitelikleri:** Temel faydayı sağlayan teknik özellikler (suyun pH değeri vb.).
2. **Ambalajlama:** Etiketten ayrıdır; ana işlevi ürünü **korumak**, muhafaza etmek, lojistiği ve bazı ürünlerde satışı kolaylaştırmaktır ("sessiz satıcı": şık şişeli kozmetik veya içecekte etkilidir, standart dikdörtgen telefon kutusunda koruma baskındır). **Bireysel ambalaj** sunum ve korumaya, **endüstriyel ambalaj** (24'lü paket, palet) lojistiğe odaklanır. Cam yerine plastik şişe seçimi sağlık algısı ile ağırlık, yakıt ve palet kapasitesi maliyetlerinin dengesidir (bkz. [[Üretim Sistemlerinde İş Tasarımı, Planlama ve Kontrol#4.1 İşletmede Kalitenin Yeri ve 8 Boyut|kalitenin sekiz boyutu]]).
   - *Vestel Vakası:* İhraç çamaşır makinelerinde ambalaj içindeki hortuma yükleme sırasında binen baskı gövdeleri ezdiği için **1,5 milyon euro** zarar doğmuş; köpük kalıbına hortum yuvası açılmasıyla 20-30 bin euro maliyetle bu zarar önlenmiştir.
3. **Etiketleme ve Markalama:** **[[Etiketleme|Etiket]]**, ürünü tanımlayıp bilgi aktararak müşterinin öğrenmesini destekler (içerik, üretim/STT/TETT, saklama koşulları, yasal bilgiler) ve marka logosunu ambalaja basmaktan ucuza taşır. **[[Markalama|Marka]]** tarafında her ürünün bir adı olabilir ama her ürün tanınır marka değildir (pazardaki meyve-sebze markasızdır). Güçlü marka, tüketicinin değerlendirme sürecini ve arama maliyetini kısaltır, sürekli kalite güvencesi verir ve müşteriyi işletmenin diğer ürünlerine yönlendirir. İsim, logo, renk, slogan ve harf-ses dizilimi markanın parçasıdır. Yıldız anlamıyla seçilen otomobil adı *"Nova"*nın İspanyolcada *"No va"* ("gitmez") anlamını çağrıştırması yanlış adlandırma riskine klasik örnektir. *(Not: Güncel literatür Chevrolet Nova'nın Latin Amerika'da aslında iyi sattığını ve bunun bir şehir efsanesi olduğunu belirtse de, marka adının hedef dil ve kültürde sınanması zorunludur.)*
4. **Genişletilmiş Ürün Hizmetleri:** Servis ağının yaygınlığı, erişim kanalları ve garanti politikaları (2-3 yıl veya ücretli uzatılmış garanti) rastgele belirlenmez; işletmeler arıza olasılıklarını, onarım maliyetini ve kâr marjını **istatistiksel risk hesabıyla** modelleyip fiyatlar.