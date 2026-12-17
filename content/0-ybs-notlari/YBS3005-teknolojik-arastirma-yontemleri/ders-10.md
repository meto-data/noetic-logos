---
ders: Bilişimde Teknolojik Araştırma Yöntemleri
tarih: 2026-12-08
bolum: Yönetim Bilişim Sistemleri (YBS)
konu:
title: 10- Nicel Veri Analizinin Temelleri
created: 2026-12-08
draft: false
---

Veri toplanıp ölçme aracının geçerliliği ile güvenirliği doğrulandıktan sonra, [[ders-7#Veri işlemleri döngüsü|veri işlemleri döngüsünde]] sayıları anlamlı bilgiye dönüştürme aşamasına geçilir. **[[Nicel Veri Analizi]]** iki temel omurga üzerine oturur: Önce eldeki veriyi tanımak ve özetlemek (**[[Tanımlayıcı İstatistikler]]**), ardından örneklemden hareketle gruplar arası farkları veya değişkenler arası ilişkileri evrene genellemek (**[[Çıkarımsal İstatistikler]]**). Bu iki adımın öncesinde ise analizin sağlığını belirleyen zorunlu bir **veri hazırlama** süzgeci yer alır.

```mermaid
flowchart TD
    A["Toplanmış Ham Veri"] --> B["1. Veri Hazırlama<br/>(Kodlama, Ters Çevirme, Kayıp Veri, Temizlik)"]
    B --> C["2. Tanımlayıcı İstatistikler<br/>(Veriyi Tanıma ve Özetleme)"]
    C --> D["3. Ölçek ve Varsayım Kontrolü<br/>(Normallik ve Varyans Homojenliği)"]
    D --> E{"Parametrik Varsayımlar<br/>Sağlanıyor mu?"}
    E -->|"Evet"| F["Parametrik Testler<br/>(t-testi, ANOVA, Pearson, Regresyon)"]
    E -->|"Hayır / Sıralı Veri"| G["Parametrik Olmayan Testler<br/>(Mann-Whitney U, Kruskal-Wallis, Spearman)"]
    F & G --> H["p Değeri + Etki Büyüklüğü<br/>ve Bilimsel Raporlama"]
```

## 1. Veri Hazırlama: Analiz Öncesi Zorunlu Süzgeç

Veriye göz atmadan doğrudan istatistik paket programında test çalıştırmak, nicel araştırmalarda en pahalıya mal olan hatadır. Veri hazırlama toplam analiz süresinin yarısından fazlasını alır ve atlandığında tüm bulguları geçersiz kılar:

- **Kodlama ve Giriş Kontrolü:** Her değişkene açık bir ad, veri türü ve etiket atanır (örneğin `1 = Kadın`, `2 = Erkek`). Ardından aralık dışı hatalı girişler (5'li ölçekte yanlışlıkla girilmiş `7` puanı gibi) taranıp düzeltilir.
- **[[Ters Kodlama]] (Reverse Coding):** Ankette olumsuz ifade edilmiş kontrol maddelerinin puanları, diğer maddelerle aynı yöne bakması için analiz öncesinde tersine çevrilir (örneğin 5'li ölçekte `1` değeri `5`'e, `2` değeri `4`'e dönüştürülür). Ters maddeler çevrilmeden yapılan güvenirlik ve ortalama hesapları sonucu yapay olarak bozar.
- **[[Kayıp Veri]] (Missing Data) İncelemesi:** Eksik gözlemlerin **rastgele** mi yoksa **sistematik** mi olduğu ayırt edilir. Az sayıda ve rastgele dağılmış eksikliklerde ilgili gözlem çıkarılabilir veya ölçek düzeyine uygun merkezî eğilim ölçüsüyle doldurulabilir (bkz. [[ders-7#Veri düzenleme: dönüştürme, birleştirme ve kayıp veriler|kayıp veri yönetimi]]). Eksiklik belirli bir soruda yığılıyorsa o soru sorunludur ve bulgular ihtiyatla yorumlanır.
- **Uç Değer (Outlier) Kontrolü:** Aşırı değerler refleksle silinmez; önce bir veri giriş hatası mı yoksa gerçek ama sıra dışı bir kullanıcı davranışı mı olduğuna bakılır.
- **Dikkatsiz Yanıtlayıcıların Ayıklanması:** Tüm maddelere aynı puanı verenler, ters kodlanmış maddede tutarsız yanıt üretenler ve anketi okunması imkânsız derecede kısa sürede bitirenler veri setinden elenir.
- **Yapı Puanı Oluşturma:** Aynı boyutu ölçen maddelerin ortalaması alınarak o kuramsal yapıya ait tekil bir bileşik puan oluşturulur.

## 2. Ölçek Düzeyleri ve Analiz Seçimi

İstatistik yazılımları yanlış ölçek düzeyindeki veriye de teknik olarak işlem uygulayabilir; ancak ortaya çıkan sayı bilimsel olarak anlamsızdır. Hangi analizin meşru olduğunu [[ders-5#Ölçme Kuramı ve Sembolik Atama (Measurement Theory)|ölçek düzeyi]] tayin eder:

- **[[ders-5#Nominal Ölçek (Nominal Scale)|Sınıflama (Nominal)]]:** Sıra yoktur (bölüm, cinsiyet, işletim sistemi). Frekans, mod ve ki-kare kullanılır.
- **[[ders-5#Ordinal Ölçek (Ordinal Scale)|Sıralama (Ordinal)]]:** Sıra vardır ama aralıklar eşit değildir (eğitim düzeyi, memnuniyet sırası). Medyan ve parametrik olmayan testler kullanılır.
- **[[ders-5#İnterval Ölçek (Interval Scale)|Aralık (Interval)]]:** Aralıklar eşittir fakat mutlak sıfır yoktur (Santigrat sıcaklık, ölçek ortalamaları). Ortalama, standart sapma ve t-testi gibi parametrik işlemler açılır.
- **[[ders-5#Rasyo Ölçek (Ratio Scale)|Oran (Ratio)]]:** Mutlak sıfır vardır (süre, sayı, gelir). Tüm matematiksel ve istatistiksel analizler mümkündür.

**Likert Ölçeklerinin Pratik Konumu:** Tek bir [[ders-5#Likert Tipi Ölçek|Likert]] sorusu kuramsal olarak sıralı (ordinal) veri üretir. Buna karşın bir yapıyı ölçen çok sayıda maddenin ortalaması alındığında oluşan yapı puanları, sosyal bilimlerdeki yaygın kabulle aralık düzeyi sayılır ve parametrik testlerle incelenir.

**Parametrik Varsayımlar:** Parametrik bir testin geçerli olması için (1) verinin [[ders-6#Normal Dağılım ve Merkezî Limit Dinamiği|normal dağılıma]] uyması, (2) karşılaştırılan grupların varyanslarının benzer olması (**varyans homojenliği**, yazılımlarda **Levene testi** ile kontrol edilir) ve (3) verinin aralık veya oran düzeyinde olması gerekir. Bu koşullar sağlanmadığında parametrik olmayan (*non-parametrik*) karşılıklara geçilir.

## 3. Tanımlayıcı İstatistikler: Veriyi Tanımak

Çıkarımsal testlere geçmeden önce verinin biçimini ve yayılımını görmek şarttır. Her nicel bilimsel çalışmada katılımcı sayısı ($N$), ortalama, standart sapma, minimum ve maksimum değerlerini içeren bir **tanımlayıcı istatistik tablosu** bulunur.

- **Merkezî Eğilim Ölçüleri (Ortalama, Medyan, Mod):** Aritmetik ortalama verinin ağırlık merkezini verir ama uç değerlerden hızla etkilenir. Çarpık dağılımlarda **medyan** (ortanca) çok daha sağlıklı bir özet sunar.
- **Yayılım Ölçüleri (Ranj, Varyans, Standart Sapma, Çeyrekler Arası Aralık):** **Standart sapma**, gözlemlerin ortalama etrafında ne kadar dağıldığını gösterir. Aynı ortalamaya sahip iki sınıfın biri çok homojen, diğeri uçlara savrulmuş olabilir; bu yüzden ortalama tek başına yetersizdir. Farklı ölçek veya birimlerdeki değişkenlikleri kıyaslamak için ise standart sapmanın ortalamaya oranı olan **değişim katsayısı** (*CV*) kullanılır (`%30` altı genellikle homojen kabul edilir).
- **Dağılım Biçimi (Çarpıklık, Basıklık, Histogram):** Çarpıklık (*skewness*) ve basıklık (*kurtosis*) değerleri normal dağılımdan sapmayı gösterir; pratikte genellikle $\pm 1$ veya $\pm 2$ aralığı kabul edilebilir sınır sayılır. Dağılımı görmenin en hızlı yolu ise frekans dağılımı ve **histogram** incelemektir.

**Somut Vaka (Ortalama ve Medyan Ayrımı):** Bir kullanılabilirlik testinde 10 katılımcının çoğu görevi `15` dakika civarında tamamlarken, tek bir katılımcının `22` dakikada bitirmesi ortalamayı `16,0` dakikaya çeker; medyan ise `15,0` dakikada kalır. Ortalamanın medyandan büyük olması dağılımın **sağa çarpık** olduğunu haber verir. Yalnızca ortalamayı raporlamak iki gerçeği birden gizler: Katılımcıların çoğunun aslında 15 dakikada bitirdiğini ve tasarım açısından en kritik bulgu olan aşırı zorlanan bir kullanıcının varlığını.

## 4. Hipotez Testinin Mantığı, p Değeri ve Hata Türleri

Çıkarımsal istatistiğin tamamı tek bir temel soruya dayanır: *"Eğer [[ders-4#Hipotez İnşa Kuralları|sıfır hipotezi]] ($H_0$, yani fark/ilişki olmadığı savı) doğru olsaydı, elimdeki veriyi veya daha uç bir sonucu gözleme olasılığım ne olurdu?"*

- **Anlamlılık Düzeyi ($\alpha$):** Genellikle `0,05` seçilir; gerçekte doğru olan $H_0$'ı yanlışlıkla reddetme konusunda göze alınan azami hata payıdır.
- **$p$ Değeri ve Karar Kuralı:** $H_0$ doğru varsayıldığında eldeki kadar uç bir sonucu görme olasılığıdır. $p < 0,05$ ise $H_0$ **reddedilir** (istatistiksel olarak anlamlı fark/ilişki vardır); $p \ge 0,05$ ise $H_0$ **reddedilemez**.
- **Hata Türleri ve İstatistiksel Güç:** Doğru bir $H_0$'ı reddetmek **[[I. Tip Hata]]** (yanlış alarm), yanlış bir $H_0$'ı reddedememek ise **[[II. Tip Hata]]** (gerçek etkiyi kaçırmak) olarak adlandırılır. Gerçekte var olan bir etkiyi yakalayabilme olasılığına **istatistiksel güç** denir ve örneklem büyüdükçe artar.

```mermaid
flowchart LR
    G["Evrendeki Gerçek Durum"] --> D1["H0 Doğru (Fark Yok)"]
    G --> D2["H0 Yanlış (Fark Var)"]

    D1 -->|"H0 Reddedilirse"| H1["I. Tip Hata (Yanlış Alarm)"]
    D1 -->|"H0 Reddedilmezse"| K1["Doğru Karar"]

    D2 -->|"H0 Reddedilirse"| K2["Doğru Karar (İstatistiksel Güç)"]
    D2 -->|"H0 Reddedilmezse"| H2["II. Tip Hata (Etkiyi Kaçırma)"]
```

### p Değerinde En Sık Yapılan Yorum Hataları

| Yanlış Yorum | Doğru Yorum |
| :--- | :--- |
| $p$, sıfır hipotezinin ($H_0$) doğru olma olasılığıdır. | $p$, $H_0$ doğruyken eldeki veriyi görme olasılığıdır. |
| $p < 0,05$ araştırma hipotezini kesin olarak kanıtlar. | $p < 0,05$, yalnızca $H_0$'ı reddetmek için yeterli kanıt sunar. |
| $p \ge 0,05$ gruplar arasında fark olmadığını gösterir. | $p \ge 0,05$, farkı gösterecek yeterli kanıt bulunamadığını gösterir (*kanıt yokluğu, yokluk kanıtı değildir*). |
| Küçük $p$ değeri büyük bir etki anlamına gelir. | $p$ değeri etkinin büyüklüğünü değil, rastlantısallık olasılığını gösterir. |
| $p = 0,049$ ile $p = 0,051$ bambaşka sonuçlardır. | İkisi de benzer kanıt düzeyi sunar; `0,05` eşiği uzlaşımsaldır. |

### İstatistiksel Anlamlılık ve Pratik Anlamlılık (Etki Büyüklüğü)

İstatistiksel anlamlılık ile pratik anlamlılık aynı şey değildir. Örneklem çok büyüdüğünde (örneğin `1.000` katılımcı), günlük hayatta hiçbir anlam ifade etmeyen `0,2` dakikalık bir süre farkı bile $p < 0,05$ çıkabilir. Bu nedenle $p$ değeri, farkın örneklem büyüklüğünden bağımsız pratik şiddetini ölçen **[[Etki Büyüklüğü]]** ile birlikte raporlanır.

Ortalamalar karşılaştırmasında en yaygın etki büyüklüğü ölçüsü **Cohen $d$** katsayısıdır: `0,20` **küçük**, `0,50` **orta**, `0,80` ve üzeri **büyük etki** anlamına gelir. Örneğin iki web arayüzünün kıyaslandığı bir kullanılabilirlik deneyinde yeni tasarımın görev süresini `20,5` dakikadan `16,0` dakikaya indirmesi hem istatistiksel olarak anlamlı ($p < 0,05$) hem de yüksek etki büyüklüğüne ($d = 1,36$) sahipse, yeni arayüze geçiş için güçlü bir kanıt oluşur. APA standardında bir karşılaştırma sonucu raporlanırken yalnızca $p$ değeri değil; grupların **ortalamaları**, **standart sapmaları**, **test istatistiği**, **serbestlik derecesi**, **$p$ değeri** ve **etki büyüklüğü** birlikte sunulur.

## 5. Araştırma Sorusuna Göre Test Seçimi ve Yazılım Araçları

[[ders-7#Veri analizi yöntemlerine genel bakış|Veri analizinde]] kullanılacak test, araştırma sorusunun niteliğine ve değişken türlerine göre seçilir:

| Araştırma Sorusu | Değişken Yapısı | Parametrik Test | Parametrik Olmayan Karşılık |
| :--- | :--- | :--- | :--- |
| İki bağımsız grup farklı mı? | 1 kategorik (2 grup) + 1 sürekli | **Bağımsız örneklem t-testi** | **Mann-Whitney U** |
| Aynı grup zamanla değişti mi? | Aynı gruptan tekrarlı iki ölçüm | **Eşleştirilmiş t-testi** | **Wilcoxon** |
| Üç veya daha fazla grup farklı mı? | 1 kategorik (3+ grup) + 1 sürekli | **Tek yönlü ANOVA** | **Kruskal-Wallis** |
| İki sürekli değişken ilişkili mi? | 2 sürekli değişken | **Pearson korelasyonu** | **Spearman korelasyonu** |
| Bir sonucu birden çok faktör nasıl açıklıyor? | 1 sürekli bağımlı + çoklu bağımsız | **Çoklu regresyon** | Standart tekil karşılığı yok |
| İki kategorik değişken ilişkili mi? | 2 kategorik değişken | Parametrik test uygulanmaz | **Ki-kare bağımsızlık testi** |

### Analiz Yazılımları: SPSS, R ve Python

- **[[SPSS]]:** Menü tabanlı yapısı sayesinde öğrenmesi kolaydır ve sosyal bilimlerde standart araç olarak yaygın biçimde kullanılır.
- **[[R]] ve [[Python]]:** Ücretsiz, esnek ve kod/betik (*script*) tabanlı ortamlardır. Öğrenme eğrileri SPSS'e kıyasla daha diktir; gelgelelim her analiz adımının kodla kayıt altına alınabilmesi sayesinde bilimsel [[ders-1#Bilim ve Bilimsel Araştırma|tekrarlanabilirlik]] (*reproducibility*) açısından modern araştırmalarda giderek daha fazla tercih edilmektedir.

