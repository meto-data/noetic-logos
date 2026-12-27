---
title: "Hukukun Temel Kavramları - 11. Ders"
ders: "YBS1001"
konu: "Tüzel Kişiliğin Sona Ermesi (İnfisah, Fesih, Tasfiye) ve Borçlar Hukukuna Giriş (Borç İlişkisi, Edim, İfa, Borcun Kaynakları)"
created: "2026-12-24"
draft: false
---
Bu son ders, özel hukukun iki ana parçasını birbirine bağlar. İlk bölümde geçen oturumda [[hukuk-10#Tüzel Kişiler|kuruluş sistemlerini gördüğümüz]] tüzel kişilerin ehliyet anları hatırlatılıp hukuk dünyasından nasıl ayrıldıkları (**infisah**, **fesih** ve **tasfiye**) incelenir. İkinci bölümde ise Medeni Hukuktan [[hukuk-4#2.2. Borçlar Hukuku|Borçlar Hukukuna]] geçilerek **borç ilişkisi**, unsurları (**alacaklı, borçlu, edim**), **ifa**, **sözleşme özgürlüğü** ve borç doğuran üç temel kaynak (**sözleşme, haksız fiil, sebepsiz zenginleşme**) ele alınır.

```mermaid
flowchart TD
    A["Tüzel Kişilik Yaşam Döngüsü"] --> B["Kuruluş: Belgelerin Teslimi veya Tescil"]
    B --> C["Hak Ehliyeti Kazanılır"]
    C --> D["Organlar Oluşur: Fiil Ehliyeti Kazanılır"]
    D --> E{"Sona Erme Biçimi"}
    E --> F["İnfisah: Kendiliğinden Dağılma"]
    E --> G["Fesih: Organ veya Mahkeme Kararıyla Dağıtma"]
    F --> H["Tasfiye: Tüzükte Yazana, Yoksa Yakın Kamu Kuruluşuna"]
    G --> I["Organ Feshinde Tüzük Geçerli<br/>Mahkeme Feshinde Doğrudan Kamu Kuruluşuna"]
```

## Tüzel Kişilerde Ehliyet ve Sona Erme

Gerçek kişiler [[hukuk-8#Kişiliğin Başlangıcı: Sağ ve Tam Doğum|sağ ve tam doğumla]] hak ehliyetini kazanır. Tüzel kişide ise doğma değil, kurulma vardır. Örneğin bir dernek kurucularının belgeleri valiliğe teslim etmesiyle, kimseden izin ya da onay beklemeden o anda kurulur ve **[[Hak Ehliyeti|hak ehliyetini]]** kazanır. Bu andan itibaren haklara ve borçlara sahip olabilir ama bunları tek başına kullanamaz.

Gerçek kişinin haklarını kullanabilmesi için iradesini ortaya koyan aklı ve organları gerekir. Tüzel kişinin hareket edebilen "beyni, kolu ve bacağı" ise kanuna göre oluşturduğu **organlarıdır** (genel kurul, yönetim kurulu gibi). Tüzel kişi **[[Fiil Ehliyeti|fiil ehliyetini]]** ancak bu organlar oluştuğunda kazanır.

### Sona Erme Yolları: İnfisah ve Fesih

Gerçek kişilik [[hukuk-8#Kişiliğin Sona Ermesi: Ölüm, Ölüm Karinesi ve Gaiplik|ölüm, ölüm karinesi ve gaiplikle]] biter. Tüzel kişilik ise iki yolla sona erer: **[[İnfisah]]** (dağılma) ve **[[Fesih]]** (dağıtma). Temel ayrım, sona ermede dışarıdan bir karar ya da müdahale bulunup bulunmamasıdır.

#### 1. İnfisah (Kendiliğinden Dağılma)

Herhangi bir organın ya da mahkemenin kararına gerek kalmadan, kanundaki sebeplerden biri gerçekleştiğinde tüzel kişiliğin **kendiliğinden sona ermesidir**. Derste sayılan başlıca infisah sebepleri şunlardır:

- **İlk genel kurulu yapamamak:** Dernek kurulduktan sonra kurucular üye toplayıp **6 ay içinde** ilk genel kurulu (üyelerin kendilerini temsil ettiği ana organı) oluşturmalıdır. Bu organ kurulamazsa tüzel kişilik kendiliğinden dağılır.
- **Genel kurulu toplayamamak veya iki genel kurulu üst üste yapamamak:** Genel kurul toplantısının başlayabilmesi için gereken en az üye sayısına **[[Toplantı Yeter Sayısı|toplantı yeter sayısı]]**, toplantı başladıktan sonra geçerli karar çıkması için gereken oy sayısına **[[Karar Yeter Sayısı|karar yeter sayısı]]** denir. İlk toplantıda yeter sayı sağlanamazsa ikinci toplantıda daha düşük bir sayı (örneğin salt çoğunluk) aranabilir. Yeter sayı toplanamadığı için genel kurulun yapılamaması veya iki olağan genel kurulun üst üste toplanamaması infisah sebebidir.
  - **[[Salt Çoğunluk]] hesabı:** Uygulamada sıkça "yarıdan bir fazla" diye söylense de tek ve çift üye sayısında hesaplama dikkat ister. 50 üyeli bir kurulda yarısı 25 olduğundan salt çoğunluk **26** kişidir. 101 üyeli bir kurulda ise yarısı 50,5 çıktığı için yarıdan az olmayacak en küçük tam sayı olan **51** kişi salt çoğunluğu oluşturur.
- **Amacın gerçekleşmesi:** Tüzel kişi kuruluş amacını tamamladığında varlık sebebi biter. Örneğin bir cami inşaatını yapmak için kurulan vakıf camiyi tamamlayıp bitirdiğinde kendiliğinden dağılır.
- **Amacın gerçekleşmesinin imkânsız hâle gelmesi:** Örneğin mal topluluğu niteliğindeki bir vakfın faaliyetini sürdürecek maddi gücünün tamamen tükenmesi.
- **Acze düşme (borç ödemede aciz):** Tüzel kişinin **aktiflerinin pasiflerini karşılayamaması** durumudur. İflasa benzeyen bu mali çöküşte tüzel kişilik kendiliğinden sona erer.

#### 2. Fesih (Dağıtma)

Tüzel kişiliğin kendiliğinden değil, bir **müdahaleyle** sona erdirilmesidir. İki biçimde ortaya çıkar:

- **Yetkili organ kararıyla fesih:** İnfisah sebeplerinden biri doğmasa bile yetkili organ (genellikle genel kurul) toplanıp tüzel kişiliği kapatma kararı alabilir.
- **Mahkeme kararıyla fesih:** Tüzel kişinin amacı ya da eylemleri **Anayasaya, hukuka, emredici kurallara veya ahlaka aykırı** bulunursa mahkeme kapatma kararı verir.
  - **Örnek dava (Eğitim-Sen):** Eğitim-Sen tüzüğüne *"Her kişi kendi ana dilinde eğitim görme hakkına sahiptir ve bu sendika bunun için çalışır"* hükmünü ekler. Cumhuriyetin temel niteliklerine ve Anayasaya aykırılık gerekçesiyle dava açılır. Sendikalara tanınan düzeltme süresi içinde olağanüstü genel kurul toplanıp bu madde tüzükten çıkarıldığı için sendika kapanmaz. Madde kaldırılmasaydı mahkeme fesih (dağıtma) kararı verecekti.

### Sona Ermenin Mali Sonucu: Miras Değil, Tasfiye

**Miras bırakma ve yasal mirasçı olma yalnızca gerçek kişilere özgüdür.** Bir tüzel kişi ölmediği için geride miras bırakmaz; kendiliğinden de kimseye mirasçı olamaz. Tek istisna **[[Vasiyetname|vasiyetnameyle]]** atanmış mirasçılıktır. Örneğin bir gerçek kişi vasiyetnamesinde bütün mal varlığını Mehmetçik Vakfına bırakabilir. (Gerçek kişinin yasal mirasçısı ve vasiyetnamesi yoksa miras devlete kalır.)

Tüzel kişi sona erdiğinde mal varlığı **[[Tasfiye|tasfiyeye]]** girer. Tasfiye sonunda kalan mal varlığının kime geçeceği, sona erme biçimine göre değişir:

- **Genel kural (infisah veya organ kararıyla fesih):** Tüzükte aksi belirtilmemişse kalan mal varlığı **en yakın amaca sahip kamu kuruluşuna** geçer (derste vakıflar için Vakıflar Genel Müdürlüğü, dernekler için İçişleri Bakanlığı örnekleri anılmıştır). Tüzel kişi tüzüğünde aksini yazıp mal varlığını amacına yakın başka bir dernek veya vakfa bırakabilir.
- **Kritik istisna (mahkeme kararıyla fesih):** Tüzel kişi hukuka veya ahlaka aykırılık nedeniyle **mahkeme kararıyla kapatılmışsa** tüzükteki belirlemeye bakılmaz; tüm mal varlığı doğrudan ilgili kamu kuruluşuna aktarılır. (Derste Bilgi Üniversitesi örneği üzerinden vakıf üniversitelerinin kamu tüzel kişisi statüsünde bulunduğu da hatırlatılmıştır.)

| Ölçüt                     | İnfisah (Dağılma)                                                                                                                | Fesih (Dağıtma)                                                                                          |
| :------------------------ | :------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------- |
| **Sona erme mekanizması** | Kanuni sebebin doğmasıyla **kendiliğinden**                                                                                      | **Yetkili organ** veya **mahkeme kararıyla**                                                             |
| **Başlıca sebepler**      | İlk genel kurulun 6 ayda yapılmaması, iki genel kurulun üst üste toplanamaması, amacın gerçekleşmesi/imkânsızlaşması, acze düşme | Genel kurulun kapatma kararı; amaç veya eylemin Anayasaya, hukuka, emredici kurallara, ahlaka aykırılığı |
| **Tasfiye mal varlığı**   | Tüzükte gösterilene; yoksa en yakın amaçlı kamu kuruluşuna                                                                       | Organ kararında tüzüğe bakılır; **mahkeme feshinde doğrudan kamu kuruluşuna** geçer                      |

Kısacası infisahta tüzel kişi kendi şartları yüzünden kendiliğinden dağılır, fesihte ise bir organ ya da mahkeme iradesiyle dağıtılır.

---

## Borçlar Hukukuna Giriş: Borç İlişkisi, Edim ve İfa

**[[Borç İlişkisi]]**, Medeni Hukukun değil, 6098 sayılı Türk Borçlar Kanununun düzenlediği bir özel hukuk ilişkisidir. Taraflar arasında doğan **alacak hakkı** yalnızca borçluya karşı ileri sürülebildiği için **[[Nispi Hak|nispi]]** nitelik taşır (bkz. [[hukuk-3#3. Özel Hakların Sınıflandırılması|3. ders]]). Tıpkı [[hukuk-7#3. Nısbi Butlan ("Sonradan İptal Edilebilir İşlem")|nispi butlanın]] yalnız işlem tarafları arasında ileri sürülebilmesi gibi borç ilişkisi de mutlak değil, nispi bir bağ kurar.

### Borç İlişkisinin Üç Unsuru

Her borç ilişkisi üç temel unsurdan oluşur:

1. **[[Alacaklı]]:** Borç ilişkisinin **aktif tarafıdır**. Borcun konusunu (edimi) borçludan talep etme yetkisine sahiptir.
2. **[[Borçlu]]:** Borç ilişkisinin **pasif tarafıdır**. Borç ilişkisinden doğan edimi yerine getirmekle (**ifa ile**) yükümlüdür.
3. **[[Edim]]:** Borç ilişkisinin konusunu oluşturan **davranış modelidir**.

### Edimin Türleri ve İfa

Borçlunun sergilemesi gereken davranış (edim) üç biçimde görülür:

- **Verme edimi:** Bir miktar parayı ödemek veya bir malı teslim etmektir. İşverenin işçiye ücret ödemesi ya da kiracının kira bedelini ödemesi verme edimidir.
- **Yapma edimi:** Belirli bir işi veya hizmeti yerine getirmektir. İş ilişkisinde işçinin (ister beyaz yakalı ister mavi yakalı olsun) iş görmesi yapma edimine örnektir.
- **Yapmama edimi:** Belirli bir davranıştan kaçınmak veya müdahale etmemektir. Derste kira ilişkisinde ev sahibinin kiracının evi kullanmasına karışmaması bu başlık altında örneklendirilmiştir. **Ek örnek:** İşten ayrılan bir çalışanın sözleşme gereği iki yıl boyunca rakip firmada çalışmaması veya bir taşınmaz sahibinin komşusunun manzarasını kapatacak duvar örmeme taahhüdü yapmama edimidir.

İş ve kira ilişkileri **karşılıklı borç** doğurur. İş ilişkisinde işçi iş görürken borçlu, ücret isterken alacaklıdır; işveren de ücret öderken borçlu, iş görmeyi talep ederken alacaklıdır.

Edimin gereği gibi yerine getirilmesini sağlayan davranışa **[[İfa]]** denir. Borçlu borçlandığı parayı ödediğinde ya da işi yaptığında edimi ifa etmiş olur. **Edimin ifasıyla borç ilişkisi sona erer.**

### Sözleşme Özgürlüğü ve Eksik Borç

Borçlar Kanunu satım, kira, ödünç, hizmet, evde hizmet ve pazarlamacılık gibi birçok sözleşmeyi düzenler. Ancak **borç ilişkileri kanunda sayılanlarla sınırlı değildir**. Anayasal **[[Sözleşme Özgürlüğü|sözleşme özgürlüğü]]** gereği taraflar, **emredici kurallara ve ahlaka aykırı olmamak şartıyla** kanunda adı geçmeyen **atipik (isimsiz) sözleşmeler** de yapabilir. Starbucks, McDonald's ve Burger King gibi zincirlerin kullandığı **franchise sözleşmeleri** ile **kredi kartı sözleşmeleri** Borçlar Kanununda sayılmasa da geçerlidir ve borçlar hukuku kurallarına tabidir.

Bu özgürlük sınırsız değildir. Konusu emredici kurallara veya ahlaka aykırı bir anlaşma —örneğin **böbrek satma sözleşmesi**— baştan itibaren geçersizdir ([[hukuk-7#2. Mutlak Butlan / Kesin Geçersizlik ("Ölü Doğmuş İşlem")|mutlak butlan]]). Parasını ödeyen kişi mahkemeye gidip böbreğin teslimini isteyemez.

Bunun yanında borç doğsa da hukuken dava ve icra yoluyla istenemeyen borçlara **[[Eksik Borç|eksik borç]]** denir. Örneğin **kumar borcu** bir eksik borçtur; borçlu kendi isteğiyle ödediğinde bunu geri almak için dava açamaz, alacaklı da zorla tahsil davası açamaz.

---

## Borç İlişkisinin Üç Kaynağı

Bir borç ilişkisi hukuk dünyasında üç temel kaynaktan doğar: **sözleşme**, **haksız fiil** ve **sebepsiz zenginleşme**.

```mermaid
flowchart LR
    K["Borç İlişkisinin Kaynakları"] --> S["1. Sözleşme"]
    K --> H["2. Haksız Fiil"]
    K --> Z["3. Sebepsiz Zenginleşme"]

    S --> S1["Karşılıklı İcap ve Kabul<br/>İrade Sakatlığı Yoksa Geçerli"]
    H --> H1["Hukuka Aykırı Fiil + Kusur<br/>+ Zarar + İlliyet Bağı"]
    H1 --> H2["Sonuç: Tazminat Borcu"]
    Z --> Z1["Azalma + Artma + İlliyet Bağı<br/>+ Haklı Sebep Yokluğu"]
    Z1 --> Z2["Sonuç: İade Borcu<br/>Kusur Aranmaz"]
```

### 1. Sözleşme

Tek taraflı bir hukuki işlem olan [[Vasiyetname|vasiyetnameden]] farklı olarak **[[Sözleşme|sözleşmede]] mutlaka iki taraf** bulunur. Sözleşme, **iki tarafın hukuki bir sonuca yönelik, karşılıklı ve birbirine uygun irade beyanlarıyla kurulan hukuki işlemdir**.

Kuruluşu [[hukuk-8#Hukuki İşlem, İcap ve Kabul|8. derste de görülen]] **[[İcap]] (öneri)** ve **[[Kabul]]** ile gerçekleşir. Alıcı bir otomobil için 1 milyon lira teklif eder (icap), satıcı 1,5 milyon lira ister (karşı öneri); taraflar 1 milyon 200 bin lirada anlaşıp kabul beyanında bulunduğunda satım sözleşmesi kurulur. İrade zorla (tehdit) veya hileyle sakatlanmışsa sözleşme **iptal edilebilir** (nispi butlan).

### 2. Haksız Fiil

**[[Haksız Fiil]]**, **hukuka aykırı ve kusurlu bir eylem sonucu ortaya çıkan zararın**, eylemde bulunan kişi ile zarar gören arasında kurduğu borç ilişkisidir. Buradan doğan borç **[[Tazminat|tazminat borcudur]]**. Dört kurucu unsuru vardır:

1. **Hukuka aykırı fiil:** Eylemin ille aktif bir hareket olması gerekmez; yapmamak (ihmal) de haksız fiil sayılır. Alkollü araçla birine çarpmak veya hırsızlık yapmak gibi, üst kat komşusunun damlayan tesisatı tamir ettirmeyip alt komşunun tavanına sürekli zarar vermesi de haksız fiildir.
2. **Kusur:** Zarar verenin kasıtlı veya ihmalkâr davranışı gerekir.
3. **Zarar:** Maddi ya da manevi bir zarar doğmalıdır. Ölümlü bir kazada ölen kişinin ilkokuldaki çocuğunun bakım ve eğitim giderleri için hesaplanan **destekten yoksun kalma tazminatı** (maddi tazminat) ve duyulan acı için **manevi tazminat** buna örnektir.
4. **[[İlliyet Bağı]] (Nedensellik Bağı):** Hukuka aykırı fiil ile zarar arasındaki sebep-sonuç bağlantısıdır. Bu bağ koparsa sorumluluk doğmayabilir. Örneğin yayanın çukura takılıp sürücünün kusuru olmadan aracın önüne fırlaması ya da yaralının kazadan değil, hastaneye giderken ambulansın yaptığı ayrı bir kazadan ölmesi (adli tıp raporuyla belirlenir) illiyet bağını kesebilir.

### 3. Sebepsiz Zenginleşme

**[[Sebepsiz Zenginleşme]]**, **başka bir kişinin mal varlığı aleyhine, geçerli bir sebebe dayanmadan meydana gelen zenginleşmedir**. Zenginleşen taraf, karşı tarafa **iade borcu** altındadır.

Kavramın adı *"haksız"* değil **"sebepsiz"** zenginleşmedir. Bu nedenle **kusur aranmaz**, ortada hukuka aykırı bir fiil bulunması da şart değildir. Geçerli bir sebebin yokluğu yeterlidir. Dört kurucu unsuru vardır:

1. Bir tarafın mal varlığında **azalma** olması.
2. Diğer tarafın mal varlığında **artma** olması.
3. Artma ile azalma arasında **illiyet bağı** bulunması.
4. Artmanın **haklı (geçerli) bir sebebe dayanmaması**.

**Dersteki örnekler:**
- Bir rakam hatasıyla tanımadığın birinin IBAN'ına yanlışlıkla para gönderilmesi. Hesap sahibinin hiçbir kusuru olmasa bile geçerli sebep bulunmadığından parayı iade etmesi gerekir.
- Başkasının düşürdüğü bir malı bulup geri vermeme.
- **Avans alıp işi bırakan işçi:** Devlet memurlarında maaş peşin ödenirken özel sektörde ücret iş görüldükten sonra hak edilir. İşçi avans olarak ücreti önden alıp ertesi gün işe gelmezse, hak etmediği bir kazanç elde ettiği için **sebepsiz zenginleşme** doğar ve parayı iade etmek zorundadır. (Bu olayın ceza hukuku yönünden "güveni kötüye kullanma" suçu oluşturup oluşturmaması ayrı bir alandır.)

Tek bir olayda birden fazla borç kaynağı yan yana gelebilir. İşçinin aldığı avansı geri vermemesi **sebepsiz zenginleşme** doğururken, ihbar süresine uymadan iş yerini aniden terk edip işvereni yeni eleman bulamadığı için zarara uğratması derste ayrıca **tazminat** doğuran bir haksız fiil boyutu olarak açıklanmıştır.

| Ölçüt | Sözleşme | Haksız Fiil | Sebepsiz Zenginleşme |
| :--- | :--- | :--- | :--- |
| **Temel dayanak** | Karşılıklı uygun irade beyanı (icap + kabul) | Hukuka aykırı eylem ve zarar | Geçerli sebep olmadan mal varlığı kayması |
| **Kusur şartı** | Aranmaz (irade uyuşması esas) | **Aranır** | **Aranmaz** |
| **Hukuka aykırılık** | Aranmaz (hukuka uygun işlem) | **Aranır** | **Aranmaz** |
| **Doğan temel borç** | Sözleşmede kararlaştırılan edim | Maddi / manevi **tazminat borcu** | Zenginleşmenin **iadesi borcu** |

