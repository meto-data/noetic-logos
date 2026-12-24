---
created: "2026-12-18"
title: "13- Finansman İşlevi, Finansal Tablolar, Finansman Kaynakları ve Finansal Piyasalar"
---

# Finansman İşlevi, Finansal Tablolar, Finansman Kaynakları ve Finansal Piyasalar

## Bütüncül Çerçeve

Pazarlama üretilen malı gelire çevirir (bkz. [[ATLAS/0-ybs-notlari/YBS1003-isletme-bilimi/ders-12|Pazarlama Karması]]). Tüm bu çarkın dönebilmesi için ise **[[Finansman]]** işlevinin kurduğu denge gerekir. Finansman çoğu zaman dar biçimde "para bulmak" sanılır. Oysa asıl mesele işletmenin faaliyetlerinde kullandığı varlıklarla bu varlıkları edinirken dayandığı kaynakların süresini, maliyetini ve riskini eşleştirmektir. Bu yapı dört bağlantılı katmanda işler: önce varlık ihtiyacı planlanır, ardından durum finansal tablolarla okunur, sonrasında kısa ve uzun vadeli yabancı kaynaklarla öz kaynaklar arasında seçim yapılır ve tüm bu kararlar faiz, enflasyon, reel getiri ve piyasa koşulları içinde tartılır.

```mermaid
flowchart TD
    A["Varlık İhtiyacı<br/>(Dönen ve Duran Varlıklar)"] --> B["Finansman İşlevi<br/>(Planlama, Kaynak Sağlama, Raporlama, Değerlendirme)"]
    B --> C["Finansal Tablolar<br/>(Bilanço, Gelir Tablosu, Nakit Akım Tablosu, Proforma)"]
    C --> D["Kaynak Karması (Pasif)<br/>(Kısa/Uzun Vadeli Yabancı Kaynak + Öz Kaynak)"]
    D --> E["Ekonomik Ortam ve Piyasalar<br/>(Faiz, Enflasyon, Risk, Reel Getiri, Para/Sermaye Piyasaları)"]
    E -.->|"Maliyet ve Risk Geri Bildirimi"| B
```

---

## 1. Finansman İşlevinin Özü: Kaynak, Varlık ve Temel Görevler

### 1.1 Para Değil Kaynak Kullanımı ve Takas Gerçeği

İşletmenin faaliyetlerini sürdürmesi için gereken şey doğrudan para değildir; makine, ham madde, emek ve bilgi gibi kaynaklardır (bkz. [[ders-1#Üretim Faktörleri Mimarisi|üretim faktörleri]] ve [[ders-7-8#2.1. İşletme kaynakları ve bilginin stratejik konumu|işletme kaynakları]]). Çoğu zaman bu kaynaklar parayla alınır ama tek yol bu değildir.

İnsanoğlu takası ilkel çağlara ait saysa da güncel ticarette organize ya da dağınık takas piyasaları yaşamaya devam eder. Taşla veya ürünle araç edinmek ya da inşaat sektöründe müteahhidin yapılan iş karşılığında daire vermesi bunun somut örnekleridir. Toplam işlem hacminde küçük yer kapladığı için takas az konuşulur; yine de bu işlemlerin takibi ve kaydı finansman işlevinin sorumluluğundadır.

Finansman en genel tanımıyla işletmenin ihtiyaç duyacağı kaynakların belirlenmesi ve bunların hangi koşullarda sağlanacağının düzenlenmesiyle ilgili tüm faaliyetlerdir.

### 1.2 Finans Jargonunda Varlık ve Kaynak Ayrımı

Günlük konuşmada "kaynak" dediğimiz girdiler işletme bünyesine alındığında finans dilinde **[[Varlık]]** (*assets*) adını alır. Bu varlıkları edinmekte kullandığımız fonlar ve yükümlülükler ise **[[Kaynak]]** olarak anılır. Finansmanın temel görevi bu ikisi arasındaki dengeyi kurmaktır.

Bu ayrım doğrudan bilançonun iki yakasını oluşturur:
- **Aktif (Varlıklar):** İşletmenin hâlihazırda faaliyetlerinde kullandığı değerlerdir (malzeme, sabit donanım vb.).
- **Pasif (Kaynaklar):** Bu varlıkların nasıl elde edildiğini gösteren, sırası ve vadesi geldiğinde tekrar gündeme gelecek olan yükümlülüklerdir.

Varlıklar kendi içinde iki ana gruba ayrılır:
- **[[Dönen Varlıklar]]:** Çalışma dönemi içinde aktif biçimde kullanılan ve nakde hızlı dönebilen varlıklardır.
- **[[Duran Varlıklar]]:** Her an tüketilmese de işletmenin kısmen veya uzun dönemde yararlandığı sabit unsurlardır.

Kuruluş aşamasındaki çalışma sermayesi kavramına ek olarak (bkz. [[ders-4#3.3. Finansal Etüt|sabit yatırımlar ve çalışma sermayesi]]), finansal analizde **[[Net Çalışma Sermayesi]]** hesabı kullanılır:
$$\text{Net Çalışma Sermayesi} = \text{Dönen Varlıklar} - \text{Kısa Vadeli Yabancı Kaynaklar}$$
Bu fark, işletmenin kısa dönem faaliyetlerinde kullanabileceği ve hızlı nakde çevirebileceği net varlık tamponunu gösterir.

### 1.3 Finansmanın Dört Temel Görevi

1. **Varlık Planlaması:** Kısa dönemde (ham madde, işçi ücreti) ve uzun dönemde (makine alımı, bina yatırımı) hangi varlığa ne zaman ihtiyaç duyulacağını saptamak.
2. **Kaynak Sağlama ve Maliyet Kıyaslaması:** İhtiyaç duyulan varlığın kasadaki parayla mı, banka kredisiyle mi yoksa başka bir araçla mı finanse edileceğini belirlemek. Her paranın bir maliyeti vardır; eldeki paranın da borcun da bedeli kıyaslanıp en uygun maliyetli seçenek aranır.
3. **İç ve Dış Raporlama:** İç raporlama farklı kademelerdeki yöneticilere ve karar vericilere yapılır. Dış raporlama ise devlete, yeni yatırımcılara, finansman sağlayıcılara ve gerektiğinde **tedarikçilere** sunulur. Uzun dönemli ilişkide finansal olarak dengesiz bir tedarikçi üretimi aksatabileceği için tedarikçinin mali dengesi de önemli bir seçim ölçütüdür.
4. **Atıl Nakdi Değerlendirme:** İşletmeler kısa vadede gerekmeyen nakdi değer kaybetmesin diye atıl tutmaz; çeşitli finansal yatırım araçlarına yönlendirebilir. Ancak üç ay sonra ödenecek bir yükümlülüğün parasını kısa sürede yüksek getiri vadeden riskli bir fona bağlamak, fon patladığında işletmeyi ödeme güçlüğüne düşürür.

Günümüzde kripto varlıklar, *opsiyon* ve *futures* gibi türev araçlar ile *fintech* çözümleri paranın maliyetini ve alternatiflerini karmaşıklaştırmıştır. Türkiye gibi ekonomilerde üretim riski almak yerine finansal varlıklardan daha yüksek getiri sağlanabilmesi, reel yatırımları zorlaştıran yapısal bir sorun oluşturur.

> **Not:** Finansman işlemlerinin muhasebeleştirilmesi ve özellikle maliyet hesaplaması ayrı bir uzmanlık alanıdır. Fiyat nasıl belirlenirse belirlensin, gerçek kâr marjını ve performansın değerlendirilmesini maliyet hesabı belirlediği için yöneticinin maliyet mantığını kavraması şarttır (bkz. [[ATLAS/0-ybs-notlari/YBS1003-isletme-bilimi/ders-12#2. Fiyatlandırma: Gelir Yaratan Tek Bileşen|fiyatlandırma ve marj]]).

---

## 2. Temel Finansal Tablolar ve Proforma Mantığı

| Tablo | Zaman Yapısı | Temel İçerik | Kullanım Amacı |
| :--- | :--- | :--- | :--- |
| **[[Bilanço]]** | Anlık (tek tarih, statik) | Aktif (varlıklar) ve pasif (yabancı + öz kaynaklar) | Mali fotoğrafı ve borç-varlık yapısını görmek |
| **[[Gelir Tablosu]]** | Dönemsel (tarih aralığı) | Olağan ve olağan dışı gelir-giderler, net kâr/zarar | Dönem performansını ve kârlılığı ölçmek |
| **[[Nakit Akım Tablosu]]** | Dönemsel (nakit akışı) | Nakit giriş ve çıkışlarının zamanı, kaynağı ve hedefi | Nakit bütçelemesi ve yatırım itfa süresini planlamak |

### 2.1 Bilanço

**[[Bilanço]]** bir dönemi değil, tek bir tarihi gösteren anlık fotoğraftır. Başlangıç ve bitiş aralığı içermediğinden tekil geleneksel bilanço değişimi doğrudan göstermez. İki tarih arasındaki değişimi görmek için **karşılaştırmalı bilanço** (örneğin 31.12.2025 ile 31.12.2026 bilançolarının yan yana konması) gerekir.

> **Not:** Geleneksel muhasebe uygulamasında dönem net kârı veya zararı bilançonun öz kaynaklar bölümünde tek bir bakiye satırı olarak yer alır; ancak bu sonucun hangi gelir ve gider kalemlerinden oluştuğu yalnızca gelir tablosundan okunur.

Bilançonun iki tarafındaki sıralama mantığı şöyledir:
- **Aktif (Likidite Esası):** Varlıklar paraya çevrilme hızına göre dizilir. En kolay nakde dönecek hazır değerler (nakit) en üstte yer alır; dönen varlıklardan duran varlıklara doğru inilir (hesap planındaki 1, 2 sıralaması bu mantıktan gelir).
- **Pasif (Eksijibilite Esası):** Borç ve yükümlülükler geri ödenme hızına göre sıralanır. En çabuk geri istenebilecek kısa vadeli borçlar en üsttedir; ardından uzun vadeli yabancı kaynaklar ve en altta öz kaynaklar gelir.

Yabancı kaynaklar işletmenin borçlarını ifade eder. **[[Öz Kaynaklar]]** ise sermayeyi (örneğin fiilen kasaya konmuş ödenmiş sermayeyi) ve kârdan ayrılan unsurları kapsar. Öz kaynaklar da bir yükümlülüktür; çünkü ortaklar kâr payı ve getiri beklentisiyle işletmeye para koymuştur.

### 2.2 Proforma Kavramı

İngilizcedeki *pre-formed* ("önceden biçimlendirilmiş") sözcüğünden gelen **[[Proforma]]**, ilgili tarih veya dönem gelmeden önce tahmin ve planlara dayanarak hazırlanan finansal tablolardır (*proforma bilanço*, *proforma gelir tablosu*). Geleceğe yönelik senaryoları sınamak ve önlem almak için kullanılır.

Aynı mantık büyük ticari alımlarda da görülür. Teslimatı iki ay sürecek bir otomobil siparişinde çıkarılan **proforma fatura**, henüz kesin muhasebe belgesi değildir ama teslim tarihindeki yükümlülüğü önceden gösterir.

### 2.3 Gelir Tablosu

**[[Gelir Tablosu]]** dönemseldir. Belirli bir dönemde elde edilen tüm gelirlerle bunları yaratırken katlanılan giderleri karşılaştırıp net kârı veya zararı ortaya koyar. İçindeki kalemler faaliyetle ilişkisine göre ayrılır:
- **Olağan Gelir ve Giderler:** Doğrudan ana faaliyet alanıyla ilgili kalemlerdir. Satış gelirleri baskın kısımdır; bunun yanında stok değer artışı veya şüpheli alacak tahsilleri de olağan gelir yazılabilir. Satış indirimleri ve iadeler ise olağan gider örnekleridir.
- **Olağan Dışı Gelir ve Giderler:** Faaliyet alanı dışındaki, nadir gerçekleşen işlemlerdir. Bir üretim işletmesinin uzun zamandır duran arsasını satması olağan dışı gelirdir; aynı satışı bir emlak şirketi yapsaydı olağan sayılacaktı. İşletmeyi sel basması kaynaklı zararlar da olağan dışı gider kapsamındadır.

### 2.4 Nakit Akım Tablosu

**[[Nakit Akım Tablosu]]**, dönem içinde ne zaman ve hangi kaynaktan nakit gireceğini, ne zaman ve hangi hedefe nakit çıkacağını gösterir (bkz. [[ders-4#2. Finansman ve Nakit Akışı Zamanlaması Kısıtı|nakit akışı zamanlaması]]). İşletmede **nakit bütçelemesinin** omurgasıdır.

Ticarette tahsilatlar ve ödemeler vadeye bağlanır. Perakendede bile bu fark belirgindir: nakit ödeyen müşteride gecikme yoktur. Kredi kartı kullanımında ise işletme parayı hemen isterse banka kesinti (olağan gider) uygular; kesinti istemezse tek slipte bir ay bekler. Taksitli satışta ya iskonto düşülür ya da para taksit taksit alınır. Toptancıya yapılacak ödemelerin takvimiyle tahsilat takvimini çakıştırmak, kısa vadede ek kaynak ihtiyacını ve uzun vadeli yatırımlarda paranın geri dönüş (**itfa**) süresini görmek için bu tablo kullanılır.

---

## 3. Değerleme, Getiri, Risk ve Faiz-Enflasyon Dinamiği

### 3.1 Menkul Kıymet ve Fiyat Türleri

**[[Menkul Kıymet]]**, ekonomik karşılığı bulunan ve elden ele devredilebilen kıymetli evraktır (hisse senedi, bono, tahvil, çek, altın sertifikası). Nakit euro ödeme aracı olduğu için doğrudan menkul kıymet sayılmaz; fiziki altın yerine altın sertifikası bu sınıfa girer. Taşınmazlar (ev, arsa) ise **gayrimenkul**dür. *(Not: Araç hukuken taşınabilir bir mal olmakla birlikte devredilebilir mali hak belgesi niteliği taşımadığından menkul kıymet değildir.)*

Menkul kıymetlerde dört temel fiyat/değer kavramı öne çıkar:
- **[[Nominal Değer]]:** Belgenin üzerinde yazılı değerdir (hisse senedinde kayıtlı sermaye payını temsil eder; uygulamada çoğu zaman 1 TL'dir).
- **İskontolu İhraç:** Nominal değerin altından satışa çıkarılmasıdır. Örneğin 100 TL nominal değerli bononun 85 TL'ye satılıp vade sonunda 100 TL olarak ödenmesiyle aradaki 15 TL getiri oluşur.
- **Primli Fiyat / İtfa:** Nominal değerden (100 TL) alınıp vade sonunda örneğin %20 primle 120 TL geri ödenmesidir. **İtfa** geri ödeme ve yükümlülüğün yerine getirilmesi anlamına gelir. (Nadir de olsa iskontolu ihraç ve primli itfa birlikte görülebilir.)
- **[[Piyasa Fiyatı]]:** Vade gelmeden belge başkasına devredildiğinde alıcı ile satıcının anlaşmasıyla oluşan değişken fiyattır. Örneğin 90 TL'ye alınan bono vadesi kısaldıkça 92 TL'ye devredilebilir.

**Faiz ile Tahvil Fiyatı Ters İlişkisi:** Bir yıllık ve %30 faizle ihraç edilmiş bir tahvilin 6. ayında devlet faizleri düşürürse, elinizdeki tahvilin piyasa fiyatı **artar**; çünkü yeni alıcılar piyasada daha düşük faiz bulabildiği için sizin yüksek getirili tahvilinize daha fazla öder. Faizler artarsa elinizdeki tahvilin fiyatı **düşer**. Vade sonunu bekleyecek yatırımcı için ise piyasa dalgalanması sonucu değiştirmez.

### 3.2 Alternatif Maliyet, Reel Getiri ve Risk-Kâr Dengesi

Bir seçeneği tercih etmek diğerlerinden vazgeçmek demektir; vazgeçilen en iyi getiriden doğan kayıp **[[Alternatif Maliyet|alternatif (fırsat) maliyetidir]]** (bkz. [[ders-2#1. Kâr ve Kârlılık|fırsat maliyeti ve kârlılık]]).

**[[Reel Getiri]]** alım gücü cinsinden gerçek kazancı gösterir. 100.000 TL borç verip bir yıl sonra 120.000 TL aldığınızda enflasyon %20'nin üzerindeyse alım gücünüz düşer, reelde kaybedersiniz. Enflasyon %15 ise kabaca 5.000 TL (%5) kazanılmış olur. *(Not: Tam bileşik hesap olan Fisher formülünde $(1{,}20 / 1{,}15) - 1 \approx \%4{,}35$ çıkar; günlük yaklaşımda fark üzerinden yaklaşık %5 olarak okunur.)* Yatırımcı her zaman en risksiz aracın getirisinin (örneğin %40 risksiz faiz) üzerinde kazanç bekler.

İşletmecilikte de bireysel yatırımda da **risk ile kâr aynı yönde hareket eder**. Risk büyüdükçe kazanç potansiyeli de kayıp ihtimali de artar; riski kısmak çoğu zaman getiriyi de düşürür. Dolayısıyla iki uçta değil dengede durulmalıdır.

### 3.3 Finansal Kaldıraç ve Faiz-Enflasyon İlişkisi

**[[Finansal Kaldıraç]]**, işletmenin yalnızca öz kaynakla yetinmeyip ölçek ekonomisi ve büyüme için yabancı kaynak (borç) kullanmasıdır. Kısa vadeli çalışma sermayesinin bir kısmı da uzun vadeli yatırımlar da borçla desteklenebilir. Kaldıracın **tek bir ideal oranı yoktur**: genel kural olarak %50-%50 dengesi makul görülse de piyasa daraldığında tahsilat ve borç çevirme riski artacağı için öz kaynak ağırlığı büyütülmelidir. Piyasa canlı ve nakit dönüşü hızlıysa borç ağırlıklı yapı avantaj sağlar.

**[[Faiz]]**, paranın zaman ve risk değeridir. Faizler düşerse işletme maliyetleri azalır; ancak tüketim hızı üretim artış hızını geride bırakacağından enflasyon yükselir. Üstelik toplam maliyetin ana gövdesini çoğu zaman faiz dışı girdiler oluşturur. Suni faiz indirimi bu nedenle sürdürülebilir değildir. Bankalar fonlarını mevduat sahiplerinden toplar; enflasyon %20 iken tasarruf sahibi %15 faize razı olmaz, en az %20 üzerine 1-2 puan ek getiri ister. Banka da bunu piyasaya %24-25'le kredi olarak satıp aradaki **spread** (faiz farkı) üzerinden kazanır. Sonuçta enflasyonun faizi belirleme gücü, faizin enflasyonu belirleme gücünden daha baskındır.

---

## 4. Finansman Kaynakları (Pasif Tarafın Araçları)

Pasif taraftaki tüm kaynaklar vade ve mülkiyet niteliğine göre üç ana kümede toplanır.

```mermaid
flowchart TD
    K["İşletme Finansman Kaynakları (Pasif)"] --> KV["Kısa Vadeli Yabancı Kaynaklar (< 1 Yıl)"]
    K --> UV["Uzun Vadeli Yabancı Kaynaklar (> 1 Yıl)"]
    K --> OZ["Öz Kaynaklar"]

    KV --> KV1["Ticari Krediler"]
    KV --> KV2["Kısa Vadeli Banka Kredileri"]
    KV --> KV3["Finansman Bonosu"]
    KV --> KV4["Faktoring"]

    UV --> UV1["Uzun Vadeli Banka Kredileri"]
    UV --> UV2["Tahviller"]
    UV --> UV3["Finansal Kiralama (Leasing)"]
    UV --> UV4["Forfaiting"]
    UV --> UV5["Kâr-Zarar Ortaklığı Belgesi"]

    OZ --> OZ1["Hisse Senedi (Pay Senedi)"]
    OZ --> OZ2["Otofinansman (Yedek Akçe ve Karşılıklar)"]
```

### 4.1 Kısa Vadeli Yabancı Kaynaklar (1 Yıldan Az)

- **[[Ticari Kredi]]:** Banka ya da aracı olmadan doğrudan satıcının alıcıya açtığı kredidir (malı şimdi al, ödemesini sonra yap). En hızlı, kolay ve ucuz kısa vadeli kaynaktır; geri ödemesi de hızlıdır. Düşük oranlı ve kısa vadeli **esnaf kefalet** kredileri de banka dışı yapısı nedeniyle bu çerçevede değerlendirilir.
- **Kısa Vadeli Ticari Banka Kredisi:** Bir yıldan kısa vadede geri ödenecek banka borçlanmasıdır. Ticari kredi kadar hızlı olmasa da sağlanması görece kolaydır.
- **[[Bono]] (Finansman Bonosu):** Bir yıldan kısa vadeli borç senedidir. Kişiler arasındaki mal alım-satım senedinden farklı olarak doğrudan belirli vade sonundaki ödeme koşullarını belirler. Özel sektörde bono (ve tahvil) ihraç etme yetkisi yalnızca **anonim şirketlere** aittir. *(Devletlerin yabancı para cinsinden uzun vadeli ihraç ettiği **Eurobond**'lar işletmelerce çıkarılamaz.)*
- **[[Faktoring]]:** Kısa vadeli, belgeli veya belgesiz (**açık hesap** usulü dâhil) ticari alacakların uzman bir faktoring şirketine iskontoyla devredilmesidir. Örneğin 6 ay vadeli 120.000 TL'lik bir alacağı bugün 100.000 TL'ye devrettiğinizde aradaki 20.000 TL şirketin zaman değeri, risk ve hizmet payıdır. Satıcı tahsilat yükünden kurtulup nakde erken ulaşır; kefalet aranmaz.
  - *Gizli faktoring:* Borçlunun devirden haberi yoktur; ödemeyi satıcıya yapar, satıcı da faktoring firmasına aktarır.
  - *Açık faktoring:* Borçlu devri bilir; ödemeyi doğrudan firmaya yapabileceği gibi hesap takibi satıcıda da kalabilir.
  - *Riskli (batık) alacak yönetimi:* Banka tahsilinde zorlandığı 100.000 TL'lik alacağı 50.000 TL'ye devredebilir; faktoring şirketi de borçluyla pazarlık edip 70.000 TL'ye kapatabilir.

### 4.2 Uzun Vadeli Yabancı Kaynaklar (1 Yıldan Fazla)

- **Uzun Vadeli Banka Kredileri:** Yatırım finansmanında kullanılır. Kısa vadeli kredide kefil, taşınır rehin (araç) veya gayrimenkul ipoteği yeterliyken uzun vadeli yatırım kredisinde banka borçlanmayı kontrol eder, ödemeleri denetler ve yönetime temsilci koyabilir. Bu durum işletmenin karar **bağımsızlığını** daraltabilir. Devletin düşük oranlı veya geri ödemesi geciktirmeli yatırım destekleri kamu bankaları üzerinden sağlandığından bu grupta yer alır; karşılıksız **hibe** ise borç olmadığından ayrı bir kavramdır.
- **[[Tahvil]]:** Bir yıldan uzun vadeli borç senedidir (devlet veya A.Ş. ihracı). **Garantili tahvil**de karşılık olarak bina gibi somut varlık gösterildiği için borç bulmak kolaydır. **Garantisiz tahvil**de ise tek güvence şirketin sözü ve kredibilitesidir; küçük ve tanınmayan şirketlerin bunu satması güçtür.
  - *Ödeme güçlüğü ve kriz kavramları:* **Temerrüt**, vadesi gelen borcun (örneğin bir portföy şirketinin bonosunun) ödenememesidir. **Konkordato** (iflas koruma), iflas riskindeki işletmenin mahkemeden süre alarak alacaklıların iflas talebini durdurmasıdır; sürece **konkordato komiseri** (kayyum) atanır. Süre sonunda toparlanamazsa veya alacaklılar başvurursa ticaret mahkemesi **iflas** kararı verir; varlıklar eksijibilite sırasına göre tasfiye edilip alacaklılara dağıtılır.
- **[[Finansal Kiralama]] (*Leasing*):** Sabit bir ekonomik varlığın mülkiyetini almadan **kullanım hakkını** devralmaktır. İşleyişi üç temel kavramla anlaşılır:
  - **Ekonomik (faydalı) ömür:** Bir varlığın verimli çalışabildiği süredir (1910'larda üretilen Ford Model T hâlâ çalışsa da yakıt ve bakım gideri nedeniyle ekonomik ömrünü doldurmuştur). Ortalama araçlarda 10 yıl, binalarda 50 yıl, öğrenci servislerinde 5 yaştır.
  - **[[Amortisman]]:** Yıpranmaya tabi varlığı ekonomik ömrü sonunda yenileyebilmek için ayrılması gereken zorunlu karşılıktır (bir nevi zorunlu tasarruf; satış geliri olmayan üniversiteler gibi kamu birimlerinde işlemez, üretim tesislerinde işler). *(Not: Muhasebede amortisman nakdi ayrı bir kasaya kilitlemek değil, nakit çıkışı yaratmayan gider yazarak kârın dağıtılabilir kısmını azaltmak ve kaynağı işletmede tutmaktır.)*
  - **Hurda (kalıntı) değer:** Ekonomik ömür sonundaki piyasa değeridir (bkz. [[ders-6#Kapasite genişleme kararları|hurda ve kalıntı değer]]). Hurda metal değil, çalışan ikinci el araç değeri de bu kapsamdadır.
  - *Leasing kurgusu:* Aracı satın alıp kiraya veren kuruma **lessor** denir. Sözleşme ekonomik ömrün en az **%75'ini** (10 yıllık araçta en az 7,5 yıl) kapsamalı ve süre sonundaki devri tanımlamalıdır. Devir varsa hurda değerden işletme, yoksa *lessor* yararlanır.
  - *Örnek (2 milyon TL'lik taksi, 10 yıl):* Satın almada başta 2 milyon TL sermaye bağlanır ve yıllık 200.000 TL doğrusal amortisman ayrılır. Leasing'de ise ayda 22.000 TL ödeyerek büyük ilk sermayeden ve amortisman yükünden kaçınılır; aylık kiralar doğrudan gider yazılıp vergi tasarrufu sağlanır. Buna karşılık tüm varlıkları leasing'le almak mülksüzlük nedeniyle **kredi itibarını** düşürür, araç gelir getirmese de ödeme sürer, bakım-kullanım şartlarına *lessor* karışır ve 3. yılda sözleşmeden çıkmak güçtür. Enflasyon öngörüleri de kira hesabını teknik bir pazarlığa dönüştürür.
- **[[Forfaiting]]:** Faktoring'in uzun vadeli, **ihracat** (uluslararası ticaret) kaynaklı ve **belgeli** (poliçe vb.) alacaklarda kullanılan türüdür. Almanya'ya yapılan 1 yıl vadeli satışın alacağını tahkim ve tahsilat riskleriyle uğraşmamak için iskontoyla bir *forfaiter* şirkete devretmek buna örnektir.
- **[[Kâr-Zarar Ortaklığı Belgesi]]:** Hisse senedi değildir; yabancı kaynak niteliğinde uzun vadeli bir araçtır ve **katılım (faizsiz) bankacılığının** temelindedir. Faiz yerine işletmenin kârına ve zararına ortak eder: 100 TL'ye alınan belge işletme %20 kâr ederse 120 TL, **%20 zarar ederse 80 TL** getirebilir.

| Araç | Vade ve Alan | Alacak Niteliği | Temel Özellik |
| :--- | :--- | :--- | :--- |
| **Faktoring** | Kısa vadeli (çoğunlukla yurt içi) | Belgeli veya belgesiz (açık hesap) | Nakde erken erişim, riskli alacak tahsilatı, gizli/açık türler |
| **Forfaiting** | Uzun vadeli (ihracat odaklı) | Yalnızca belgeli (poliçe vb.) | Uluslararası tahsilat ve tahkim riskini devretme |

### 4.3 Öz Kaynaklar

#### Hisse Senedi (Pay Senedi)

Anonim şirketlerde ve sermayesi paylara bölünmüş komandit şirketlerde ortaklık payını, haklarını ve yükümlülüklerini gösteren kıymetli evraktır (bkz. [[ders-3#Anonim Şirket|Anonim Şirket]]). Limited şirkette ortaklık payları eşit büyüklükte değildir ve hisse senedi çıkarılmaz; kurması kolay ama pay devri zordur (bkz. [[ders-3#Limited Şirket (Ltd. Şti.)|Limited Şirket]]).

- **Devir şekli:** **Hamiline yazılı** senette hak, senedi elinde bulundurana aittir (çalınması hâlinde dahi risk doğar). **Nama yazılı** senette ise devir için isim sahibinin arkaya ciro (imza) etmesi ya da ek yapısal işlem gerekir.
- **Ödenmiş / Ödenmemiş sermaye:** Örneğin %50 ortaklık için 500.000 TL söz verildiğinde fiilen yatırılan tutar ödenmiş, kalan taahhüt ödenmemiş sermayedir.
- **Rüçhan (öncelik) hakkı:** Sermaye artırımında mevcut ortaklara öncelikli katılım hakkı tanınır. 1 milyon TL sermayeli şirkette %50 paya (500.000 TL) sahip ortak, sermaye 2 milyona çıkarken 500.000 TL daha koymazsa payı %25'e düşer ve kontrolünü kaybeder. Nakit ödeme gerektiren artış **bedelli**, iç kaynaklardan karşılıksız artış **bedelsiz** sermaye artırımıdır.
- **Adi vs. İmtiyazlı pay:** Adi pay standart ortaklıktır. **İmtiyazlı pay**da genellikle oy hakkı yoktur; buna karşılık tanımlı kâr payı taahhüdü ve tasfiyede öncelik verilir. Riskten çekinen yatırımcıyı şirkete çekmekte işe yarar.
- **Sermaye toplama gücü:** Kolektif şirkette 300 milyon TL'yi 5 kişiden (kişi başı 60 milyon TL + sınırsız sorumluluk) toplamak neredeyse imkânsızdır. Anonim şirket ise aynı sermayeyi 300 milyon kişiden 1'er TL olarak toplayabilir.
- **Nominal, piyasa ve borsa fiyatı:** **Borsa İstanbul** (eski İMKB) organize bir sermaye piyasasıdır. Ancak her hisse borsada işlem görmez; iki tarafın özel anlaşmayla (büyük şirket devirlerinde veya 6.000 TL'lik altını kuyumcudan 6.050 TL'ye almakta olduğu gibi) belirlediği **piyasa fiyatı** borsa fiyatından farklılaşabilir. Piyasa fiyatı nominal değerin **altına** da inebilir (1 milyon TL sermayeli şirkette hisselerin 70 kuruşa düşmesi). Bu her zaman iflas demek değildir; mevcutlar çıkmak isterken yeni alıcı gelmiyorsa fiyat geriler. Yine de düşük fiyat şirket değer algısını ve borçlanma gücünü aşağı çeker.

#### Otofinansman

**[[Otofinansman]]**, işletmenin kendi faaliyetlerinden elde ettiği kazançları içeride tutarak finansman sağlamasıdır. İki ana kalemden beslenir:
- **Yedek akçeler ve dağıtılmamış kârlar:** Ortaklar tüm kârı çekip işletmeyi borçla büyümeye zorlamasın diye yıllık kârdan **%5 yasal (zorunlu) yedek akçe** ayrılır. Buna ihtiyari (gönüllü) yedekler ve dağıtılmamış kârlar eklenir. Sürekli hiç temettü dağıtmamak hem yasal açıdan sınırlıdır hem de yatırımcıyı kaçırır; ancak Türkiye'de pratikte temettüden çok "%20 prim yapsın satayım" beklentisi baskındır.
- **Karşılıklar:** Belirli bir risk veya yükümlülük için ayrılan paylardır (örneğin amortisman ve bankalardaki batık kredi gibi riskli kalemlere ayrılan şüpheli alacaklar karşılığı). *(Not: Muhasebe tekniğinde karşılıklar doğrudan öz kaynak kalemi olmayıp pasifte borç/gider karşılığı ya da aktifte düzenleyici hesap olarak izlenir; fakat nakit çıkışını erteleyip kaynağı içeride tuttuklarından finansman bakımından otofinansman etkisi yaratırlar.)*

---

## 5. Finansal Piyasalar, Reel Sektör ve Kripto Varlıklar

### 5.1 Para Piyasası ve Sermaye Piyasası Ayrımı

Finansal piyasalar iki ana başlıkta incelenir (bkz. [[ders-2#Tasarrufları Değerlendirme İşlevi|tasarrufları değerlendirme işlevi]]):
- **[[Sermaye Piyasası]]:** Ortaklık hakkı doğuran menkul kıymetlerin (hisse senedi) el değiştirdiği piyasadır. Borsa İstanbul organize bir sermaye piyasasıdır; pratikte kısa vadeli al-sat beklentisiyle para piyasası gibi kullanılsa da özü sermaye piyasasıdır.
- **[[Para Piyasası]]:** Ortaklık hakkı yerine borcun ve paranın el değiştirdiği piyasadır (bono, ticari kredi, banka kredisi ve senet).

> **Not:** Bu ayrımda ortaklık hakkı ile borç ilişkisi temel ölçüt alınmış, tahvil ve kâr-zarar ortaklığı belgesi de borç aracı vurgusuyla para piyasası altında anılmıştır. Yerleşik finans literatüründe ise temel ölçüt **vadedir**: **1 yıldan kısa vadeli** fon ve araçların (bono, kısa vadeli kredi) işlem gördüğü alan **para piyasası**, **1 yıldan uzun vadeli** araçların (hisse senedinin yanında **tahvil** ve uzun vadeli krediler dâhil) işlem gördüğü alan **sermaye piyasası** olarak tanımlanır.

### 5.2 Reel Sektör Bağlantısı ve Kripto Varlıklar

Finansal piyasalar gerçek değerin üretildiği reel sektörden kopabilmektedir; borsa endeksleri her zaman işletmelerin sahadaki performansıyla birebir örtüşmez. Küçük ya da büyük hiçbir yatırımcı, ilgili işletmeyi veya fonu incelemeden yüksek getiri vaadiyle giriş yapmamalıdır.

Kripto varlıklarla geleneksel hisse senedi piyasası arasındaki yapısal farklar belirgindir:
- **Güvence ve Tasfiye:** İtibari paraların arkasında merkez bankası ve devlet güvencesi, hisse senetlerinin arkasında ise tasfiye edilebilecek reel şirket varlıkları vardır. Kripto varlıklar ise yalnızca **toplumsal kabul** üzerine kuruludur.
- **Oynaklık ve Koruma:** Borsalarda %10 yükseliş veya düşüşte işlemleri durduran **devre kesici** çalışır. Kriptoda bu koruma yoktur; aynı gün içinde 20-50 katlık hareketler ve sert tasfiyeler yaşanabilir.
- **Köken ve Kullanım Sınırı:** Kripto projeleri başlangıçta ekran kartlarıyla dağıtık işlem gücünü birleştirip büyük hesaplama problemlerini çözmek ve madencilere blok ödülü vermek için doğdu; hızla spekülasyon piyasasına dönüştü. Yüksek oynaklık nedeniyle (Tesla'nın Bitcoin ile araç satışını deneyip fiyat hareketleri sonrası sonlandırması gibi) günlük alışverişte temel para birimi olmaları beklenmez. Merkez bankalarının çıkardığı **dijital para** kripto para değildir; sabit kıymetlere bağlı ve madencilikle çoğaltılmayan **stablecoin'ler** ise ayrı bir istisnadır.

Finansal oranlar (rasyolar), yatırım proje değerlendirme yöntemleri, paranın zaman değeri hesaplamaları ve ayrıntılı maliyet muhasebesi bu temel çerçevenin ötesinde ileri finans derslerinin konusunu oluşturur.