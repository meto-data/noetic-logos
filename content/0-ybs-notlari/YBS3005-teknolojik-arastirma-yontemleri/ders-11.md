---
created: "2026-12-15"
title: "11- Nitel Veri Analizi ve Araştırmanın Raporlanması"
---
 
Bilimsel araştırma yolculuğunun son iki durağı, sayısal olmayan ham metin yığınlarından sistemli bulgular çıkarmak (**[[Nitel Veri Analizi]]**) ve elde edilen tüm nicel ya da nitel çıktıları evrensel akademik standartlara uygun yazılı bir esere dönüştürmektir (**[[Araştırma Raporu]]**). Yirmi saatlik bir görüşme kaydı döküldüğünde yaklaşık iki yüz sayfalık yoğun bir metne dönüşür. Bu metni gelişigüzel okuyup izlenim aktarmak bilimsel analiz değildir; aksine her adımı belgelenen, denetlenebilir ve şeffaf bir kodlama disiplini gerekir. Analiz tamamlandığında ise bütün emek, kapak sayfasından kaynakça ve eklere uzanan standart bir rapor mimarisi içinde okuyucuya, hakem heyetine veya jüriye sunulur.

```mermaid
flowchart TD
    A["Ham Nitel Veri<br/>(Görüşme Dökümleri, Gözlem Notları, Belgeler)"] --> B["Kodlama ve Soyutlama<br/>(Veri Parçası -> Kod -> Kategori -> Tema)"]
    B --> C["Analiz Yaklaşımı<br/>(İçerik Analizi / Tematik Analiz)"]
    C --> D["Kalite ve Güvenilebilirlik<br/>(Üçleme, Denetim İzi, Katılımcı Teyidi, Kodlayıcı Uyumu)"]
    D --> E["Araştırmanın Raporlanması<br/>(Makale, Tez, Kitap, Bildiri, Poster, Kurum Raporu)"]
    E --> F["Standart Rapor Mimarisi<br/>(Özet, Giriş, Literatür, Yöntem, Bulgular, Sonuç, Kaynakça, Ekler)"]
```

## 1. Nitel Veri Analizinin Mantığı

Nitel analiz, metni parçalara ayırma (**kodlama**) ve bu parçaları yeni bir kavramsal bütün hâlinde birleştirme (**tema oluşturma**) döngüsüdür. Amaç, katılımcıların anlattıklarını özetlemek değil, satır aralarında yatan tekrarlı anlam örüntülerini görünür kılmaktır (bkz. [[ders-8#Nitel Metin Verisi ve Kavram Çıkarma Mantığı|kavram çıkarma]]).

Nitel analizin öznel ve bu yüzden kolay olduğu yönündeki yaygın kanı gerçeği yansıtmaz. Bilâkis her yorum adımının veriye dayalı gerekçesini belgelemek gerektiği için çoğu zaman nicel analizden daha yoğun emek ve disiplin ister. Süreci yöneten temel ilkeler şunlardır:

- **Eş Zamanlı ve Döngüsel İlerleyiş:** Analiz, tüm veriler toplandıktan sonra değil, ilk görüşmeyle birlikte başlar. `Veri -> Kodlama -> Örüntü -> Yeni Veri -> Kodların Gözden Geçirilmesi` döngüsü sonraki görüşme sorularını da besler.
- **Analiz Birimi:** Kodlamanın hangi parçaya uygulanacağı baştan belirlenir: kelime, cümle, paragraf veya **anlam birimi**. Bilişim ve YBS araştırmalarında genellikle tek bir düşünceyi taşıyan anlam birimi esas alınır.
- **Şeffaflık ve Doğrudan Alıntı:** Hangi ham ifadenin hangi koda dönüştüğü dışarıdan izlenebilmelidir; bu şeffaflık, nicel araştırmadaki [[ders-1#Bilim ve Bilimsel Araştırma|tekrarlanabilirlik]] ilkesinin nitel karşılığıdır. Raporlamada her tema, katılımcı kimliğini gizleyen kodlarla (`K3`, `K7` gibi) doğrudan alıntılarla desteklenir.
- **Yazılım Desteği:** `MAXQDA`, `NVivo` ve `ATLAS.ti` nitel analizde yaygın kullanılan yazılımlardır; küçük ölçekli projelerde `Excel` de kâfidir. Ancak yazılım kodlamayı araştırmacının yerine yapmaz, yalnızca kodları ve alıntıları düzenli biçimde yönetir.

## 2. İçerik Analizi ve Tematik Analiz

Metin verisini çözümlemede öne çıkan iki ana yöntem **[[İçerik Analizi]]** ve **[[Tematik Analiz]]**'dir.

### İçerik Analizi
İçerik analizi, metindeki verinin sistematik ve çoğu zaman sayısallaştırılabilir kategorilere ayrılmasıdır; bu yönüyle nitel ve nicel yaklaşımlar arasında köprü kurar. Üç biçimde uygulanır:

- **Nicel içerik analizi:** Önceden tanımlanmış kategorilerin metinde kaç kez geçtiğinin sayılması.
- **Nitel (yönlendirilmiş) içerik analizi:** Mevcut bir kuramdan türetilen kategorilerle metnin tümdengelimsel biçimde kodlanması.
- **Toplamsal içerik analizi:** Belirli sözcüklerin sıklığının sayılıp ardından geçtikleri bağlamın yorumlanması.

Sağlıklı bir kategori sistemi üç koşulu taşımalıdır: **kapsayıcılık** (her anlamlı veri bir kategoriye girebilmeli), **karşılıklı dışlayıcılık** (aynı veri birimi iki farklı kategoriye birden düşmemeli) ve **tutarlılık**. Bilişim sahasında uygulama mağazası yorumları, yazılım hata raporları ve açık uçlu anket yanıtları sıklıkla içerik analiziyle sınıflandırılır ve frekanslarla raporlanır (*"Katılımcıların 12'si, n = 15, eğitim yetersizliğinden söz etmiştir"*). En temel sınırlılığı, sayıma odaklanırken bağlamı ve anlam derinliğini yitirme riskidir; sayı tek başına yorum üretmez.

### Tematik Analiz (Braun ve Clarke'ın Altı Aşamalı Modeli)
Nitel araştırmada en yaygın kullanılan yaklaşım olan tematik analiz, veri setindeki derin anlam örüntülerini (temaları) ortaya çıkarır ve altı aşamada yürütülür:

1. **Veriye aşinalık:** Görüşme dökümlerinin defalarca okunması ve ilk analitik izlenimlerin not alınması.
2. **İlk kodların üretilmesi:** Anlamlı veri parçalarına etiketlerin atanması.
3. **Temaların aranması:** Benzer kodların üst anlam kümeleri altında gruplanması.
4. **Temaların gözden geçirilmesi:** Her temanın hem kendi içinde tutarlı olması hem de diğer temalardan net biçimde ayrışması sınanır.
5. **Temaların tanımlanması ve adlandırılması:** Her temanın sınırlarının ve özünün açıkça yazılması.
6. **Raporlama:** Temaların katılımcı alıntılarıyla desteklenip literatürle ilişkilendirilmesi.

Burada kritik bir kural vardır: **Tema, yalnızca en sık tekrar eden ifade değildir.** Araştırma sorusu açısından belirleyici ve açıklayıcı olan örüntüdür; tek bir kez dile getirilmiş olsa bile çok güçlü bir mekanizmayı yakalayan ifade tema değeri taşıyabilir.

| Karşılaştırma Boyutu | İçerik Analizi | Tematik Analiz |
| :--- | :--- | :--- |
| **Temel Odak** | Kategorilerin içeriği ve görülme sıklığı | Metnin altındaki anlam örüntüleri |
| **Sayısallaştırma** | Frekanslar çoğunlukla raporlanır | Genellikle sayısal sıklık raporlanmaz |
| **Kategori Kaynağı** | Çoğunlukla kuramdan/önceden belirlenir | Çoğunlukla doğrudan veriden türetilir |
| **Yorum Düzeyi** | Daha betimleyici | Daha yorumlayıcı |
| **Tipik Kullanım** | Açık uçlu anketler, hata raporları, dokümanlar | Derinlemesine görüşmeler ve odak gruplar |

## 3. Kodlama Türleri, Soyutlama Hiyerarşisi ve Örnek Vaka

**[[Kodlama]]**, ham veri parçalarına analitik etiketler atama işlemidir. Kodların kaynağına göre üç yaklaşım ayrılır: Kodların doğrudan veriden çıktığı keşif odaklı **tümevarımsal kodlama**, önceden kuramsal çerçeveden getirilen **tümdengelimsel kodlama** ve kuramsal bir başlangıç listesine sahadan çıkan yeni kodların eklendiği **karma kodlama** (uygulamada en yaygın biçim). Katılımcının kendi özgün ifadesinin değiştirilmeden etiket yapılmasına ise **in vivo kod** denir (*"çift kayıt derdi"* veya *"her şeyin yedeğini alıyorum"* gibi).

Analiz ilerledikçe soyutlama düzeyi dört basamakta yükselir ve üç kodlama aşamasından geçer:

```mermaid
flowchart LR
    V["Ham Veri Parçası"] -->|"Açık Kodlama<br/>(Satır satır ilk etiketler)"| K["Kod"]
    K -->|"Eksenel Kodlama<br/>(İlişki kurma ve gruplama)"| KT["Kategori"]
    KT -->|"Seçici Kodlama<br/>(Ana örüntü etrafında düzenleme)"| T["Tema"]
```

### Somut Vaka: Öğrenci Bilgi Sistemi (ÖBS) Direnci Analizi
Altı katılımcının yeni bir Öğrenci Bilgi Sistemine direncini inceleyen bir çalışmada süreç şöyle işler:

- **Açık Kodlama:** Katılımcı ifadelerinden veriye yakın kodlar çıkarılır: K1'in notları hem sisteme hem kendi Excel dosyasına işlemesinden `sisteme güvensizlik` ve `paralel kayıt tutma`; K3'ün iki saatlik sunumu unutmasından `yetersiz eğitim`; K5'in aynı bilgiyi üç ekrana girmesinden `çift/çoklu veri girişi` ve `iş yükü artışı`; K7'nin sınav haftası çökmesi sonrası her şeyi yedeklemesinden `sistem kesintisi deneyimi` ve `yedekleme davranışı`; K9'un bilgi işleme ulaşamamasından `destek erişilemezliği`; K11'in kâğıt listeyi hızlı bulmasından `alışkanlık` ve `eski yöntemin hızlı algılanması`.
- **Eksenel Kodlama (Kategoriler):** Kodlar dört kategoride toplanır: *Sisteme duyulan güven*, *Yetkinlik ve destek*, *İş yükü ve süreç tasarımı* ve *Bireysel eğilimler*.
- **Temalar ve Gözden Geçirme (Aşama 4):** Kategoriler arasındaki ilişkiden üç tema doğar: (1) **"Güvenilmeyen sistem, çoğaltılan iş"** (güvensizliğin paralel kayda, bunun da artan iş yüküne ve dirence yol açtığı mekanizma), (2) **"Yalnız bırakılmışlık: eğitim ve destek boşluğu"** ve (3) **"Alışkanlığın konforu"**. Gözden geçirme aşamasında `eski yöntemin hızlı algılanması` kodunun iki tema arasında örtüştüğü görülünce, bu kod Tema 3'e taşınır ve kararın gerekçesi denetim izine kaydedilir. İyi bir tema yalnızca olguları listelemez, aralarındaki işleyiş mekanizmasını gösterir.

## 4. Nitel Araştırmada Kalite Ölçütleri (Güvenilebilirlik)

Nitel araştırma, nicel istatistiğin genellenebilirlik ve sabit tekrarlanabilirlik ölçütlerini birebir devralmaz; bunun yerine **güvenilebilirlik** (*trustworthiness*) çatısı altında dört karşılık kullanır:

| Nicel Ölçüt | Nitel Karşılığı | Temel Sorusu | Sağlanma Stratejileri |
| :--- | :--- | :--- | :--- |
| **İç Geçerlik** | **İnandırıcılık** (*Credibility*) | Bulgular katılımcı gerçekliğini doğru yansıtıyor mu? | Uzun süreli etkileşim, **üçleme**, **katılımcı teyidi** (*member checking*) |
| **Dış Geçerlik** | **Aktarılabilirlik** (*Transferability*) | Okuyucu bulguları kendi bağlamına taşıyabilir mi? | Ayrıntılı bağlam betimlemesi (*thick description*), amaçlı örnekleme |
| **Güvenirlik** | **Tutarlılık** (*Dependability*) | Analiz süreci başından sonuna izlenebilir mi? | **Denetim izi**, karar günlüğü, kod defteri, kodlayıcılar arası uyum |
| **Nesnellik** | **Teyit Edilebilirlik** (*Confirmability*) | Bulgular önyargıdan değil veriden mi geliyor? | Ham verinin ve kod defterinin saklanması, **yansıtıcılık** (*reflexivity*) |

### Üçleme (Triangulation)
Farklı kaynak veya açılar aynı sonucu işaret ediyorsa bulguya duyulan güven artar. Sosyolog Norman Denzin'in sınıflandırmasına göre dört tür **[[üçleme]]** vardır:

1. **Veri üçlemesi:** Aynı konuyu farklı kaynaklardan incelemek (yeni bir yazılımın benimsenmesinde çalışanlar, yöneticiler ve BT ekibiyle ayrı ayrı görüşmek).
2. **Araştırmacı üçlemesi:** Aynı veriyi birden fazla araştırmacının bağımsız biçimde kodlayıp sonuçları karşılaştırması.
3. **Yöntem üçlemesi:** Aynı soruya farklı yöntemlerle bakmak (görüşme, gözlem ve belge incelemesini birleştirmek veya nitel görüşme ile nicel anketi bir arada yürüten [[ders-2#Karma Yöntem Araştırmaları ve Desenleri|karma yöntem]] kullanmak).
4. **Kuram üçlemesi:** Aynı veriyi farklı kuramsal merceklerle okumak (teknoloji benimsemesini hem Teknoloji Kabul Modeli hem de kurumsal kuram açısından yorumlamak).

### Denetim İzi (Audit Trail) ve Yansıtıcılık
**[[Denetim İzi]]**, başka bir araştırmacının analiz boyunca alınan kararları adım adım izleyebilmesini sağlayan belgeleme sistemidir. Denetim izi tutulmayan bir nitel çalışma, ulaştığı sonuçlar ne kadar makul görünürse görünsün denetlenemediği için bilimsel değerini kaybeder. Kaydedilmesi gereken beş temel unsur şunlardır:

1. **Ham veri:** Görüşmelerin ses kayıtları, dökümleri (transkript), gözlem notları ve belgeler.
2. **Kodlama süreci:** İlk kod listesi; kodların nasıl birleştirildiği, değiştirildiği veya silindiği ve alıntı eşleşmeleri.
3. **Tema oluşumu:** Kodlardan temalara geçiş ve temaların birleştirilme/ayrılma gerekçeleri.
4. **Araştırmacı günlüğü:** Süreçteki kararların gerekçeleri (örneğin *"8. görüşmeden sonra güven kodunu, katılımcılar ikisini ayırdığı için kurumsal güven ve teknolojiye güven olarak ikiye böldüm"* notu).
5. **Yöntemsel kararlar:** Katılımcıların seçim ölçütleri, soru formundaki değişiklikler ve [[ders-8#Uygulama Teknikleri ve Odak Grup Görüşmesi|veri doygunluğu]] gerekçesiyle toplamanın ne zaman durdurulduğu.

Buna ek olarak **yansıtıcılık** (*reflexivity*), araştırmacının çalışma konusu karşısındaki kendi konumunu ve olası önyargılarını okura açıkça beyan etmesidir.

### Kodlayıcılar Arası Uyum: Yüzde Uyum ve Cohen Kappa Ayrımı
Aynı metni iki araştırmacının bağımsız kodladığı durumlarda yalnızca **yüzde uyum** (Miles ve Huberman ölçütü: `≥ %80` kabul edilebilir) raporlamak eksik kalır; zira iki kategorili (*var / yok*) bir kodlamada iki kişi tamamen rastgele karar verse dahi şans eseri `%50` civarında zaten uyuşacaktır. **[[Cohen Kappa]] ($\kappa$)**, bu şans eseri uyum payını düşerek çok daha dürüst bir güvenirlik ölçütü sunar (`0,41 - 0,60` orta, `0,61 - 0,80` iyi, `0,81 - 1,00` mükemmel uyum).

Örneğin 50 veri biriminde iki kodlayıcı `%80` oranında uzlaştığında yüzeyde yeterli görünse de şans düzeltmesi yapıldığında $\kappa = 0,60$ (sınırda orta düzey) çıkabilir. Böyle bir durumda analiz doğrudan yayımlanmaz: Ayrışan birimler tartışılır, **kod defterindeki** tanımlar netleştirilir (örneğin destek yetersizliği, sistem güveni kodundan ayrılır) ve yeni bir alt kümede tekrar bağımsız kodlama yapılarak $\kappa \ge 0,70$ hedefi yakalanır.

## 5. Araştırmanın Raporlanması ve Araştırma Raporunun İçeriği

Bilimsel araştırma, elde edilen bulguların standart bir yazılı dokümana dökülmesiyle kamusal bilim bilgi havuzuna katılır. [[ders-4#Akademik İndeks Hiyerarşisi ve Bilimsel Ürün Türleri|Bilimsel ürünler]] farklı formatlarda üretilebilir: **makale, kitap, bildiri, poster, tez** ve **kurum raporları**.

Hangi türde yazılırsa yazılsın nitelikli bir araştırma raporu üç temel özelliği taşımalıdır:

- Doğrudan, açık ve anlaşılır bir dille kaleme alınmalıdır.
- Bütüncül bir yaklaşım sunmalı, kendi içinde tutarlı ve nesnel olmalıdır.
- Araştırmanın kime, ne zaman, nerede, nasıl ve ne kadar sürede sunulacağına dair sınırları tanımlanmış, standart bir biçimsel yapı izlemelidir (krş. [[ders-1#Bilimsel Ürün Raporlama Formatı (IMRaD Mimarisi)|IMRaD mimarisi]]).

### Araştırma Raporunun Standart Bölümleri

Kapsamlı bir araştırma raporunun veya tezin eksiksiz yapısı on üç bölümden oluşur:

1. **Kapak Sayfası:** Çalışmanın başlığı, yazarı, kurumu ve tarihini taşıyan dış yüz.
2. **İçindekiler:** Raporun tüm ana ve alt başlıklarının sayfa numaralarıyla dizini.
3. **Tablolar, Şekiller ve Kısaltmalar Listesi:** Metin içindeki görsel ögelere ve kısaltmalara hızlı erişim sağlayan ön listeler.
4. **Özet:** Araştırmanın amacını, yöntemini ve temel sonuçlarını kısaca ortaya koyar; çalışmanın bütününü vurgular. Veriler ve analizler raporun orta ve son bölümlerinde yer aldığından, özet okuyucunun verilmek istenen ana mesajı hızla kavramasını sağlar.
5. **Giriş ve Problem Tanımı:** Rapor boyunca sürekli kullanılacak temel terimler burada açıklanır ve üç ana unsur netleştirilir:
   - **Amaç:** Araştırmada hangi sorulara cevap aranacağı ve hangi temaların sorgulanacağı.
   - **Önem:** Çalışmanın hangi kuramsal veya pratik sorunun çözümüne hizmet edeceği.
   - **Kapsam:** Araştırma boyunca nelerin inceleme alanına dâhil edileceği.
6. **[[ders-4#Literatür Taraması (Yazın Taraması)|Literatür Taraması]]:** Araştırmanın hangi kuramsal temeller üzerine oturtulduğunu göstermek amacıyla geçmişte yapılmış ilgili çalışmalara yer verilir.
7. **Yöntem:** Araştırmanın türü ve neden seçildiği; evren, örneklem çerçevesi ve örneklemin tanıtımı; veri toplama kaynakları ve seçim gerekçeleri bu bölümde yazılır. Ayrıca hipotezler, [[ders-2#Sınırlılık (Kısıt)|kısıtlar]], [[ders-2#Varsayım (Sayıltı)|varsayımlar]] ve hipotezleri sınayan analiz teknikleri de burada açıklanır.
8. **Bulgular:** Analiz sonucunda ulaşılan tanımsal veya yorumsal çıktılar, ilgili tablo ve grafiklerle birlikte sunulup açıklanır.
9. **Sonuçlar, Öneriler, Tartışma ve Değerlendirme:** Elde edilen bulgular araştırma problemi ve sınanan hipotezler ışığında değerlendirilir; bulgulara dayanan somut öneriler geliştirilir. Toplanan veriler veya yapılan analizler araştırmanın amacına ulaşmaya yetmediyse ya da başlangıçtaki beklentiyi desteklemediyse bu durum burada **açıkça** belirtilir.
10. **Dipnotlar:** Yararlanılan kaynaklara ilişkin not düşmek, okuyucuyu çalışmanın başka bir bölümüne yönlendirmek veya ana akışı bozmadan belirli bir konuda daha kapsamlı açıklama vermek amacıyla kullanılır.
11. **Kaynakça:** Çalışmada yararlanılan tüm kaynakların seçilen yazım kurallarına göre listelendiği bölümdür. En yaygın kaynak gösterim stili **APA** olmakla birlikte, disipline ve dergiye göre **Chicago, Harvard, MLA** ve **Turabian** gibi farklı stiller de kullanılır.
12. **Ekler:** Raporun ana okuma akışını bozacak hacimdeki destekleyici dokümanlar bu kısımda verilir: anket formu, ek tablo ve şekiller, yöntemin ayrıntılı açıklaması, model detayları, matematiksel formüller ve ispatlar ile bilgisayar programlarından alınan ayrıntılı analiz çıktıları.
13. **İndeks:** Özellikle kitaplarda ve hacimli raporlarda temel kavramların metinde geçtiği sayfaları gösteren, içindekiler benzeri alfabetik arama bölümüdür.

### Metin İçi Atıf Gösterim Biçimleri

Bilimsel raporlarda başka kaynaklardan alınan her bilgi metin içinde standart bir gösterimle belirtilir. Seçilen stile göre üç yaygın metin içi atıf biçimi öne çıkar:

- **Sayısal (Köşeli Parantez) Gösterim (ör. IEEE):** *"...madende çalışan işçilerin rahatsızlıkları görülmüştür `[3]`."*
- **Yazar ve Yıl Gösterimi (ör. APA, Harvard):** *"...madende çalışan işçilerin rahatsızlıkları görülmüştür `(Soyisim, 2015)`."*
- **Üst Simge / Dipnot Numarası Gösterimi (ör. Chicago, Vancouver):** *"...madende çalışan işçilerin rahatsızlıkları görülmüştür`¹`."*
