---
created: "2026-12-25"
title: "14- Finansal Analiz, Yatırım Projesi Değerleme ve Tedarik Zinciri Yönetimi"
---

# Finansal Analiz, Yatırım Projesi Değerleme ve Tedarik Zinciri Yönetimi

## Bütüncül Çerçeve

Finans işlevi fon bulmakla bitmez (bkz. [[ders-13#1.3 Finansmanın Dört Temel Görevi|finansmanın temel görevleri]]). İşletmenin varlığını sürdürmesi, parayı nasıl çevirdiğine ve sonuçları ne kadar sağlıklı okuduğuna bağlıdır. Yoğun talep gören bir ürün üretseniz bile zararına çalışarak ayakta kalamazsınız. Bu nedenle finans yönetimi, faaliyetlerin gidişatını oranlar, dönem karşılaştırmaları ve başabaş hesaplarıyla izler; büyük yatırım kararlarında ise paranın zaman değerini katan ve katmayan proje değerleme tekniklerini bir arada kullanır. İşletmenin içi kadar dış ağlarla kurduğu bağ da belirleyicidir. Çağdaş işletmecilikte rekabet gücünü ve maliyet sınırlarını belirleyen ana yapı, ham maddeden son kullanıcıya uzanan **[[Tedarik Zinciri Yönetimi]]**dir.

```mermaid
flowchart TD
    A["Finansal Analiz Araçları<br/>(Rasyolar, Karşılaştırmalı Analiz, Başabaş)"] --> B["Yatırım Kararı ve Proje Değerleme"]
    B --> B1["Zaman Değerini Dikkate Alanlar<br/>(NBD, FMO, İKO)"]
    B --> B2["Zaman Değerini Dikkate Almayanlar<br/>(İtfa Süresi, Yatırım Hasıla Oranı)"]
    B1 & B2 --> C["İşletme Sağlığı ve Kaynak Yönetimi"]
    C --> D["Çağdaş Rekabet Alanı: Tedarik Zinciri Yönetimi<br/>(İzlenebilirlik, Toplam Maliyet, Baskınlık, Dayanıklılık)"]
```

---

## 1. Finansal Analiz Araçları

İşletmenin faaliyet başarısını ve mali yapısını izlemek için üç temel analiz aracı öne çıkar: rasyolar, karşılaştırmalı analiz ve başabaş analizleri.

### 1.1 Rasyolar (Finansal Oranlar)

**[[Rasyo|Rasyolar]]** (oranlar), basit görünmesine karşın finansın en temel analiz araçlarındandır. Hangi verinin nereden alınacağı ve çıkan sonucun nasıl yorumlanacağı ciddi uzmanlık ister. Temel olarak dört ana grupta toplanırlar:

| Oran Grubu                          | Neyi Ölçer?                                                       | Örnek Oranlar                               | Temel İşlevi                                                            |
| :---------------------------------- | :---------------------------------------------------------------- | :------------------------------------------ | :---------------------------------------------------------------------- |
| **Finansal Yapı Oranları**          | Kaynak dağılımını (borç vs. öz kaynak) ve varlık finansmanını     | Finansal kaldıraç oranı                     | İşletmenin aktiflerini hangi kaynak yapısıyla finanse ettiğini gösterir |
| **Likidite Oranları**               | Varlıkların nakde dönüşme hızını ve kısa vadeli borç ödeme gücünü | Cari oran, asit-test rasyosu, nakit rasyosu | Kısa dönemde faaliyetlerin aksamadan sürüp süremeyeceğini ölçer         |
| **Faaliyet Oranları**               | Dönem içinde işlerin ve varlık kullanımının verimliliğini         | Stok devir hızı, duran varlık devir hızı    | Satış temposunu, stok yükünü ve diğer akışlara etkisini gösterir        |
| **Kârlılık (Rantabilite) Oranları** | Makro düzeyde para kazanma gücünü ve maliyet ilişkisini           | Öz kaynak kârlılığı, satışların kârlılığı   | Satışlardan ve sermayeden ne ölçüde kâr üretildiğini belirler           |

#### Finansal Yapı Oranları
İşletmenin elindeki fonların ne kadarının yabancı kaynaklardan (borç), ne kadarının öz kaynaklardan geldiğini ve bunların aktiflerle ilişkisini inceler. Başta gelen göstergelerden biri **[[Finansal Kaldıraç Oranı]]**'dır (bkz. [[ders-13#3.3 Finansal Kaldıraç ve Faiz-Enflasyon İlişkisi|finansal kaldıraç]]).

> **Not:** Anlatımda finansal kaldıraç oranı `Öz Kaynaklar / Toplam Kaynaklar` şeklinde örneklendirilmiştir. Yerleşik finans literatüründe finansal kaldıraç oranı genellikle `Toplam Borç / Toplam Kaynaklar` (veya `Toplam Borç / Öz Kaynaklar`) olarak tanımlanır; `Öz Kaynaklar / Toplam Kaynaklar` ise bunun tümleyeni olan *öz kaynak oranı*dır. İkisi de aynı borç-öz kaynak dengesini ters açılardan gösterir.

#### Likidite Oranları
**[[Likidite]]**, kelime anlamı itibarıyla akışkanlık, sıvı olma hâli demektir. Bir varlık nakde ne kadar kolay dönüşüyorsa o kadar likittir; en likit varlık nakit paradır. Likidite oranları uzun döneme yansımaz, doğrudan **kısa vadeli** borçları karşılama gücünü ölçer. Kısa dönemde nakit bulamayan işletme tedarikçisine ödeme yapamaz; ödeme alamayan tedarikçi mal göndermeyi kestiğinde faaliyet durur. Cari likidite rasyosu, asit-test rasyosu ve nakit rasyosu bu grubun başlıca araçlarıdır.

#### Faaliyet Oranları
İşletmede işin bir cari dönem (genellikle bir yıl) içinde nasıl aktığını gösterir.
- **[[Stok Devir Hızı]]:** Toplam stokların bir yıl içinde kaç kez paraya dönüştüğünü ifade eder. Hızlı olması istenir; çünkü stok bekledikçe sermaye ve depolama maliyeti doğurur. Yüksek devir hızı ortalama stok maliyetinin düştüğüne ve satışların hızlı aktığına işaret eder.
- **Duran Varlık Devir Hızı:** Bina ve makine gibi varlıkların devrini ölçer; çok daha uzun döneme yayılır.

Faaliyet oranlarındaki başarı, likidite ve borç ödeme gücü gibi diğer finansal akışların sağlıklı yürümesini doğrudan etkiler.

#### Kârlılık (Rantabilite) Oranları
Makro düzeyde işletmenin kazanç performansını gösterir (bkz. [[ders-5#2.5. Kuruluş Yeri Alternatiflerinin Karşılaştırılması|rantabilite]]). Kuruluş kararlarında `Kâr / Sermaye × 100` şeklinde kullanılan temel oran, sermaye kavramının genişliği nedeniyle teknik finans dilinde **`Kâr / Öz Kaynaklar × 100`** biçiminde hesaplanır. Bunun yanında satışlardan ne kadar kâr bırakıldığını ve bunun makro-mikro maliyetlerle ilişkisini ölçen *satışların kârlılığı* gibi oranlar da yer alır.

### 1.2 Karşılaştırmalı Analiz

**[[Karşılaştırmalı Analiz]]**, iki farklı dönem veya durum arasındaki farklara bakarak işletmedeki değişimi izleme yöntemidir. Tek başına anlık fotoğraf veren bilançodan iki tarih yan yana konduğunda karşılaştırmalı bilanço elde edilir (bkz. [[ders-13#2.1 Bilanço|bilanço]]). Gelir tablosu, nakit akış tablosu ve her türlü finansal büyüklük için uygulanabilir.

Karşılaştırmalı analizde iki noktaya dikkat etmek gerekir:
1. **Oransal Karşılaştırma ve Enflasyon:** Enflasyon işletmenin kendi faaliyet verilerinden çıkarılamaz; ancak geçmiş yıl tutarları bugüne indirgenerek değerlendirilebilir. Parasal büyüklüklerin değişiminden etkilenmeden daha net resim görmek için toplam tutarların yanında mutlaka **rasyolar** üzerinden kıyaslama yapılır.
2. **Nicelik Kadar Nitelik Okuması:** Yalnızca toplam rakama bakmak yanıltıcıdır; paranın nereden gelip nereye gittiği de okunmalıdır. Geçen yıl toplam gelirin ana gövdesi satışlardan oluşurken, bu yıl gelirin büyük bölümü arazi satışı gibi olağan dışı kalemlerden geliyorsa (bkz. [[ders-13#2.3 Gelir Tablosu|olağan ve olağan dışı gelirler]]) tehlike sinyali çalıyor demektir. Esas satışlar gerilemiş, işletme önceden biriktirdiği hazır değerleri tüketmeye başlamıştır.

### 1.3 Başabaş Analizleri

**[[Başabaş Analizi]]** (kâra geçiş analizi), ilk bakışta kuruluş aşamasına özgü sanılsa da yeni yatırım kararlarından yıllık, aylık hatta haftalık kısa dönemli faaliyetlere kadar sürekli kullanılan etkili bir araçtır (bkz. [[ders-12#2.3 Temel (Liste) Fiyat Belirleme Yöntemleri|başa baş fiyatlaması]]).

Standart başabaş grafiğinde yatay eksen **miktarı**, dikey eksen ise birim parayı değil **toplam parayı** gösterir. Dolayısıyla satış fiyatı grafikte eksen üzerinde doğrudan görünmez; toplam gelir doğrusunun eğimidir ($\tan \alpha$, yani birim satış başına toplam gelirin değişme hızı). Aynı biçimde birim değişken maliyet de toplam maliyet doğrusunun eğimidir.

#### Temel Varsayımlar ve Denklemler
Her modelleme gibi başabaş analizi de dayandığı varsayımlar geçerli olduğu ölçüde doğru sonuç verir:
1. Satış fiyatı her satış düzeyinde sabittir.
2. Birim değişken maliyet her üretim düzeyinde sabittir (dolayısıyla toplam gelir ve toplam maliyet doğrusaldır).
3. Sabit maliyetler analize konu olan tüm üretim düzeylerinde eşittir.
4. İşletme tek bir tür ürün üretir.
5. Üretilen bütün ürünler satılır.
6. Verimlilik değişmez (verimlilik değişirse maliyetler de değişir).

Bu koşullar altında toplam gelirin toplam maliyete eşitlendiği ($TG = TM$) başabaş noktası iki biçimde hesaplanır:
- **Miktar olarak:** $Q_{BB} = \frac{F}{P - V}$
- **Parasal (gelir/maliyet) olarak:** $TG_{BB} = TM_{BB} = \frac{F}{1 - \frac{V}{P}}$

*(Burada $F$ sabit maliyeti, $P$ birim satış fiyatını, $V$ birim değişken maliyeti gösterir.)*

#### Varsayımlar Bozulduğunda Başabaş Varyasyonları
Gerçek hayatta bu varsayımlar sıklıkla ihlal edilir; her ihlalin kendine özgü matematiksel çözümü vardır:

- **Çoklu Üründe Başabaş:** Birden fazla ürünün fiyatları ve maliyetleri farklıdır. Burada ek bir varsayım devreye girer: Her ürünün toplam satış geliri içindeki payının ($W_i$, örneğin %50, %30, %20) gelecekte değişmeyeceği kabul edilir. Katkı payı oranlarının ağırlıklı ortalamasıyla toplam parasal başabaş bulunur:
  $$TG_{BB} = \frac{F}{\sum W_i \left(1 - \frac{V_i}{P_i}\right)}$$
  Örneğin toplam başabaş 100.000 TL çıkarsa %50 paylı birinci üründen 50.000 TL'lik satış yapılacağı anlaşılır ve bu tutar ürünün fiyatına bölünerek satılması gereken adet bulunur. Paylar sık değişiyorsa çözüm aşırı karmaşıklaşır ve pratik olmaktan çıkar.
- **Kesikli Fonksiyonlar:** Belli bir $Q$ satış hacmini aşmak için fiyatın $P_1$'den $P_2$'ye düşürülmesi gerekirse toplam gelir doğrusunun eğimi o noktada kırılır ve başabaş noktası ileri kayar. Aynı kırılma birim maliyetin belli bir hacimden sonra artmasıyla (ya da nadiren azalmasıyla) toplam maliyet eğrisinde de yaşanır. Sabit maliyetin kapasiteye göre sıçraması durumunda (örneğin 100.000 üretimde 1 milyon, 500.000 üretimde 3 milyon sabit maliyet) her üretim basamağı için başabaş noktası ve sınırlı pazar talebine göre kâr potansiyeli ayrı ayrı hesaplanır.
- **Doğrusal Olmayan (Eğrisel) Fonksiyonlar:** Satılan her birimde fiyat ve maliyet değişiyorsa hem toplam gelir hem toplam maliyet eğri olur ve grafikte **iki başabaş noktası** ortaya çıkar. İlk nokta **kâra geçiş noktası**, ikinci nokta ise kârlılığın bittiği **zarara geçiş noktası**dır. İşletme üretimini bu iki nokta arasında tutmalıdır. Maksimum kâr noktası iki noktanın tam ortasında olmak zorunda değildir; kâr fonksiyonunun birinci türevinin sıfır olduğu, yani toplam gelirin türevi olan **marjinal gelirin** toplam maliyetin türevi olan **marjinal maliyete** eşitlendiği ($MG = MM$) üretim hacminde kâr zirveye ulaşır.

#### Yatırım Alternatiflerinin Seçiminde Başabaş
Farklı yatırım seçeneklerinin sabit ve değişken maliyet yapıları farklıdır. Ölçek ekonomileri nedeniyle (bkz. [[ders-6#Kapasite, maliyet ve ölçek ekonomileri|ölçek ekonomileri]]) küçük ölçekli yatırımın sabit maliyeti düşük, birim değişken maliyeti yüksek; büyük ölçekli yatırımın ise sabit maliyeti yüksek, birim değişken maliyeti düşüktür.

Üç farklı tesis seçeneğinin ($F_1, F_2, F_3$) toplam maliyet doğruları aynı grafikte kesiştirildiğinde, toplam gelir eğrisini çizmeden bile üç talep bölgesi ayrışır:
- Birinci (düşük) talep bölgesinde en düşük maliyeti $F_1$ verir.
- İkinci (orta) talep bölgesinde en düşük maliyet $F_2$'dedir.
- Üçüncü (yüksek) talep bölgesinde $F_3$ avantajlı olur.

Pazar talebi hiç üçüncü bölgeye çıkmayacaksa birim değişken maliyeti en düşük olsa bile $F_3$ yatırımını yapmak rasyonel değildir; çünkü o tesis başabaşa ulaşamaz. Farklı toplam gelir eğrileri altında küçük ölçekli seçenek de yüksek birim maliyeti yüzünden başabaşa hiç ulaşamayabilir. Maliyet doğruları birbirine eşitlenerek hangi hacimden sonra hangi yatırımın üstünleştiği kolayca hesaplanır.

---

## 2. Yatırım Projesi Değerleme Yöntemleri

Yüksek maliyetli ve uzun ömürlü yatırımlarda başabaş analizi tek başına yetmez. Fizibilite çalışmalarının finansal etüt aşamasında (bkz. [[ders-4#3.3. Finansal Etüt|finansal etüt]]) **[[Proje Değerleme Yöntemleri]]** kullanılır. Büyük risk ve sapma payı nedeniyle karar tek bir yönteme bağlanmaz; birden fazla yöntemin sonucu ortak zeminde tartılır.

### 2.1 Paranın Zaman Değeri

**[[Paranın Zaman Değeri]]**, bugünkü para ile gelecekteki aynı tutardaki paranın eş değer olmadığını ortaya koyar. Cebinizdeki 1.000 TL'yi yıllık %40 faizle bankaya koyduğunuzda bir yıl sonra 1.400 TL, iskonto oranı sabit kalırsa iki yıl sonra 1.960 TL olur. Zaman değeri yaklaşımında bugünkü 1.000 TL, bir yıl sonraki 1.400 TL ve iki yıl sonraki 1.960 TL aynı paradır.

Gelecekteki değeri bugüne çevirmek için işlemin tersi yapılır; her dönem için $(1 + i)$ ile bölünür. Buradaki $i$ oranına teknik olarak **[[İskonto Oranı]]** (indirgeme oranı) denir:
$$BD = \frac{GD}{(1 + i)^n}$$
Örneğin Henry Ford'un geçmişte 100 doların altında sattığı otomobil bugün kabaca 30.000 dolara alınabilmektedir. Bu durum otomobilin pahalandığını değil (aksine reelde ucuzlamıştır), paranın zaman içindeki değerinin değiştiğini gösterir. Benzer şekilde 10 milyon dolarlık ve 20 yıl ömürlü bir yatırımdan toplam 20 milyon dolar dönmesi, 10. ve 15. yıllarda gelecek paralar bugüne indirgenmeden gerçek kazanç sayılmaz.

### 2.2 Paranın Zaman Değerini Dikkate Alan Yöntemler

Bu yöntemlerin ortak sorusu, hesaplamada kullanılacak **$i$ (iskonto) oranının** nasıl seçileceğidir. Uzun vadede enflasyonu öngörmek zordur. Bu nedenle daha rasyonel ölçüt, yatırımın finansmanında kullanılan **uzun dönemli fon kaynağının (piyasa faiz) oranı**dır. Yatırım tamamen öz kaynakla yapılsa bile bu paranın bir [[Alternatif Maliyet|alternatif maliyeti]] bulunduğundan (bkz. [[ders-13#3.2 Alternatif Maliyet, Reel Getiri ve Risk-Kâr Dengesi|alternatif maliyet]]) borçla finanse ediliyormuş gibi piyasadaki uzun dönemli finansman oranı esas alınır.

#### Net Bugünkü Değer (NBD)
Yatırımın ekonomik ömrü boyunca sağlayacağı tüm nakit girişleri ile ömür sonundaki **[[Hurda Değer|hurda değerin]]** (ekonomik varlığın son piyasa değeri, bkz. [[ders-13#4.2 Uzun Vadeli Yabancı Kaynaklar (1 Yıldan Fazla)|hurda değer]]) bugüne indirgenmiş toplamından, nakit çıkışlarının bugünkü değerinin çıkarılmasıdır:
$$NBD = \sum_{t=T}^{N} \frac{G_t}{(1+i)^t} + \frac{H}{(1+i)^N} - \sum_{s=1}^{M} \frac{C_s}{(1+i)^s}$$
- $T$ nakit girişlerinin başladığı dönemdir. Örneğin 3 yıl süren bir tesis kurulumunda ilk iki yıl gelir olmaz, gelir 3. veya 4. yılda başlar.
- Hurda değer ($H$) yalnızca ekonomik ömrün sonunda ($N$. yıl) oluştuğu için tek başına $(1+i)^N$'e bölünür.
- **Karar Kuralı:** İlke olarak **$NBD \ge 0$** aranır ve değer ne kadar büyükse yatırım o kadar iyidir. Kamu yatırımlarında sosyal faydalar ve ekonomik faaliyetin diğer sektörleri besleyen [[ders-2#Bölgesel Kalkınma İşlevi|bölgesel kalkınma]] etkisi nedeniyle $NBD = 0$ (maliyetine iş) kabul edilebilir; sıfırın altı kamu kaynağı israfıdır. Özel girişimci ise 10 milyon dolar yatırıp 1 TL NBD kazanmak için risk almaz; kendi amacına uygun tatmin edici pozitif bir eşik arar.

#### Fayda-Maliyet Oranı (FMO)
Nakit girişlerinin (hurda değer dâhil) bugünkü değerinin, nakit çıkışlarının bugünkü değerine oranıdır.
- $FMO = 1$ olması giriş ve çıkışların bugünkü değerinin eşitliğini, yani $NBD = 0$ durumunu gösterir.
- Oran 1'den ne kadar büyükse yatırım o kadar avantajlıdır. Sıfır çıkması nakit girişi olmadığını ifade eder.

#### İç Kârlılık Oranı (İKO)
Yatırımın **net bugünkü değerini sıfıra eşitleyen iskonto oranı**dır. NBD yönteminden farkı, $i$ değerinin dışarıdan verilmemesi; $NBD = 0$ yazılarak $i$'nin denklemden çözülmesidir. 20 yıllık bir projede yüksek dereceli denklem çıktığından eskiden hazır tablolarla, günümüzde ise bilgisayarlarla hesaplanır.
- **Karar Kuralı:** Bulunan oran (örneğin %35), uzun dönemli fon finansman oranına en az eşit, tercihen ondan **yüksek** olmalıdır. Piyasa faiz oranında NBD pozitif çıkarken onu sıfıra indirecek daha yüksek bir oran bulunuyorsa, iki oran arasındaki fark yatırımın reel kârını temsil eder. Alternatifler arasında İKO'su yüksek olan seçilir.

### 2.3 Paranın Zaman Değerini Dikkate Almayan Yöntemler

Zaman değerini dikkate alan yöntemler, koyulan sermayenin girişimcinin cebine **ne zaman geri dönüp** yeni bir yatırımda kullanılabileceğini göstermez. Bu boşluğu zaman değerini dışarıda bırakan yöntemler doldurur.

#### Geri Ödeme (İtfa) Süresi
**[[İtfa Süresi]]**, yapılan yatırım tutarının sağlanan net nakit girişleriyle kaç yılda geri kazanıldığını ölçer. Normalde amortismanlar düşülerek net nakit girişi üzerinden hesaplanır; paranın zaman değeriyle hesabı çok güç olduğundan dikkate alınmadan uygulanır.

*Sayısal Örnek:* 3 yılda kurulan ve 10 yıl ekonomik ömürlü bir yatırımda nakit çıkışları 1. yıl 2 milyon $, 2. yıl 2,5 milyon $, 3. yıl 5 milyon $ olsun (toplam çıkış **9,5 milyon $**). Nakit girişleri 3. yılda deneme üretimleriyle 0,5 milyon $, 4. yılda 1 milyon $, 5. yılda 3 milyon $, 6. yılda 6 milyon $ olarak gerçekleşsin. Kümülatif girişler sırasıyla 0,5 -> 1,5 -> 4,5 -> 10,5 milyon $ olur. 9,5 milyon dolarlık çıkış 5. ile 6. yıl arasında, yaklaşık **5,5 yılda** geri döner.

İtfa süresinin **kısa** olması tercih edilir; kaynak ne kadar çabuk dönerse başka yatırımlara o kadar erken yönlendirilebilir. Büyük ölçekli yatırımlarda günümüzde en kısa itfa süresi **enerji sektöründe** görülür (güneş santrallerinde 3,5-4 yıl, genel olarak 3,5-7 yıl aralığı).

#### Yatırım Hasıla Oranı (Yatırım Getiri Oranı)
Daha çok kısa vadeli yatırımlarda kullanılan bu yöntemde, amortisman dışı ortalama net nakit girişinden yıllık ayrılacak amortismanlar çıkarılır ve sonuç yatırım tutarının **yarısına** bölünür. Paydada yarısının alınması, kalan kısmın amortismanlarla karşılanacağı mantığına dayanır ve yatırımın geri dönüş hızını kabaca ölçer.

| Yöntem | Zaman Değeri | Temel Ölçüt / Eşik | Üstünlüğü |
| :--- | :--- | :--- | :--- |
| **Net Bugünkü Değer (NBD)** | Dikkate alır | $NBD \ge 0$, büyük olan iyi | Reel net parasal kazancı gösterir |
| **Fayda-Maliyet Oranı (FMO)** | Dikkate alır | $FMO \ge 1$, büyük olan iyi | Birim çıkış başına bugünkü getiriyi verir |
| **İç Kârlılık Oranı (İKO)** | Dikkate alır | $\text{İKO} \ge \text{Finansman Oranı}$ | Dışarıdan $i$ seçmeden getiri yüzdesi üretir |
| **Geri Ödeme (İtfa) Süresi** | Dikkate almaz | Kısa olan iyi | Paranın dönüş hızını ve yeniden yatırım zamanını gösterir |
| **Yatırım Hasıla Oranı** | Dikkate almaz | Yüksek olan iyi | Kısa vadeli yatırımlarda hızlı geri dönüş göstergesi verir |

---

## 3. Çağdaş İşletmecilikte Tedarik Zinciri Yönetimi

### 3.1 Ürünün mü, İşletmenin mi Tedarik Zinciri?

**[[Tedarik Zinciri]]**, bir ürünün ilk kaynak aşamasından nihai kullanıcıya ulaşana kadar geçirdiği tüm aşamaları, çağdaş yapıda ise ürünün tüketiciden geriye dönüşünü de (**[[Kapalı Döngü Tedarik Zinciri]]** / *closed-loop supply chain*) kapsar.

Özü itibarıyla tedarik zinciri **ürünündür**. Bir tekstil işletmesinde iç giyim, günlük giyim, gömlek ve dış giyimin kumaş kaynakları ile dağıtım kanalları birbirinden farklıdır; işletmede kaç farklı ürün varsa o kadar tedarik zinciri işler. Buna karşılık işletmenin tüm kaynaklarını rasyonel biçimde eşgüdümlemesi gerektiğinden, bu ürün zincirlerinin bütünü **işletmenin tedarik zinciri** olarak ortak bir çerçevede yönetilir.

```mermaid
flowchart LR
    subgraph Ust["Üst Akış (Çok Katmanlı Tedarik)"]
        T3["Ham Madde / Kaynak<br/>(Petrol, Kauçuk, Pigment)"] --> T2["Alt Tedarikçiler<br/>(Plastik, ASML, TSMC)"]
        T2 --> T1["1. Kademe Tedarikçi<br/>(Şişe, Foxconn)"]
    end
    T1 --> O["Ana İşletme / Üretici"]
    subgraph Alt["Alt Akış (Dağıtım)"]
        O --> D1["Ana Dağıtımcı / Toptancı"] --> D2["Perakendeci"] --> M["Nihai Müşteri"]
    end
    M -.->|"Geri Dönüş (Kapalı Döngü)"| O
```

### 3.2 Küresel Rekabet Gücü, Katmanlı Ağ ve İzlenebilirlik

Günümüzde bir işletmenin rekabet gücünü kendi duvarları içinde yaptıklarından çok, parçası olduğu tedarik zinciri belirler. Neredeyse hiçbir işletme bütün işi tek başına yapmaz. Çinli **BYD** birçok alt bileşeni kendi üretmesine karşın lastiklerini dışarıdan alır, Türkiye satışında ise (doğrudan satış yapan Tesla'dan farklı olarak) ALJ ile işbirliğine gider.

Küresel teknoloji ekosisteminde finansal büyüklükten bağımsız kritik zincir düğümleri vardır:
- **Apple** telefonlarının ana üretimini **Foxconn** yürütür; Foxconn'daki bir aksama Apple'ı doğrudan geriye düşürür.
- 7 nanometre ve altı ileri çiplerin neredeyse tamamını Tayvanlı **TSMC** üretir; yapay zekâ çipleriyle öne çıkan **Nvidia** da TSMC olmadan bu üretimi yapamaz.
- Bu ileri çipleri üreten makinelerin dünyadaki tek üreticisi ise Hollandalı **ASML**'dir.

Pandemi sonrası yaşanan çip krizinde sensör ve çip bulamayan otomobil üreticileri, yıllarca daha az sensörlü araçlar üretmek zorunda kalmıştır.

Zincir **üst akış** (tedarikçiler tarafı) ve **alt akış** (müşteriye dağıtım tarafı) yönünde katman katman genişler. Basit bir silgi bile doğal kauçuğu (Malezya, Endonezya), boya pigmenti ve işleme aşamalarıyla elinize gelene kadar dünyada en az iki üç tur atar. İçilen suyun şişesinde birinci kademe şişeciden geriye doğru plastik üreticisine, rafineriye ve ham petrole gidilir. Bir otomobil yaklaşık 4.000 parçadan oluşur; her parça birden fazla tedarikçiden ve onların alt tedarikçilerinden geldiğinde ağ on binlerce firmaya yayılır. Örneğin **Xerox**'un yalnızca ilk kademedeki doğrudan tedarikçi sayısı 10.000'dir.

Bu genişleme **[[İzlenebilirlik]]** sorununu doğurur. Çin'den alınan bir boyanın gerçek üreticisi Vietnam'da olabilir; oradaki muson yağışları sel yüzünden üretimi durdurduğunda zinciri izlemeyen işletme krizi ancak mal kesildiğinde fark eder. Günümüzde yalnızca bu küresel ağları izleme hizmeti sunan uzman şirketler faaliyet gösterir.

### 3.3 Toplam Maliyet, İşlem Maliyetleri ve Baskınlık Dinamiği

Geleneksel yaklaşımda toplam maliyet sabit ve değişken maliyetlerin toplamıdır. Tedarik zincirinde ise **toplam maliyet**, ham maddeden perakendeciye kadar tüm halkaların üretim maliyetleri ile kâr marjlarının birikerek nihai satış fiyatına (örneğin 10 TL'lik silgiye) yansımasıdır. Tek bir üretici kendi tesisinde maliyeti en fazla %5-10 kısabilir; rekabetçi fiyat için zincir genelinde izlenebilirlik, bilgi paylaşımı ve sermaye ortaklığı olmadan ortak gibi çalışmaya dayalı uzun dönemli işbirlikleri (*cooperation*, *collaboration*) gerekir.

Uzun dönemli ilişkiler **[[İşlem Maliyeti|işlem maliyetlerini]]** düşürür. Her alımda yeni satıcı aramak, teklif toplamak, sözleşme hazırlamak ve uluslararası ticarette ödeme güvencesi kurmak hem zaman hem para kaybıdır. Kritik tedarikçilerle kurulan kalıcı ilişkiler bu maliyeti ortadan kaldırır; ancak 10.000 tedarikçinin tamamıyla değil, stratejik öneme sahip olanlarla yürütülür.

#### Çıkar Çatışması ve Baskınlık (Güç Kullanımı)
İşbirliği niyeti olsa da zincirdeki her üye kendi kârını büyütmeye çalışan bağımsız bir işletmedir. Satıcı yüksek fiyat, alıcı düşük maliyet istediği için çatışma kaçınılmazdır. Müşteriye yakınlık veya kritik bir kaynağın kontrolü zincirde **baskınlık** doğurur (perakendeci, tedarikçi, ana üretici, toptancı veya taşıyıcı baskın zincirler). Baskın gücün nasıl kullanıldığı zincir performansını belirler:

- **Yıkıcı Baskınlık Örneği (Walmart):** Çok büyük bir perakendeci olan Walmart, ucuz fiyat hedefiyle tedarikçilerini aşırı maliyet indirimine ve katı koşullara zorlamış, birçok büyük tedarikçisinin batmasına yol açmıştır. Tedarikçiyi ezmek uzun vadede yeni tedarikçi arama ve ilişki kurma maliyetiyle baskın firmaya da zarar verir.
- **Geliştirici Baskınlık Örneği (Toyota):** Toyota, baskın gücünü birlikte çalıştığı tüm tarafları geliştirmek için kullanır. Kendi tüzel kişiliği dışındaki yetkili servislerde bile sözleşmeler yoluyla [[ders-11#1.4 Destekleyici Araçlar|5S düzeni]], fiziki temizlik, kalite politikası ve müşteri geri bildirimiyle hızlı düzeltme sistemi işletir. Tedarikçi tarafında ise süreç yeterliliği denetimleri yapar, gerektiğinde kendi personelini görevlendirerek eğitim ve danışmanlık verir.

### 3.4 Ağ Yapısı, Dayanıklılık ve Küresel Korumacılık

Tedarik zinciri faaliyetlerinin kabaca %80'ini nakliyeden çok daha geniş bir kavram olan lojistik, %20'sini ise idari zincir yönetimi oluşturur. Üstelik yapı tek sıra bir zincir değil, iç içe geçmiş bir **ağ**dır. Örneğin **Samsung**, Apple'ın doğrudan rakibi olduğu hâlde Apple telefonlarının ekran tedarikçisidir; **TSMC** ise birbiriyle rekabet eden iki devin de çip tedarikçisidir.

Pandemi, Rusya-Ukrayna savaşı, ABD-İran gerilimi, ticaret savaşları ve yapay zekânın tetiklediği dönüşümle birlikte büyük küresel şoklar süreklileşmiştir. Bu ortamda esneklik (değişime uyum) tek başına yetmemekte, **[[Dayanıklılık|dayanıklılık]]** (*resilience*) öne çıkmaktadır. Dayanıklılık, ani bir şok karşısında zincirin bozulmadan ne kadar süre ayakta kalabildiğini ve bozulduğunda ne kadar kısa sürede toparlanabildiğini ifade eder.

Şoklar ve korumacı politikalar üretim coğrafyasını da değiştirmektedir:
- **Offshoring'den Inshoring ve Nearshoring'e:** Geçmişte ucuz maliyet için deniz aşırı ülkelerde üretim (**offshoring**) yaygındı. Bugün şirketler dayanıklılığı artırmak adına üretimi ve kaynakları ülke içine (**inshoring**) veya yakın coğrafyaya (**nearshoring**) çekmeye yönelmektedir.
- **Pazara Giriş Koşulları ve Made in Europe:** Dünyadaki endüstriyel robot yatırımlarının yaklaşık %65'ini tek başına Çin yapmaktadır. İstihdamı ve geliri korumaya çalışan ABD gümrük duvarlarını yükseltirken, Avrupa Birliği'nde de **[[ders-11#1.3 Temel İlkeler, Çekme Sistemi ve Kümelenme|Made in Europe]]** yaklaşımı (Avrupa'da satılacak araçların örneğin %70'inin AB sınırları içinde üretilmesi koşulu) gündeme gelmiştir. BYD'nin Avrupa'ya yakın üretim üssü kurmak için planladığı Manisa yatırımını şimdilik askıya alıp AB üyesi Macaristan'a yönelmesi bu pazara giriş koşullarının sonucudur. Ana sanayiden çok Avrupa'ya hizmet veren güçlü bir **yan sanayi** ülkesi olan Türkiye açısından, bu çerçevenin dışında kalmak ek gümrük maliyetleri ve rekabet kaybı riski doğurmaktadır.