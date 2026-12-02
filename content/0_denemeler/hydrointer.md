---
title: Hydrointer B2B Portalı · Kapsamlı Savunma, Mimari ve Sistem El Kitabı
aliases:
  - Hydrointer Master El Kitabı
  - Hydrointer Savunma Rehberi
tags:
  - hydrointer
  - b2b-portal
  - ybs-proje
  - postgresql
  - nextjs
  - savunma-rehberi
updated: 2026-12-02
database: Supabase PostgreSQL 17.12 (eu-central-1)
tables: 32
columns: 284
foreign_keys: 40
created: 2026-12-02
---
# Hydrointer B2B Doğrudan Sipariş Portalı: Kapsamlı Savunma ve Sistem El Kitabı

> [!abstract] Bu Dokümanın Amacı
> Bu rehber, **Hydrointer B2B Doğrudan Sipariş Portalı** projesinin iş probleminden canlı **Supabase PostgreSQL 17.12** veri tabanındaki **32 tablo / 284 sütun / 40 yabancı anahtara**, ön yüz ve arka uç mimarisinden **tüm durum makinelerine**, **21 güvenlik bulgusundan** **16 slaytlık sunum + 20 dakikalık konuşma metni + 4 sayfalık rapor** içeriğine kadar her ayrıntıyı tek kaynakta toplar. Yolda, telefonda veya Obsidian üzerinde okuyarak sunumda ekip arkadaşlarının takıldığı her soruyu anında devralmak için tasarlanmıştır.

## Hızlı İçindekiler

1. [[#1. Yönetici Özeti ve İşletme Bağlamı (Turalı Group & Hydrointer)]]
2. [[#2. Problem Teşhisi, CEO Talebi ve Ekonomik Model]]
3. [[#3. Yazılım Geliştirme Süreci, Çevik (Agile) Yaklaşım ve Yapay Zekâ Yönetişimi (%70)]]
4. [[#4. Sistem Analizi: DFD Seviye 0 ve UML Use Case (4 Aktör · 19 Senaryo)]]
5. [[#5. Teknoloji Yığını ve 4 Katmanlı Mimari ("Normal X'ten Farkı Ne?")]]
6. [[#6. Ön Yüz (Frontend) Mimarisi, 40 Sayfa ve UX Kararları]]
7. [[#7. Arka Uç (Backend) Mimarisi, 35+ API Ucu, Fiyat/Kur ve Proforma PDF Motorları]]
8. [[#8. Tüm Durum Makineleri (State Machines) ve Geçiş Kuralları]]
9. [[#9. Veri Tabanı Ansiklopedisi: 32 Tablo, 284 Sütun, 40 Foreign Key]]
10. [[#10. Güvenlik Mimarisi, 21 Bulgu ve 4 Katmanlı Test Stratejisi]]
11. [[#11. Sahada Karşılaşılan Gerçek Mühendislik Sorunları ve Çözümleri]]
12. [[#12. 16 Slaytlık Sunum, 20 Dakikalık Akış, Kısayollar ve 7 Dakikalık Canlı Demo]]
13. [[#13. Gelecek Yol Haritası (Faz 2) ve İade Mimarisi]]
14. [[#14. Hoca Soru-Cevap Bankası (Açılır-Kapanır Flashcard'lar)]]

---

## 1. Yönetici Özeti ve İşletme Bağlamı (Turalı Group & Hydrointer)

### 1.1. Turalı Group ve Hydrointer Kimdir?
- **Köken:** 1970 yılında çelik çekme boru ve sanayi üretimiyle temelleri atılan köklü bir Türk sanayi grubudur (**Turalı Group**).
- **Hydrointer Markası:** Grubun hidrolik, pnömatik ve endüstriyel akışkan gücü (Fluid Power) alanındaki ihracat odaklı B2B markasıdır.
- **Küresel Ayak İzi ve Üretim Kapasitesi:**
  - **Ankara Anadolu OSB (Malıköy):** Ana üretim, CNC işleme ve lojistik merkezi. Haftada **6 gün, 24 saat (6×24)** kesintisiz üretim yapılır.
  - **Ankara Ostim:** Yurt içi kurumsal satış ofisi.
  - **Frankfurt (Almanya):** Avrupa dağıtım, lojistik ve satış ofisi.
  - **Ningbo (Çin) ve Tayvan:** Küresel tedarik, üretim ve hassas bağlantı elemanı tesisleri.
- **Turalı Group Ekosistemi (7 Şirket):** Hydrointer'ın üretim ve tedarik zincirini destekleyen 7 bağlı grup şirketi (çelik boru, hassas işleme, hidrolik sistemler, uluslararası ticaret ve lojistik) tek holding çatısı altındadır.
- **Ana Ürün Grupları:** Hidrolik hortumlar (EN 853, EN 856, SAE), endüstriyel hortumlar (buhar, kimyasal, yağ, gıda, aşınma), hortum ve boru bağlantıları/rakorlar (DIN 2353, BSP, JIC, NPT), valf grupları, pompa/motor/güç üniteleri ve silindirler, pnömatik sistemler, hortum montaj makineleri ve iş makinesi yedek parçaları.

### 1.2. Projenin Tek Cümlelik Özeti (4 Sayfalık Raporun Özü)
Hydrointer'ın dış pazaryeri bağımlılığını (yüksek komisyon ve uzun ödeme vadeleri) ortadan kaldıran; **449 ürün**, **2.090 teknik varyant**, **92 uluslararası standart**, **2.370 USD bazlı fiyat satırı**, **32 tabloluk canlı PostgreSQL veri tabanı**, **4 rollü yetkilendirme**, **TCMB canlı kur dönüşümü**, **havale dekont onaylı durum makinesi**, **otomatik Proforma PDF** ve **yönetim finans paneli** ile 7/24 çalışan, bulutta yayında (`https://hydrointer.vercel.app`) bir **v1.0 B2B Doğrudan Sipariş Portalı**dır.

> [!info] B2B Portalın Normal Perakende (B2C) E-Ticaret Sitesinden Farkı
> - **Fiyat Gizliliği:** Perakendede herkes aynı etiket fiyatını görür; B2B'de fiyatlar misafirlere kapalıdır, yalnızca onaylı kurumsal bayiler görür.
> - **Firmaya Özel İskonto:** Her bayinin anlaşmalı iskonto oranı (`Company.discountPct`) farklıdır; sistem ayrıca ürün bazlı iskonto ile kıyaslayıp bayi lehine olanı otomatik seçer.
> - **Teknik Varyant ve Standartlar:** "Kırmızı tişört M beden" yerine aynı hortumun DN16 / DN25 çapları, 200 bar çalışma basıncı, EN 853 2SN standardı ve BSP/JIC diş ölçüleri ayrı parça kodlarıyla (`partCode`) yönetilir.
> - **Resmî Evrak ve Havale Akışı:** Yüksek tutarlı toptan siparişlerde anında **Proforma Fatura PDF** üretilir, havale dekontu yüklenir ve personel doğrulamadan sevkiyata geçilmez.
> - **Toplu Sipariş (CSV):** Büyük bayiler 50 kalemlik parça listesini tek tek aramak yerine CSV/metin olarak yapıştırıp saniyeler içinde sepete aktarır.

---

## 2. Problem Teşhisi, CEO Talebi ve Ekonomik Model

### 2.1. CEO'nun Doğrudan Talebi
> [!quote] Turalı Holding CEO'su (İlk Görüşme)
> "Online ticarette başkalarının platformlarını kullanıyoruz; gecikmeler, takip, süreç ve finans kısımlarında sürekli problem yaşıyoruz. Kendi platformumuzla bunları daha hızlı ve kalıcı biçimde çözebiliriz."

### 2.2. Tespit Edilen 4 Temel İş Problemi ve Çözümleri

| # | Mevcut Durumdaki Problem | İşletmeye Maliyeti | Portalımızdaki Somut Çözüm |
|---|---|---|---|
| **1** | **Dış pazaryeri bağımlılığı (Grainger vb.)** | Kontrol firmada kalmıyor, operasyon gecikiyor, müşteri verisi pazaryerinde birikiyor. | Firmanın kendi mülkiyetinde, marka kimliğine uygun doğrudan B2B sipariş portalı. |
| **2** | **Komisyon ve nakit akışı baskısı** | Aracı platformlar **%15 ile %25** arası komisyon kesiyor, ödeme **45-60 gün** sonra hesaba geçiyor. | Aracı platform komisyonu **%0**, doğrudan havale/SWIFT ile tutar ertesi gün şirket hesabında. |
| **3** | **Dağınık operasyon ve takip** | Sipariş, fiyat teklifi, havale dekontu ve kargo bilgisi telefon, e-posta ve WhatsApp arasında kayboluyor. | Tek ekranda sipariş durum makinesi, dekont yükleme, onay akışı, kargo takibi, bildirimler ve `AuditLog`. |
| **4** | **Statik vitrin sitesi ve veri kirliliği** | Eski sitede 245 dağınık kayıt vardı, teknik filtre yoktu, 7/24 sipariş alınamıyordu. | Temizlenmiş **449 ürün / 2.090 varyant / 92 standart**, Teknik Ürün Bulucu, CSV hızlı sipariş, 7/24 B2B sepet. |

### 2.3. 10.000 $ Sipariş Senaryosu (Sözlü Ekonomik Kanıt)
- **Dış Pazaryerinden Satış:** 10.000 $ sipariş -> %20 aracı komisyonu (`-2.000 $`) -> firmaya kalan **8.000 $**, üstelik **60 gün vade** ile hesaba geçer ve müşteri verisi aracıda kalır.
- **Hydrointer B2B Portalı:** 10.000 $ sipariş -> **%0 aracı komisyonu** (yalnızca küçük banka havale masrafı olabilir) -> **10.000 $** ertesi gün doğrudan şirket hesabına geçer, müşteri verisi ve sipariş geçmişi %100 firmada kalır.
- **Yönetim Finans Paneli (`/tr/admin/finans`):** Gerçek sipariş satırlarından onaylı tahsilatı, bekleyen havaleleri, birim maliyet (`unitCostSnapshot` veya varsayılan `%62` COGS) üzerinden **brüt kâr marjını** ve pazaryeri komisyon kıyasını canlı olarak hesaplar.

### 2.4. Ana Para Birimi Neden TL Değil, USD?
- Canlı `Price` tablosundaki **2.370 fiyat satırının tamamı `USD` bazlıdır** (`currency = 'USD'`).
- Hydrointer ihracat odaklı çalışan, Çin/Tayvan tedarikli ve Avrupa dağıtımlı bir sanayi grubudur; çelik ve hidrolik hammadde maliyetleri uluslararası piyasada dolar bazlıdır.
- Fiyatlar TL tutulsa her kur oynaklığında 2.370 satırı yeniden güncellemek gerekirdi. USD bazlı tutularak tek fiyat listesinden güncel **TCMB kuruyla** hem **TRY** hem **EUR** anlık ve kayıpsız hesaplanır.
- Sipariş verildiği saniye seçilen para birimi (`Order.currency`) ve o anki kur (`Order.fxRate`) siparişe kilitlenir; ertesi gün dolar değişse bile geçmiş siparişin tutarı değişmez.

> [!tip] Hazır E-Ticaret Paketlerinden (Shopify / Ticimax / WooCommerce) Farkımız
> Hazır paketler perakende (B2C) mantığıyla çalışır; aylık lisans ve işlem komisyonu alır, B2B'ye uyarlamak için çok sayıda ücretli eklenti gerekir. Özel geliştirdiğimiz portalda firmaya özel net iskonto, 2.090 teknik varyant ile uluslararası norm eşleşmesi, ödeme onaysız kargo kilidi, ham BYTEA dekont saklama ve kâr marjı hesaplayan finans paneli dış eklentiye bağımlı olmadan tam kontrolle çalışır.

---

## 3. Yazılım Geliştirme Süreci, Çevik (Agile) Yaklaşım ve Yapay Zekâ Yönetişimi (%70)

### 3.1. Neden Şelale (Waterfall) Yerine Çevik (Agile)?
- Şelale modelinde tüm gereksinimler en başta dondurulur, kod tek seferde yazılır ve test en sona kalır.
- Bizim çalışma düzenimizde ekip içinde sürekli iletişim kurmamız, her eklenen modülde ara kalite ve güvenlik incelemesi yapmamız ve şirkete güncel durumu gösterdikçe gelebilecek yeni istekleri (ör. satış personeli rolü, finans paneli, 1020 px başlık kırılımı, canlı sepet iskontosu) hızla ekleyebilmemiz gerekiyordu. Bu yüzden küçük çalışan sürümlerle ilerleyen **Çevik (Agile)** yaklaşımı benimsedik.

### 3.2. Sürüm Evrimi (5 Aşama · 13-30 Kasım 2026)

| Sürüm | Tarih / Aşama | Neler Yapıldı? |
|---|---|---|
| **Analiz & Veri** | 13-15 Kasım | Mevcut Hydrointer sitesi ve Grainger gibi küresel B2B portalları incelendi; ürün sayfaları, PDF'ler ve görseller toplanıp **31 kategori** ve **92 doğrulanmış standart** altında temizlendi. |
| **v0.1 Pilot** | 15-18 Kasım | Veri tabanı şeması ve 4 rollü yetki kuralları çıkarılıp sıfır kurulumla hızlı doğrulama için **SQLite** üzerinde ilk çalışan pilot kuruldu. |
| **v0.5 Katalog & Çift Dil** | 19-22 Kasım | 449 ürün / 2.090 varyant kataloğu, TR/EN çift dil (`next-intl`), TCMB kur dönüşümü, sepet, havale ve Proforma PDF eklendi. |
| **v0.8 Mobil & Yönetim** | 23-25 Kasım | Mobil uyumluluk, yönetim paneli, satış personeli (`STAFF`) rolü, toplu CSV fiyat yükleme, finans paneli ve bildirimler tamamlandı. |
| **v1.0 Güvenlik & Canlı** | 26-30 Kasım | Black box ve gray box sızma testlerinde **21 bulgu** yakalanıp kapatıldı, **115 çekirdek otomatik test** doğrulandı, **Prisma ORM** sayesinde tek satır sorgu bozmadan **Supabase PostgreSQL 17.12** + **Vercel** üzerinde canlıya alındı; ana sayfa açılışı **5,9 sn -> 332 ms** hızlandırıldı. |

### 3.3. Yapay Zekâ Kullanımı ve Ekip Ortak Cevabı (%70)
> [!important] Ekipçe Anlaşılan Tek Cevap (%70)
> Kodlama ve üretim hızında yaklaşık **%70** oranında yapay zekâ desteği kullandık, ancak **kontrol baştan sona %100 bizdeydi**:
> 1. İşletme görüşmesini, problem analizini ve gereksinim belirlemeyi biz yaptık.
> 2. Veri tabanını nasıl kuracağımıza, 32 tabloya, normalizasyona ve snapshot kararlarına biz karar verdik.
> 3. Teknoloji seçiminde yapay zekâya danıştık ama önerdiği her şeye körü körüne uymadık; ihtiyacımıza göre eleyip karar verdik.
> 4. Yapay zekâya ne yapacağını adım adım biz tarif ettik, sistemin iş kurallarını ve güvenlik sınırlarını biz çizdik; üretilen her kodu otomatik testlerle ve güvenlik denetimleriyle kendimiz doğruladık.

### 3.4. Şirketle Canlıya Geçiş Durumu
- Hoca canlıya geçişi sorarsa net cevap: **"Teknik olarak v1.0 portalımız canlı bulutta çalışıyor; şirket tarafında vergi, banka sanal POS ve GİB e-Fatura entegratör sözleşmeleri için görüşmeler sürüyor."**

---

## 4. Sistem Analizi: DFD Seviye 0 ve UML Use Case (4 Aktör · 19 Senaryo)

### 4.1. Veri Akış Diyagramı (DFD Seviye 0: Bağlam Diyagramı)
DFD Seviye 0 sistemi tek bir merkezi süreç kutusu (`0. Hydrointer B2B Portalı`) olarak ele alır ve yalnızca **5 dış varlık** (4 kullanıcı rolü + TCMB Kur Servisi) ile sistem arasındaki veri giriş-çıkışını gösterir.

```mermaid
flowchart LR
    G["Misafir<br/>(Kayıtsız Ziyaretçi)"]
    B["Onaylı Bayi<br/>(CUSTOMER)"]
    S["Satış Personeli<br/>(STAFF)"]
    A["Yönetici<br/>(ADMIN)"]
    T["TCMB Kur Servisi<br/>(today.xml + er-api)"]

    P(("0.0<br/>Hydrointer<br/>B2B Portalı"))

    G -- "Arama, Teklif Talebi, Bayi Başvurusu" --> P
    P -. "Fiyatsız Katalog, 252 PDF" .-> G

    B -- "Sepet, CSV Sipariş, Havale Dekontu" --> P
    P -. "Net İskontolu Fiyat, Proforma PDF, Kargo" .-> B

    S -- "Dekont Onayı, Kargo No, Teklif Yanıtı" --> P
    P -. "Bekleyen İşlemler, Bildirimler" .-> S

    A -- "İskonto, Toplu CSV Fiyat, Rol/Ayar" --> P
    P -. "Finans & Kâr Paneli, AuditLog Raporu" .-> A

    T -- "Güncel USD / EUR / TRY Kurları" --> P
```

> [!info] Hoca Klasik Sorusu: DFD vs Use Case ve Seviye 0 vs Seviye 1 Farkı
> - **DFD ile Use Case farkı:** DFD *verinin* sistem ile dış varlıklar arasındaki gidiş gelişini gösterir. Use Case ise *hangi aktörün hangi sistem işlevini* kullanabildiğini gösterir.
> - **DFD Seviye 0 ile Seviye 1 farkı:** Seviye 0 (Bağlam) sistemi tek kara kutu olarak tutup dış sınırları özetler; Seviye 1 ise o kutunun içini alt süreçlere (1.0 Katalog, 2.0 Fiyat/Kur, 3.0 Sipariş/Ödeme, 4.0 Kimlik/Yetki, 5.0 Denetim/Bildirim) ve veri depolarına (D1-D5) böler.

### 4.2. UML Use Case Diyagramı (4 Aktör · 19 Kullanım Senaryosu)
Sunumun 7. slaytındaki UML Use Case diyagramı gerçek arka uç kod davranışıyla **%100 birebir** uyumludur:

- **Aktör 1 · Misafir (Guest):**
  - Kataloğu gezme, teknik filtre kullanma, 252 PDF teknik föy/katalog indirme (fiyatlar gizli, sepet kapalı).
  - İletişim formu gönderme, Teklif Talebi (`QuoteRequest`) gönderme ve Bayi Kayıt Başvurusu (`/tr/kayit`) gönderme -> zorunlu **`«include»`** ile **`Bildirim Üret`** çalışır.
- **Aktör 2 · Onaylı Bayi (`CUSTOMER`):**
  - Misafirden kalıtım **ALMAZ** (çünkü Bayi Kayıt Başvurusu yalnızca misafire açıktır; giriş yapmış aktif bayi `/tr/kayit` sayfasına giremez, otomatik `/hesap`'a yönlendirilir).
  - Anlaşmalı net iskontolu fiyatları görme, Teknik Ürün Bulucu, Sepetle sipariş verme, Proforma PDF indirme, Sipariş geçmişi ve tek tıkla yeniden sipariş.
  - Her siparişte iki zorunlu **`«include»`** çalışır: **(1) Kur ve Fiyat Sabitleme (Snapshot)** + **(2) Bildirim Üret**.
  - İki isteğe bağlı **`«extend»`** uzantısı vardır: **(1) CSV ile Toplu Hızlı Sipariş** + **(2) Havale Seçiminde 4 MB Dekont Yükleme**.
- **Aktör 3 · Satış Personeli (`STAFF`):**
  - 4 operasyonel yetki: **(1) Havale Dekontu Onayla/Reddet**, **(2) Sipariş Durumu İlerlet ve Kargo No Gir**, **(3) Teklif Talebi ve İletişim Mesajı Yanıtla**, **(4) Bekleyen Bayi Başvurusunu Onayla**.
  - Bu 4 işlemin **TAMAMI** zorunlu **`«include»`** ile **`AuditLog Kaydı Yaz`** çalıştırır; havale ve sipariş adımları ayrıca **`Bildirim Üret`** tetikler.
  - Fiyat, iskonto, finans paneli ve diğer personellerin bilgilerini **GÖREMEZ / DEĞİŞTİREMEZ**.
- **Aktör 4 · Yönetici (`ADMIN`):**
  - İçi boş üçgen **kalıtım oku (`Admin ──▷ Satış Personeli`)** ile Satış Personeli'nin 4 yetkisinin tamamını eksiksiz devralır.
  - Yalnızca Admin'e özel yazma yetkileri: **Firma/Ürün İskontosu (%0-50)**, **Askıya Alınan/Kaldırılan Hesabı Geri Yükleme & Personel Oluşturma**, **Tek Kullanımlık JTI Kilitli Toplu CSV Fiyat Güncelleme**, **Kur/Ayar ve İçerik Yönetimi** -> bunların tamamı da zorunlu **`AuditLog Kaydı Yaz`** çalıştırır.
  - Salt okunur izleme ekranları: **Finans & Kâr Marjı Paneli** ve **AuditLog Denetim Günlüğü** (veri değiştirmezler, bu yüzden `AuditLog` üretmezler).

> [!tip] `«include»` ile `«extend»` Farkı (Sınav/Sunum Klasiği)
> - **`«include»` (Zorunlu alt adım):** Ana işlem her çalıştığında mutlaka devreye girer. Örn: Sipariş oluşturulunca fiyat/kur dondurma (snapshot) ve bildirim üretimi şarttır; admin/personel onay yapınca `AuditLog` yazılması şarttır.
> - **`«extend»` (İsteğe bağlı uzantı):** Yalnızca kullanıcı isterse veya belirli bir koşul oluşursa çalışır. Örn: Bayi isterse CSV yükleyebilir, havale seçerse dekont ekleyebilir.

---

## 5. Teknoloji Yığını ve 4 Katmanlı Mimari ("Normal X'ten Farkı Ne?")

### 5.1. 4 Katmanlı Sistem Mimarisi Diyagramı

```mermaid
flowchart TB
    subgraph L1["1. Sunum Katmanı (Frontend · Tarayıcı & SSR)"]
        UI["Next.js 15 App Router · React 19 · TypeScript"]
        CSS["Tailwind CSS v4 (1020px Responsive Kırılım)"]
        STATE["Zustand (Hesaba Özel Sepet) · next-intl (TR/EN)"]
    end

    subgraph L2["2. Güvenlik ve Kimlik Katmanı"]
        AUTH["Auth.js v5 (JWT · 8 Saat Oturum · scrypt Hash)"]
        RBAC["RBAC + securityStamp / tokenVersion İptali"]
        SEC["CSRF Origin Kontrolü · Rate Limiter · Magic Bytes (4 MB)"]
    end

    subgraph L3["3. İş Mantığı ve API Katmanı (35+ REST Ucu)"]
        PRICE["Best Price İskonto Motoru · Decimal Hassasiyet"]
        SM["Sipariş & Havale Durum Makinesi (HTTP 409 Korumalı)"]
        FX["TCMB today.xml + er-api Yedek Kur Motoru"]
        PDF["Proforma Fatura PDF (pdf-lib) · AuditLog · Bildirim"]
    end

    subgraph L4["4. Veri ve Bulut Altyapı Katmanı"]
        ORM["Prisma 6 ORM (Tip Güvenli · Parametreli Sorgu · Transaction)"]
        DB[("Supabase PostgreSQL 17.12<br/>32 Tablo · 284 Sütun · 40 FK · BYTEA")]
        CLOUD["Vercel Bulut (HTTPS · 7/24 Otomatik Yayın)"]
    end

    L1 --> L2 --> L3 --> L4
    FX -. "HTTPS XML / JSON" .-> TCMB["TCMB / er-api"]
```

### 5.2. Kullanılan Tüm Teknolojiler ve "Alternatifinden Farkı Ne?" Tablosu

| Teknoloji | Projede Ne İşe Yarar? | "Normal X'ten / Alternatifinden Farkı Ne?" |
|---|---|---|
| **Next.js 15 (App Router)** | Hem kullanıcı arayüzünü (40 sayfa) hem sunucu API uçlarını (35+ rota) tek projede çalıştıran React çatısı. | **Düz React / klasik HTML'den farkı:** Düz React yalnızca tarayıcıda çalışır ve ayrı bir backend sunucusu ister. Next.js sayfaları sunucuda hızlıca hazırlar (SSR/RSC), SEO'yu güçlendirir ve ön yüzle arka ucu tek çatı altında birleştirir. |
| **TypeScript (Strict)** | Tüm frontend, backend ve veri tabanı modellerinde statik tip denetimi sağlar. | **Düz JavaScript'ten farkı:** Yanlış alan adı veya `null` hataları canlıda müşteriye patlamadan önce derleme (`tsc --noEmit`) sırasında yakalanır. |
| **Tailwind CSS v4** | Tüm kurumsal renkler (`#0a1f3c` lacivert, `#e09f00` altın), boşluklar, tablolar ve `1020px` responsive kırılımlarını yönetir. | **Normal CSS'ten farkı:** Normal CSS'te ayrı stil dosyaları ve sınıf isimleri büyüdükçe birbiriyle çakışır. Tailwind sabit tasarım ölçeğine sahip hazır sınıflarla doğrudan bileşen içinde çalışır; çakışma olmadan tutarlı ve çok daha hızlı arayüz kurmamızı sağlar. |
| **Auth.js v5 (NextAuth)** | Giriş, çıkış, şifreli JWT oturum çerezi ve oturum yenilemesini yönetir. | **Elle oturum yazmaktan farkı:** Elle yazılan giriş kodlarında çerez çalınması (XSS/CSRF) ve parola saklama hataları sık olur. Auth.js standart güvenlik mekanizmalarıyla çalışır; üzerine biz `securityStamp` + `tokenVersion` anlık iptal katmanını ekledik. |
| **Prisma 6 ORM** | Uygulama kodu ile veri tabanı arasında tip güvenli köprü ve atomik transaction yöneticisidir. | **Ham SQL yazmaktan farkı:** Ham SQL'de sütun adı yazım hatası ancak sistem çökünce çıkar ve SQL enjeksiyonu riski doğar. Prisma tüm sorguları parametreli ve tip güvenli üretir; ayrıca tek şemayla yerel SQLite'tan bulut PostgreSQL'e kod bozmadan geçmemizi sağladı. |
| **Supabase PostgreSQL 17.12** | 32 tablomuzu, 284 sütunumuzu, 40 FK kısıtlamamızı ve BYTEA dekont/PDF dosyalarımızı bulutta barındırır. | **NoSQL (MongoDB)'den farkı:** NoSQL esnek ama sipariş-kalem-ödeme-stok arasındaki katı finansal ilişkileri ve işlem bütünlüğünü (ACID) garanti etmek zordur. PostgreSQL kesin `Decimal` ondalık hesabı ve yabancı anahtar kısıtlamalarıyla B2B finans verisi için en güvenli tercihtir. |
| **Vercel** | GitHub `vercel-prod` dalından otomatik derleyip HTTPS ile 7/24 yayında tutar. | **Klasik kiralık sunucudan (VPS) farkı:** VPS'te Linux, Nginx, SSL sertifikası ve kesintisiz güncelleme elle yönetilir. Vercel her push'ta otomatik derleyip global CDN + HTTPS ile yayına alır. |
| **Zod** | Tüm API giriş gövdelerini, CSV satırlarını, sepet verisini ve ayarları çalışma zamanında doğrular. | TypeScript yalnızca derleme anında kontrol eder; dışarıdan gelen kötü niyetli JSON gövdelerini çalışma zamanında reddetmek için Zod kullanılır (`.strict()` ile tanınmayan alanlar bile reddedilir). |
| **Zustand** | Bayinin tarayıcıdaki hesabına özel (`hydrointer-cart-v3:<userId>:<companyId>`) sepet durumunu tutar. | Redux'a göre çok hafif ve sadedir; hesap değiştiğinde veya çıkış yapıldığında başka bayinin sepetinin asla sızmaması için sahip anahtarıyla (`ownerKey`) izole edilmiştir. |
| **Decimal.js (Prisma Decimal)** | Tüm fiyat, iskonto, kur ve kâr marjı hesaplarını kesin ondalıkla yapar. | **Normal JS `Number` (float)'tan farkı:** JS'de `0.1 + 0.2 = 0.30000000000000004` gibi kuruş kaymaları olur; finansal sistemlerde `Decimal` kullanarak sıfır yuvarlama hatası sağlanır. |
| **pdf-lib** | Siparişin kilitlenen verilerinden sunucuda anında Türkçe karakter destekli Proforma Fatura PDF üretir. | Tarayıcıda Chrome açmaya (Puppeteer) gerek kalmadan sunucusuz Vercel ortamında milisaniyeler içinde hafif ve resmi görünümlü PDF üretir. |
| **next-intl** | Türkçe (`/tr`) ve İngilizce (`/en`) çoklu dil ve rota çevirisi (`/katalog` <-> `/catalog`). | Metinleri koddan ayırır (`src/messages/tr.json`, `en.json`) ve URL'leri dile göre otomatik eşleştirir. |
| **Playwright & `tsx --test`** | 115 çekirdek otomatik test + tarayıcı/mobil/hız ölçümleri. | Elle tıklama yerine tek komutla saniyeler içinde tüm kritik kuralları ve gerçek tarayıcı davranışını tekrarlanabilir biçimde doğrular. |
| **Redis *(Faz 2)*** | Dağıtık önbellek, hız sınırı ve anlık bildirim kuyruğu. | **Normal veri tabanından farkı:** Normal DB veriyi diske yazar; Redis sık erişilen veriyi RAM üzerinde tutarak milisaniyede yanıt verir. |
| **Webhook *(Faz 2)*** | Banka / 3D Secure sanal POS geri çağrı kapısı. | **Sürekli sorgulamaktan (polling) farkı:** Bankaya saniyede bir "ödeme geldi mi?" diye sormak yerine banka işlem bittiği anda sonucu otomatik bizim sunucumuza bildirir. |

---

## 6. Ön Yüz (Frontend) Mimarisi, 40 Sayfa ve UX Kararları

### 6.1. Sayfa Haritası (TR & EN Çift Dilli)
- **Halka Açık / Bayi Portalı (`src/app/[locale]/(portal)/`):**
  - `/` (Ana Sayfa: Hero vitrini, istatistikler, **Teknik Ürün Bulucu**, ana ürün grupları, uygulama sektörleri, teknik kataloglar)
  - `/katalog` (449 ürün + sol filtre ağacı + norm/çap/kategori/arama + sayfalama + CSV Hızlı Sipariş)
  - `/kategori/[slug]` (31 kategori ve alt kategoriler)
  - `/urun/[slug]` (Ürün galerisi, teknik özellikler, 2.090 varyant tablosu, kademeli miktar fiyatı, teknik PDF'ler, sepete ekle)
  - `/kataloglar` (7 kurumsal PDF katalog önizleme/indirme), `/teknik-bilgiler` (hidrolik hesaplayıcılar), `/blog` & `/blog/[slug]` (8 teknik makale)
  - `/uretim` (6×24 üretim ve CNC kabiliyetleri), `/hakkimizda` (3D küresel ihracat dünyası `ExportGlobeCanvas`, 1970-2026 tarihçe `TuraliTimeline`, 7 Turalı Group şirketi `TuraliEcosystem`), `/iletisim`, `/teklif-iste`
  - `/giris`, `/kayit`, `/hesap`, `/sepet`, `/odeme` (3 adımlı ödeme: Para Birimi -> Yöntem & Dekont -> Özet & Onay), `/siparisler`, `/siparisler/[id]` (zaman çizelgesi + Proforma PDF + tek tık yeniden sipariş)
- **Yönetim ve Satış Operasyon Paneli (`src/app/[locale]/admin/`):**
  - `/admin` (Özet gösterge paneli), `/admin/siparisler` & `/admin/siparisler/[id]` (ürün görselli liste, dekont inceleme, ödeme onay/red, durum ilerletme, kargo no)
  - `/admin/teklifler` (RFQ yönetimi), `/admin/iletisim` (iletişim mesajları)
  - `/admin/kullanicilar` (Bayi onayları, özel bayi iskontosu, satış personeli oluşturma, **AuditLog** sekmesi)
  - `/admin/iskontolar` (Firma ve ürün grubu iskontoları: yalnızca ADMIN)
  - `/admin/fiyatlar` (Toplu CSV dışa/içe aktarım, JTI kilitli: yalnızca ADMIN)
  - `/admin/finans` (Onaylı tahsilat, bekleyen havale, brüt kâr marjı, pazaryeri komisyon kıyası, canlı TCMB kur yenileme: yalnızca ADMIN)
  - `/admin/icerik` (PDF katalog ve teknik blog yönetimi: yalnızca ADMIN)

### 6.2. Önemli Ön Yüz Mühendislik Kararları
1. **`1020px` Başlık Kırılımı (`Header.tsx`, `HeaderNav.tsx`, `CartBadge.tsx`, `globals.css`):**
   - Bayi girişi yapınca logo + 6 yatay link (`Ana Sayfa`, `Ürünler`, `Üretim`, `Hakkımızda`, `İletişim`, `Siparişlerim`) + `Sepetim` toplam ~930 px yer tutar.
   - `0-1019 px` arası tüm telefon ve dikey/küçük tabletlerde sade 3 bölgeli mobil başlık (Hamburger | Ortalanmış Logo | Arama + Bildirim + Kompakt Sepet İkonu) ve tam ekran çekmece açılır.
   - `1020 px` ve üstünde kurumsal üst yardımcı şerit + yatay navigasyon açılır; `Sepetim` ayrık köşede kopuk kalmak yerine ince bir dikey ayırıcıyla (`|`) doğrudan `Siparişlerim` bağlantısının yanına hizalanır.
2. **Canlı Sepet İskonto Senkronizasyonu (`use-cart-live-prices.ts` + `/api/cart/quote`):**
   - Sepet tarayıcıda (`localStorage` + Zustand) tutulduğu için bayi bir ürünü sepete ekledikten sonra yönetici firmaya iskonto tanımlarsa eski `unitPriceUsd` tarayıcıda kalabiliyordu.
   - `/sepet` veya `/odeme` açıldığında, miktar değiştiğinde ya da sekmeye geri dönüldüğünde (`focus` / `visibilitychange`), `useCartLivePrices` otomatik olarak `POST /api/cart/quote` çağırır, `localStorage` fiyatlarını güncel net fiyatla yeniler ve satırlarda **üstü çizili liste fiyatı + yeşil `-%…` rozeti + toplam iskonto tasarrufu** gösterir.
3. **Yönetici Siparişler Listesinde Ürün Önizleme Görselleri:**
   - Hem masaüstü tabloda hem mobil kartlarda siparişin ilk 3 kaleminin `object-contain` kırpmasız görseli, fazlaysa `+N` rozeti, görselsiz ürünlerde `HYDRO` yedek etiketi yer alır.

---

## 7. Arka Uç (Backend) Mimarisi, 35+ API Ucu, Fiyat/Kur ve Proforma PDF Motorları

### 7.1. Uçtan Uca Sipariş -> Dekont -> Personel Onayı -> Proforma PDF Akışı

```mermaid
sequenceDiagram
    actor Bayi as Onaylı Bayi
    participant FE as Next.js Ön Yüz
    participant API as Backend API
    participant DB as Supabase PostgreSQL

    Bayi->>FE: Sepeti açar (/tr/sepet)
    FE->>API: POST /api/cart/quote
    API->>DB: Company.discountPct + Variant/Price (USD)
    DB-->>API: Canlı liste ve net indirimli fiyatlar
    API-->>FE: Güncel fiyatlar + iskonto rozetleri

    Bayi->>FE: Havale seçer, PDF/PNG dekont yükler, Onayla der
    FE->>API: POST /api/orders (Idempotency-Key + FormData)
    API->>API: Origin/CSRF + Magic Bytes (<=4MB) + Best Price doğrulama
    API->>DB: BEGIN TRANSACTION
    API->>DB: INSERT Order (fxRate & adres snapshot) + OrderItem (fiyat/maliyet snapshot)
    API->>DB: INSERT Payment (AWAITING) + PaymentProofBinary (BYTEA) + OrderEvent + Notification
    API->>DB: COMMIT
    API-->>FE: 200 OK (HY-2026-XXXX)

    actor Personel as Satış Personeli / Admin
    Personel->>API: GET /api/uploads/[name] (Yetki + sahiplik kontrolü)
    API->>DB: SELECT PaymentProofBinary.data (BYTEA)
    Personel->>API: POST /api/payments/mark (APPROVE, expectedStatus=AWAITING)
    API->>DB: Transaction: Payment->PAID + OrderEvent + AuditLog + Bayiye Notification
    Personel->>API: POST /api/orders/[id]/status (CONFIRMED -> PREPARING -> SHIPPED)
    API->>DB: Ödeme PAID kontrolü (yoksa HTTP 409!) + Shipment + AuditLog

    Bayi->>API: GET /api/orders/[id]/proforma
    API->>DB: Order + OrderItem snapshot okuma
    API-->>Bayi: pdf-lib ile Türkçe Proforma Fatura PDF
```

### 7.2. Tüm Backend API Uçları Envanteri

| Grup | Method & Rota | Yetkili Rol | Ne Yapar / Kritik Koruma |
|---|---|---|---|
| **Kimlik** | `POST /api/auth/register` | Misafir | Yeni bayi başvurusu (`PENDING`) + yeni firma oluşturur, ekiplere bildirim atar. |
| **Kimlik** | `/api/auth/[...nextauth]` | Herkes | Auth.js v5 giriş/çıkış/oturum (`scrypt`, rate-limit, çıkışta `tokenVersion++`). |
| **Kimlik** | `PATCH /api/account/profile` | Girişli | Kullanıcı kendi adını/şifresini günceller (`securityStamp` yenilenir). |
| **Katalog** | `GET /api/catalog/price` | Fiyat yetkili | Tek ürün/varyant/miktar için canlı `Best Price` net fiyatı döner. |
| **Katalog** | `GET /api/catalog/assist` | Herkes | Teknik Ürün Bulucu: DN, basınç, sıcaklık, diş, norm ayrıştırıp katalog adaylarını döner. |
| **Katalog** | `GET /api/catalog-docs/[id]` | Herkes | Yayınlı PDF kataloğu akışla sunar; yayında olmayan ID'ye bilgi sızdırmamak için `404` döner. |
| **Sepet** | `POST /api/cart/quote` | `CUSTOMER` | Sepetteki 1-100 kalemin güncel bayi/ürün iskontolu net fiyatlarını tek sorguda döner. |
| **Sepet** | `POST /api/cart/prepare` | `CUSTOMER` | CSV Hızlı Sipariş satırlarını (1-100 parça kodu) doğrular, stok/fiyat önizlemesi üretir. |
| **Sipariş** | `POST /api/orders` | `CUSTOMER` | Atomik sipariş oluşturma: `Idempotency-Key`, fiyat/kur doğrulama (`PRICE_CHANGED`), snapshot, `BYTEA` dekont. |
| **Sipariş** | `POST /api/orders/[id]/status` | `CUSTOMER` (iptal) / `STAFF` / `ADMIN` | Durum makinesi geçişi; ödeme onaysız ilerleme ve ödenmiş iptalde `HTTP 409`. |
| **Sipariş** | `GET /api/orders/[id]/proforma` | Sipariş sahibi / `STAFF` / `ADMIN` | Sipariş snapshot verisinden `pdf-lib` ile resmi Proforma PDF üretir. |
| **Sipariş** | `POST /api/orders/[id]/prepare-reorder` | `CUSTOMER` | Eski siparişi güncel fiyatlarla yeniden sepete hazırlar (şirket izolasyonlu). |
| **Ödeme** | `POST /api/payments/mark` | `STAFF` / `ADMIN` | Havale dekontunu `APPROVE` (`PAID`) veya `REJECT` (`REJECTED`) yapar; `expectedStatus` ile çakışma korumalı (`409`). |
| **Ödeme** | `GET /api/uploads/[name]` | Sipariş sahibi / `STAFF` / `ADMIN` | Dekont dosyasını `PaymentProofBinary` üzerinden yetki kontrolüyle sunar (IDOR korumalı). |
| **Teklif & İletişim** | `GET /api/rfq/config`, `POST /api/rfq/prepare`, `POST /api/rfq/submit` | Herkes | Proje teklif talebi (en fazla 50 kalem) oluşturur, ekibe bildirim gönderir. |
| **Teklif & İletişim** | `POST /api/contact` | Herkes | İletişim formu; gizli honeypot alanı doluysa botları sessizce eler. |
| **Bildirim** | `GET, POST /api/notifications` | Girişli | Kullanıcı/rol bildirimlerini listeler ve okundu (`NotificationRead`) işaretler. |
| **Yönetim (Operasyon)** | `POST /api/admin/users/[id]/approve` | `STAFF` / `ADMIN` | Bekleyen bayiyi onaylar (`PENDING -> ACTIVE`), `AuditLog` yazar. |
| **Yönetim (Operasyon)** | `POST /api/admin/rfq/[id]` | `STAFF` / `ADMIN` | Teklif durum makinesi (`NEW -> REVIEWED -> QUOTED -> CLOSED`), `AuditLog` + bayiye bildirim. |
| **Yönetim (Operasyon)** | `POST /api/admin/contact/[id]` | `STAFF` / `ADMIN` | İletişim mesajı durum geçişi, `AuditLog`. |
| **Yönetim (Admin)** | `PATCH /api/admin/users/[id]` | `ADMIN` | Rol/durum (askıya alma/geri yükleme), firma bilgisi ve bayi iskontosu; askıda `tokenVersion++`. |
| **Yönetim (Admin)** | `POST /api/admin/staff` | `ADMIN` | Yeni satış personeli (`HY-STF-XXX`) oluşturur. |
| **Yönetim (Admin)** | `POST /api/admin/discounts/company`, `POST /api/admin/discounts/price` | `ADMIN` | Firma bazlı (%0-50) veya ürün ailesi bazlı tarihçeli iskonto güncellemesi. |
| **Yönetim (Admin)** | `GET /api/admin/prices/export`, `POST /api/admin/prices/import` | `ADMIN` | Toplu CSV fiyat dışa/içe aktarımı; JTI tek kullanımlık kilit + `costAmount` korunması. |
| **Yönetim (Admin)** | `POST /api/admin/rates`, `POST /api/admin/rates/refresh` | `ADMIN` | Manuel kur girişi veya TCMB -> yedek anlık kur güncellemesi. |
| **Yönetim (Admin)** | `POST /api/admin/settings` | `ADMIN` | Fiyat görünürlüğü, varsayılan maliyet oranı ve pazaryeri komisyon oranı ayarları. |
| **Yönetim (Admin)** | `POST/PATCH/DELETE /api/admin/content/article`, `.../catalog` | `ADMIN` | Teknik makale ve PDF katalog (BYTEA) yönetimi. |

### 7.3. Fiyatlandırma Motoru (`Best Price` · `src/lib/pricing.ts`)
1. Tüm fiyatlar `Price` tablosunda **USD** bazlıdır.
2. Verilen miktar (`qty`) için `minQty <= qty` koşulunu sağlayan **en yüksek miktar kademesi**, aynı kademede ise yürürlük tarihi (`validFrom <= now`) **en yeni** satır seçilir.
3. İskonto çakışması yaşanmaz; **`effectiveDiscountPct = max(price.discountPct, company.discountPct)`** uygulanır (yani ürün indirimi mi yoksa bayinin anlaşmalı firma iskontosu mu daha yüksekse bayi lehine olan seçilir, üst üste bindirilmez!).
4. `netAmount = listAmount * (1 - effectiveDiscountPct / 100)` kesin `Decimal` ile hesaplanır.

### 7.4. Canlı TCMB Kur Motoru (`src/lib/fx-source.ts` + `src/lib/fx.ts`)

```mermaid
flowchart LR
    REQ["Kur Talebi<br/>(Bayat > MAX_FX_AGE veya Admin Yenile)"]
    TCMB["1. Birincil Kaynak<br/>tcmb.gov.tr/kurlar/today.xml<br/>(API anahtarsız · 3 sn timeout)"]
    PARSE["ForexBuying + ForexSelling / 2<br/>USD->TRY & USD->EUR çaprazı"]
    FALL["2. Yedek Kaynak<br/>open.er-api.com/v6/latest/USD<br/>(JSON · 3 sn timeout)"]
    DB[("PostgreSQL<br/>ExchangeRate Tablosu<br/>(fetchedAt önbellek)")]
    LAST["Son Bilinen Geçerli Kur<br/>(Hafta sonu/kesinti koruması)"]

    REQ --> TCMB
    TCMB -- "200 OK & geçerli XML" --> PARSE --> DB
    TCMB -- "Hata / Timeout" --> FALL
    FALL -- "200 OK & geçerli JSON" --> DB
    FALL -- "Hata" --> LAST
```

---

## 8. Tüm Durum Makineleri (State Machines) ve Geçiş Kuralları

> [!danger] Savunmada Altın Kural: Hiçbir Durum Makinesi Yalnızca Arayüzden (Dropdown) Korunmaz!
> Tüm geçiş kuralları sunucu tarafında (`order-workflow.ts`, `order-service.ts`, `contact-service.ts`, `admin/rfq/[id]/route.ts`) PostgreSQL transaction içinde zorlanır. İzin verilmeyen bir geçiş veya eski ekrandan gönderilen eşzamanlı ikinci istek **`HTTP 409 Conflict`** ile reddedilir.

### 8.1. Sipariş (`Order.status`) ve Ödeme (`Payment.status`) Çift Durum Makinesi

```mermaid
stateDiagram-v2
    [*] --> PENDING: Bayi sipariş oluşturur (Payment = AWAITING)

    state PENDING {
        [*] --> WIRE_AWAITING: Havale seçildi
        WIRE_AWAITING --> WIRE_PAID: Personel/Admin Onayı (PAY_APPROVE -> PAID)
        WIRE_AWAITING --> WIRE_REJECTED: Dekont Reddi (PAY_REJECT -> REJECTED)
        WIRE_REJECTED --> WIRE_PAID: Yeni inceleme / Kurtarma (canRecoverRejectedPayment)
    }

    PENDING --> CONFIRMED: Yalnızca Payment == PAID ise! (AWAITING/REJECTED ise HTTP 409)
    PENDING --> CANCELLED: Yalnızca Payment != PAID ise! (Bayi veya Personel iptali)

    CONFIRMED --> PREPARING: Depo hazırlığa alır
    CONFIRMED --> CANCELLED: Yalnızca Payment != PAID ise! (PAID ise HTTP 409 -> İade gerekir)

    PREPARING --> SHIPPED: Kargo firması & takip no girilir (Shipment kaydı açılır)

    SHIPPED --> [*]: Bitiş durumu (Geri alınamaz)
    CANCELLED --> [*]: Bitiş durumu (Geri alınamaz)
```

#### Sipariş ve Ödeme Geçiş Matrisi (Kodla Birebir)

| Mevcut `Order.status` | `Payment.status` | İzin Verilen Geçişler | Yasaklı / `HTTP 409` Kuralları |
|---|---|---|---|
| `PENDING` | `AWAITING` | `PAY_APPROVE` (`-> PAID`), `PAY_REJECT` (`-> REJECTED`), `CANCELLED` | `CONFIRMED`, `PREPARING`, `SHIPPED` **YASAK (409)**: ödeme doğrulanmadan adım atlanamaz! |
| `PENDING` | `REJECTED` | `PAY_APPROVE` (kurtarma), `CANCELLED` | `CONFIRMED`, `PREPARING`, `SHIPPED` **YASAK (409)**. |
| `PENDING` | `PAID` | `CONFIRMED` | `CANCELLED` **YASAK (409)**: ödemesi onaylanmış sipariş tek tuşla iptal edilemez, iade sürecine gider! |
| `CONFIRMED` | `PAID` | `PREPARING` | `CANCELLED` **YASAK (409)**; `PENDING`'e geri dönüş **YASAK**. |
| `PREPARING` | `PAID` | `SHIPPED` | `CANCELLED` **YASAK (409)**; geri dönüş **YASAK**. |
| `SHIPPED` | `PAID` | *Yok (Terminal durum)* | Her türlü değişiklik **YASAK (409)**. |
| `CANCELLED` | `AWAITING` / `REJECTED` | *Yok (Terminal durum)* | İptal edilmiş siparişe sonradan ödeme onayı (`HYD-01`) veya yeniden iptal (`F-17`) **YASAK (409)**. |

> [!warning] Eşzamanlı Yarış (Race Condition) Koruması (`HYD-01` & Optimistic Locking)
> İki personel aynı anda aynı `PENDING` siparişi açıp ikisi de "Dekontu Onayla"ya basarsa veya biri iptal ederken diğeri onaylarsa ne olur?
> - Arka uç sorgusu `updateMany({ where: { id, status: existing.status } })` (koşullu güncelleme) kullanır ve tüm adımları tek PostgreSQL transaction içinde yürütür.
> - İlk istek `count = 1` ile kazanır; milisaniye sonra gelen ikinci istek `count = 0` görür ve **`HTTP 409 Conflict` ("Kayıt eşzamanlı değişti; sayfayı yenileyin")** ile durdurulur. `CANCELLED + PAID` çelişkisi fiziksel olarak imkânsızdır.

### 8.2. Teklif Talebi (`QuoteRequest`), İletişim (`ContactMessage`) ve Kullanıcı (`User`) Durum Makineleri

```mermaid
stateDiagram-v2
    direction LR
    state "Teklif Talebi (QuoteRequest)" as RFQ {
        [*] --> R_NEW: NEW
        R_NEW --> R_REV: REVIEWED
        R_NEW --> R_QUO: QUOTED
        R_NEW --> R_CLS: CLOSED (En az 5 karakter gerekçe notu şart!)
        R_REV --> R_QUO: QUOTED
        R_REV --> R_CLS: CLOSED
        R_QUO --> R_CLS: CLOSED
        R_CLS --> [*]
    }

    state "İletişim Formu (ContactMessage)" as CNT {
        [*] --> C_NEW: NEW
        C_NEW --> C_INP: IN_PROGRESS
        C_NEW --> C_RES: RESOLVED
        C_NEW --> C_ARC: ARCHIVED (En az 5 karakter gerekçe notu şart - HYD-15!)
        C_INP --> C_RES: RESOLVED
        C_INP --> C_ARC: ARCHIVED
        C_RES --> C_INP: IN_PROGRESS (Yeniden aç)
        C_RES --> C_ARC: ARCHIVED
        C_ARC --> [*]
    }
```

- **Kullanıcı Hesabı (`User.status`):**
  - Yeni bayi başvurusu -> **`PENDING`** (giriş engelli; yalnızca doğru parola girilirse "Hesabınız onay bekliyor" bilgisi gösterilir, yanlış parolada hesap varlığı sızdırılmaz).
  - Personel veya Admin onayı -> **`ACTIVE`** (fiyatlar, sepet, sipariş açılır).
  - Admin askıya alırsa -> **`SUSPENDED`** veya kaldırırsa -> **`REMOVED`** (**`tokenVersion` anında +1 artar**, eski JWT çerezi o saniye geçersiz kalır!).
  - Admin dilerse askıya alınan veya kaldırılan hesabı yeniden **`ACTIVE`** durumuna geri yükleyebilir (tümü `AuditLog` yazar).

---

## 9. Veri Tabanı Ansiklopedisi: 32 Tablo, 284 Sütun, 40 Foreign Key

Canlı sistem **Supabase Cloud (`eu-central-1`)** üzerinde **PostgreSQL 17.12** çalıştırır. Toplam **32 gerçek tablo**, **284 sütun**, **40 gerçek Foreign Key kısıtlaması** ve **6.697 canlı katalog/operasyon kaydı** içerir.

### 9.1. Veri Temizliği Hikâyesi
Mevcut Hydrointer vitrin sitesinden alınan ham veride standart (`Norm`) sütununa ürün açıklaması parçaları ("BEYAZ RENKLİ", "SÜT TOZU", serbest metin cümleleri) karışmıştı ve aynı normun farklı yazımları vardı. Veri temizleme boru hattıyla bunlar ayıklanıp tekilleştirildi:
- **449** temiz ürün serisi · **2.090** teknik varyant · **92** doğrulanmış uluslararası standart (`Norm`) · **604** ürün-standart eşleşmesi (`ProductNorm`) · **747** sıralı görsel (`ProductImage`) · **245** ürün dokümanı (`ProductDoc`) · **31** hiyerarşik kategori (`Category`) · **2.370** USD fiyat satırı (`Price`).

### 9.2. Normalizasyon (3NF) ve Bilinçli Esnetme (Snapshot)
> [!tip] Hoca Sorusu: "Şemanız 3NF mi, nerede esnettiniz?"
> Şemamızın tamamı **3. Normal Forma (3NF)** göre kuruldu: firma verisi `Company`'de, kullanıcı `User`'da, kategori hiyerarşisi `Category`'de, ürün `Product`'ta, standartlar `Norm` + `ProductNorm` (M:N) yapısında tekrarsız tutulur.
>
> **3NF'yi bilinçli olarak yalnızca tek yerde, sipariş anında (`Order` & `OrderItem` snapshot alanları) esnettik:** Sipariş kesildiği saniye ürün adı (`nameSnapshot`), parça kodu (`skuSnapshot`), net birim fiyat (`unitPrice`), birim maliyet (`unitCostSnapshot`), TCMB kuru (`fxRate`), iskonto oranı (`discountPctSnapshot`) ve teslimat/fatura adresleri (`shippingAddressSnapshot` / `billingAddressSnapshot`) siparişe kopyalanıp dondurulur.
> - **Neden?** Eğer bunları kopyalamayıp canlı `Product`/`Price`/`ExchangeRate` tablolarına referans verseydik, yarın ürüne zam geldiğinde veya dolar yükseldiğinde geçen ay kesilmiş faturaların tutarı ve kâr marjı raporu geriye dönük bozulurdu!

### 9.3. Çekirdek 12 Tablo İlişkisel ER Diyagramı

```mermaid
erDiagram
    Company ||--o{ User : "çalışanlar / yetkililer (1:N)"
    Company ||--o{ Address : "teslimat/fatura adresleri (1:N)"
    Company ||--o{ Order : "bayi siparişleri (1:N)"
    User ||--o{ Order : "siparişi veren (1:N)"
    Order ||--|| Payment : "tekil ödeme (1:1 UQ orderId)"
    Order ||--o{ OrderItem : "sipariş kalemleri (1:N)"
    Order ||--o{ OrderEvent : "durum tarihçesi (1:N)"
    Order ||--o{ Shipment : "kargo sevkiyatları (1:N)"
    Category ||--o{ Category : "üst/alt kategori (self-FK)"
    Category ||--o{ Product : "ürün grubu (1:N)"
    Product ||--o{ Variant : "çap/diş varyantları (1:N)"
    Product ||--o{ Price : "ürün fiyatları (1:N)"
    Variant ||--o{ Price : "varyant fiyatları (1:N)"
    Product ||--o{ OrderItem : "sipariş referansı (1:N)"
    Variant ||--o{ OrderItem : "varyant referansı (0..1)"
```

### 9.4. `ON DELETE` Bütünlük Kuralları Neden 3 Farklı Şekilde Seçildi?
- **`RESTRICT` (15 ilişki: Finansal ve Katalog Koruması):** `Order`, `OrderItem`, `OrderEvent`, `Payment`, `AuditLog`, `PriceImportReceipt`, `Variant`, `ProductImage`, `ProductDoc`, `ProductNorm` gibi tarihsel/muhasebe değeri olan kayıtlar varken üst kayıt (`Company`, `User`, `Order`, `Product`, `Norm`) **asla kazara silinemez**. Bunun yerine yazılımda soft-disable (`isActive = false` veya `status = SUSPENDED/REMOVED`) yapılır.
- **`CASCADE` (9 ilişki: Sıkı Alt-Üst Bağımlılıklar):** Üst kayıt olmadan tek başına anlamı olmayan bağlı kayıtlar (`Address`, `StaffProfile`, `CatalogBinary`, `PaymentProofBinary`, `PaymentAttempt`, `Refund`, `Shipment`, `Notification`, `NotificationRead`) üst kayıt silinirse yetim kalmaması için birlikte silinir.
- **`SET NULL` (16 ilişki: İsteğe Bağlı / Yazar Bağlantıları):** `Article.authorId`, `Payment.verifiedById`, `OrderEvent.actorId`, `QuoteRequest.handledById`, `ContactMessage.*`, `Category.parentId` gibi opsiyonel bağlantılarda referans verilen kişi/kategori silinse bile esas belge veya olay kaydı hayatta kalır, yalnızca ilgili bağlantı alanı `NULL` yapılır.

### 9.5. Tüm 32 Tablonun Eksiksiz Ansiklopedisi (Canlı Supabase Şemasından)

### Modül: Kimlik & Bayi (4 Tablo)

#### `Address` (`15` sütun · `0` canlı kayıt)

- **Görevi:** Bir bayinin birden fazla teslimat veya fatura adresi (SHIPPING/BILLING). Sipariş kesildiğinde seçilen adresin anlık kopyası Order satırına snapshot olarak alınır.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `companyId` -> `Company.id` (N:1)
- **İlgili API / Ekranlar:** `Hesap & sipariş teslimat yönetimi`

> [!note]- Tüm Sütunlar (15 adet)
> `id` (text) **[PK]** · `companyId` (text) **[FK]** · `type` (text) · `label` (text) · `recipient` (text) · `phone` (text?) · `country` (text) · `city` (text) · `district` (text?) · `line1` (text) · `line2` (text?) · `postalCode` (text?) · `isDefault` (bool) · `createdAt` (timestamp(3)) · `updatedAt` (timestamp(3))

#### `Company` (`5` sütun · `2` canlı kayıt)

- **Görevi:** B2B bayi veya merkez (hq) firma kartı. Firma adı, vergi numarası, ülke ve yalnızca yöneticinin belirleyebildiği anlaşmalı bayi iskontosu (discountPct) burada tutulur.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Kendisine Bağlanan Tablolar:** `Address.companyId`, `ContactMessage.companyId`, `Order.companyId`, `QuoteRequest.companyId`, `User.companyId`
- **İlgili API / Ekranlar:** `POST /api/auth/register, POST /api/admin/discounts/company, PATCH /api/admin/users/[id]`

> [!note]- Tüm Sütunlar (5 adet)
> `id` (text) **[PK]** · `name` (text) · `taxNo` (text?) · `country` (text?) · `discountPct` (Decimal)

#### `StaffProfile` (`8` sütun · `1` canlı kayıt)

- **Görevi:** Satış personeline özel sicil kodu (HY-STF-001), departman, unvan ve telefon bilgileri. User tablosuyla 1:1 (PK=FK userId) bağlıdır.
- **Anahtarlar:** PK: `userId` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `createdById` -> `User.id` (N:1), `userId` -> `User.id` (1:1)
- **İlgili API / Ekranlar:** `POST /api/admin/staff, /tr/admin/kullanicilar`

> [!note]- Tüm Sütunlar (8 adet)
> `userId` (text) **[PK,FK]** · `employeeCode` (text) · `department` (text) · `title` (text) · `phone` (text?) · `createdById` (text?) **[FK]** · `createdAt` (timestamp(3)) · `updatedAt` (timestamp(3))

#### `User` (`9` sütun · `3` canlı kayıt)

- **Görevi:** Sisteme giriş yapan tüm kullanıcı hesapları (ADMIN, STAFF, CUSTOMER). Parola scrypt hash, hesap durumu (PENDING/ACTIVE/SUSPENDED/REMOVED) ve anlık oturum iptali için tokenVersion alanı burada durur.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `companyId` -> `Company.id` (N:1)
- **Kendisine Bağlanan Tablolar:** `Article.authorId`, `AuditLog.actorId`, `ContactMessage.handledById`, `ContactMessage.userId`, `Notification.actorId`, `Notification.recipientId`, `NotificationRead.userId`, `Order.userId`, `OrderEvent.actorId`, `Payment.verifiedById`, `PriceImportReceipt.actorId`, `QuoteRequest.handledById`, `QuoteRequest.userId`, `Refund.actorId`, `StaffProfile.createdById`, `StaffProfile.userId`
- **İlgili API / Ekranlar:** `POST /api/auth/register, /api/auth/[...nextauth], POST /api/admin/users/[id]/approve, PATCH /api/admin/users/[id]`

> [!note]- Tüm Sütunlar (9 adet)
> `id` (text) **[PK]** · `email` (text) · `passwordHash` (text) · `name` (text) · `role` (text) · `status` (text) · `tokenVersion` (int4) · `companyId` (text?) **[FK]** · `createdAt` (timestamp(3))

### Modül: Sipariş & Lojistik (4 Tablo)

#### `Order` (`15` sütun · `7` canlı kayıt)

- **Görevi:** B2B sipariş merkezi. Sipariş kodu (HY-2026-XXXX), idempotencyKey (çift sipariş kilidi), durum (PENDING..SHIPPED/CANCELLED), seçili para birimi, o anki kilitli kur (fxRate), liste/net toplamlar ve adres snapshot'ları buradadır.
- **Anahtarlar:** PK: `id` | UQ: `-` | Bileşik UQ: `idempotencyKey, companyId`
- **Dışa Bağlandığı Tablolar (FK):** `companyId` -> `Company.id` (N:1), `userId` -> `User.id` (N:1)
- **Kendisine Bağlanan Tablolar:** `OrderEvent.orderId`, `OrderItem.orderId`, `Payment.orderId`, `Shipment.orderId`
- **İlgili API / Ekranlar:** `POST /api/orders, POST /api/orders/[id]/status, GET /api/orders/[id]/proforma`

> [!note]- Tüm Sütunlar (15 adet)
> `id` (text) **[PK]** · `code` (text) · `idempotencyKey` (text?) **[U+]** · `companyId` (text) **[FK,U+]** · `userId` (text) **[FK]** · `status` (text) · `currency` (text) · `fxRate` (Decimal) · `listSubtotal` (Decimal?) · `discountPctSnapshot` (Decimal) · `subtotal` (Decimal) · `total` (Decimal) · `shippingAddressSnapshot` (text?) · `billingAddressSnapshot` (text?) · `createdAt` (timestamp(3))

#### `OrderEvent` (`7` sütun · `13` canlı kayıt)

- **Görevi:** Siparişin geçirdiği her durum değişikliğinin (fromStatus -> toStatus) zaman damgalı ve aktörlü tarihçe günlüğü. Sipariş detayındaki zaman çizelgesini besler.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `actorId` -> `User.id` (N:1), `orderId` -> `Order.id` (N:1)
- **İlgili API / Ekranlar:** `POST /api/orders, POST /api/orders/[id]/status`

> [!note]- Tüm Sütunlar (7 adet)
> `id` (text) **[PK]** · `orderId` (text) **[FK]** · `fromStatus` (text?) · `toStatus` (text) · `actorId` (text?) **[FK]** · `note` (text?) · `at` (timestamp(3))

#### `OrderItem` (`12` sütun · `7` canlı kayıt)

- **Görevi:** Siparişteki her bir ürün/varyant satırı. 3NF burada bilinçli esnetilmiştir: sipariş anındaki SKU, ürün adı, liste fiyatı, net birim fiyat, birim maliyet (COGS) ve teknik özellikler satıra dondurulur.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `orderId` -> `Order.id` (N:1), `productId` -> `Product.id` (N:1), `variantId` -> `Variant.id` (N:1)
- **İlgili API / Ekranlar:** `POST /api/orders, POST /api/orders/[id]/prepare-reorder`

> [!note]- Tüm Sütunlar (12 adet)
> `id` (text) **[PK]** · `orderId` (text) **[FK]** · `productId` (text) **[FK]** · `variantId` (text?) **[FK]** · `skuSnapshot` (text) · `nameSnapshot` (text) · `qty` (int4) · `listUnitPrice` (Decimal?) · `unitPrice` (Decimal) · `unitCostSnapshot` (Decimal?) · `unit` (text) · `specsSnapshot` (text)

#### `Shipment` (`9` sütun · `1` canlı kayıt)

- **Görevi:** Siparişin kargo firması, takip numarası, sevk ve teslimat tarihleri. Bir toptan siparişe parçalı gönderim için birden fazla sevkiyat satırı açılabilir (1:N).
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `orderId` -> `Order.id` (N:1)
- **İlgili API / Ekranlar:** `POST /api/orders/[id]/status`

> [!note]- Tüm Sütunlar (9 adet)
> `id` (text) **[PK]** · `orderId` (text) **[FK]** · `carrier` (text) · `trackingNo` (text?) · `status` (text) · `notes` (text?) · `shippedAt` (timestamp(3)?) · `deliveredAt` (timestamp(3)?) · `createdAt` (timestamp(3))

### Modül: Ödeme & İade (5 Tablo)

#### `Payment` (`9` sütun · `7` canlı kayıt)

- **Görevi:** Siparişin ödeme kaydı. orderId alanı tekil (UQ) olduğu için her siparişin tam olarak 1 ödeme kaydı olur (1:1). Yöntem (WIRE/CARD_3DS/CARD_SIM), durum (AWAITING/PAID/REJECTED) ve onaylayan personel burada saklanır.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `orderId` -> `Order.id` (N:1), `verifiedById` -> `User.id` (N:1)
- **Kendisine Bağlanan Tablolar:** `PaymentAttempt.paymentId`, `PaymentProofBinary.paymentId`, `Refund.paymentId`
- **İlgili API / Ekranlar:** `POST /api/orders, POST /api/payments/mark`

> [!note]- Tüm Sütunlar (9 adet)
> `id` (text) **[PK]** · `orderId` (text) **[FK]** · `method` (text) · `status` (text) · `proofPath` (text?) · `reviewNote` (text?) · `verifiedById` (text?) **[FK]** · `paidAt` (timestamp(3)?) · `createdAt` (timestamp(3))

#### `PaymentAttempt` (`11` sütun · `0` canlı kayıt)

- **Görevi:** Faz 2 gerçek 3D Secure sanal POS denemeleri için hazır altyapı tablosu. Her kart ödeme denemesi, sağlayıcı referansı ve banka hata kodu ayrı satırda izlenir.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `paymentId` -> `Payment.id` (N:1)
- **İlgili API / Ekranlar:** `Faz 2 Sanal POS akışı`

> [!note]- Tüm Sütunlar (11 adet)
> `id` (text) **[PK]** · `paymentId` (text) **[FK]** · `provider` (text) · `providerRef` (text?) · `status` (text) · `amount` (Decimal) · `currency` (text) · `errorCode` (text?) · `errorMessage` (text?) · `createdAt` (timestamp(3)) · `updatedAt` (timestamp(3))

#### `PaymentProofBinary` (`5` sütun · `0` canlı kayıt)

- **Görevi:** Havale/SWIFT dekontlarının (PDF/PNG/JPG/WEBP, en fazla 4 MB) ham ikili verisini (BYTEA) doğrudan PostgreSQL içinde saklar. Vercel sunucusuz ortamda disk salt okunur olduğu için kalıcı çözüm sağlar. Payment ile 1:1 bağlıdır.
- **Anahtarlar:** PK: `paymentId` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `paymentId` -> `Payment.id` (1:1)
- **İlgili API / Ekranlar:** `POST /api/orders, GET /api/uploads/[name]`

> [!note]- Tüm Sütunlar (5 adet)
> `paymentId` (text) **[PK,FK]** · `mimeType` (text) · `fileSizeBytes` (int4) · `data` (bytea) · `createdAt` (timestamp(3))

#### `Refund` (`10` sütun · `0` canlı kayıt)

- **Görevi:** Ödemesi onaylanmış siparişlerin tam veya kısmi iade kayıtları. Doğrudan iptal yasak olduğu için mali düzeltmeler bu tablo üzerinden izlenir.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `actorId` -> `User.id` (N:1), `paymentId` -> `Payment.id` (N:1)
- **İlgili API / Ekranlar:** `Faz 2 iade akışı`

> [!note]- Tüm Sütunlar (10 adet)
> `id` (text) **[PK]** · `paymentId` (text) **[FK]** · `amount` (Decimal) · `currency` (text) · `reason` (text) · `status` (text) · `providerRef` (text?) · `actorId` (text?) **[FK]** · `createdAt` (timestamp(3)) · `completedAt` (timestamp(3)?)

#### `WebhookEvent` (`8` sütun · `0` canlı kayıt)

- **Görevi:** Faz 2 banka/ödeme sağlayıcı geri bildirimlerinin (webhook) ham gövde özeti (payloadHash) ve tekil eventId (UQ) kilidiyle tekrar işlenmesini engelleyen tablo.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **İlgili API / Ekranlar:** `Faz 2 POS webhook ucu`

> [!note]- Tüm Sütunlar (8 adet)
> `id` (text) **[PK]** · `provider` (text) · `eventId` (text) · `eventType` (text) · `payloadHash` (text) · `status` (text) · `receivedAt` (timestamp(3)) · `processedAt` (timestamp(3)?)

### Modül: Katalog & Standart (8 Tablo)

#### `Category` (`7` sütun · `31` canlı kayıt)

- **Görevi:** 31 endüstriyel ürün kategorisi. parentId kendi tablosuna (self-FK) bağlanarak sınırsız derinlikte ana/alt kategori ağacı oluşturur.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `parentId` -> `Category.id` (N:1)
- **Kendisine Bağlanan Tablolar:** `Category.parentId`, `Product.categoryId`
- **İlgili API / Ekranlar:** `GET /tr/katalog, GET /tr/kategori/[slug]`

> [!note]- Tüm Sütunlar (7 adet)
> `id` (text) **[PK]** · `slug` (text) · `name_tr` (text) · `name_en` (text) · `description_tr` (text?) · `description_en` (text?) · `parentId` (text?) **[FK]**

#### `Norm` (`4` sütun · `92` canlı kayıt)

- **Görevi:** Veri temizliğiyle ayıklanmış 92 uluslararası hidrolik/pnömatik standart (SAE 100 R2AT, EN 853 2SN, DIN 2353, ISO 18752 vb.).
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Kendisine Bağlanan Tablolar:** `ProductNorm.normId`
- **İlgili API / Ekranlar:** `GET /tr/katalog, GET /api/catalog/assist`

> [!note]- Tüm Sütunlar (4 adet)
> `id` (text) **[PK]** · `code` (text) · `name_tr` (text) · `name_en` (text)

#### `Price` (`10` sütun · `2370` canlı kayıt)

- **Görevi:** 2.370 fiyat satırı (tümü USD bazlı). Ürün veya varyant düzeyinde minimum miktar kademesi (minQty), birim tutar, maliyet (costAmount), ürün iskontosu, yürürlük tarihi (validFrom) ve temsili fiyat işareti (isSymbolic) saklanır. Güncellemelerde eski satır silinmez, yeni tarihli satır eklenir.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `productId` -> `Product.id` (N:1), `variantId` -> `Variant.id` (N:1)
- **İlgili API / Ekranlar:** `GET /api/catalog/price, POST /api/cart/quote, POST /api/admin/prices/import, POST /api/admin/discounts/price`

> [!note]- Tüm Sütunlar (10 adet)
> `id` (text) **[PK]** · `productId` (text?) **[FK]** · `variantId` (text?) **[FK]** · `currency` (text) · `amount` (Decimal) · `costAmount` (Decimal?) · `minQty` (int4) · `discountPct` (Decimal) · `isSymbolic` (bool) · `validFrom` (timestamp(3))

#### `Product` (`14` sütun · `449` canlı kayıt)

- **Görevi:** 449 ana ürün serisi. TR/EN adlar, kanonik slug (UQ), SKU, aile, birim (METER/PIECE), teknik özellikler (specs JSON) ve aktiflik bayrağı buradadır.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `categoryId` -> `Category.id` (N:1)
- **Kendisine Bağlanan Tablolar:** `OrderItem.productId`, `Price.productId`, `ProductDoc.productId`, `ProductImage.productId`, `ProductNorm.productId`, `Variant.productId`
- **İlgili API / Ekranlar:** `GET /tr/katalog, GET /api/catalog/assist, POST /api/cart/quote`

> [!note]- Tüm Sütunlar (14 adet)
> `id` (text) **[PK]** · `slug` (text) · `sku` (text?) · `name_tr` (text) · `name_en` (text) · `marketingTitle` (text?) · `family` (text?) · `specs` (text) · `unit` (text) · `summary_tr` (text?) · `summary_en` (text?) · `isActive` (bool) · `categoryId` (text?) **[FK]** · `createdAt` (timestamp(3))

#### `ProductDoc` (`4` sütun · `245` canlı kayıt)

- **Görevi:** 245 ürün bazlı teknik PDF föyü ve doküman yolu.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `productId` -> `Product.id` (N:1)
- **İlgili API / Ekranlar:** `Ürün detay sayfası`

> [!note]- Tüm Sütunlar (4 adet)
> `id` (text) **[PK]** · `productId` (text) **[FK]** · `path` (text) · `label` (text?)

#### `ProductImage` (`4` sütun · `747` canlı kayıt)

- **Görevi:** 747 temiz ürün görseli ve teknik çizimi. Sıralama alanı (sort) sayesinde gerçek ürün fotoğrafları CAD teknik çizimlerinden önce gösterilir.
- **Anahtarlar:** PK: `id` | UQ: `-` | Bileşik UQ: `productId, path, sort`
- **Dışa Bağlandığı Tablolar (FK):** `productId` -> `Product.id` (N:1)
- **İlgili API / Ekranlar:** `Katalog ve ürün detay sayfaları`

> [!note]- Tüm Sütunlar (4 adet)
> `id` (text) **[PK]** · `productId` (text) **[FK,U+]** · `path` (text) **[U+]** · `sort` (int4) **[U+]**

#### `ProductNorm` (`2` sütun · `604` canlı kayıt)

- **Görevi:** Product ile Norm arasındaki çoktan çoğa (M:N) ilişkiyi çözen saf ara tablo (604 eşleşme). Bileşik birincil anahtar (productId, normId) kullanır.
- **Anahtarlar:** PK: `productId, normId` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `normId` -> `Norm.id` (N:1), `productId` -> `Product.id` (N:1)
- **İlgili API / Ekranlar:** `GET /tr/katalog, GET /api/catalog/assist`

> [!note]- Tüm Sütunlar (2 adet)
> `productId` (text) **[PK,FK]** · `normId` (text) **[PK,FK]**

#### `Variant` (`8` sütun · `2090` canlı kayıt)

- **Görevi:** 2.090 satılabilir teknik varyant. Her varyantın parça kodu (partCode UQ), anma çapı (DN), diş ölçüsü (thread), iç çap ve boyut bilgileri (dims) tutulur.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `productId` -> `Product.id` (N:1)
- **Kendisine Bağlanan Tablolar:** `OrderItem.variantId`, `Price.variantId`
- **İlgili API / Ekranlar:** `GET /api/catalog/price, POST /api/cart/prepare, POST /api/cart/quote`

> [!note]- Tüm Sütunlar (8 adet)
> `id` (text) **[PK]** · `productId` (text) **[FK]** · `partCode` (text) · `dn` (int4?) · `thread` (text?) · `innerDiameter` (text?) · `dims` (text) · `isActive` (bool)

### Modül: Fiyat & Kur (2 Tablo)

#### `ExchangeRate` (`5` sütun · `3` canlı kayıt)

- **Görevi:** USD bazlı güncel döviz kurları (USD->USD=1, USD->TRY, USD->EUR) ve son çekilme zamanı (fetchedAt). TCMB today.xml birincil, open.er-api.com yedek kaynaktır.
- **Anahtarlar:** PK: `id` | UQ: `-` | Bileşik UQ: `base, target`
- **İlgili API / Ekranlar:** `POST /api/admin/rates/refresh, POST /api/admin/rates, getRatesFresh()`

> [!note]- Tüm Sütunlar (5 adet)
> `id` (text) **[PK]** · `base` (text) **[U+]** · `target` (text) **[U+]** · `rate` (Decimal) · `fetchedAt` (timestamp(3))

#### `PriceImportReceipt` (`4` sütun · `0` canlı kayıt)

- **Görevi:** Toplu CSV fiyat aktarımının tek kullanımlık güvenlik bileti (JTI PK). Aynı onaylı CSV dosyasının yanlışlıkla veya saldırıyla ikinci kez uygulanmasını (replay attack) engeller.
- **Anahtarlar:** PK: `jti` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `actorId` -> `User.id` (N:1)
- **İlgili API / Ekranlar:** `POST /api/admin/prices/import`

> [!note]- Tüm Sütunlar (4 adet)
> `jti` (text) **[PK]** · `actorId` (text) **[FK]** · `changed` (int4) · `appliedAt` (timestamp(3))

### Modül: Denetim & İçerik (9 Tablo)

#### `Article` (`17` sütun · `8` canlı kayıt)

- **Görevi:** Çift dilli (TR/EN) teknik blog yazıları ve mühendislik rehberleri (8 canlı yayın).
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `authorId` -> `User.id` (N:1)
- **İlgili API / Ekranlar:** `GET /tr/blog, POST/PATCH/DELETE /api/admin/content/article`

> [!note]- Tüm Sütunlar (17 adet)
> `id` (text) **[PK]** · `slug` (text) · `kind` (text) · `titleTr` (text) · `titleEn` (text) · `excerptTr` (text) · `excerptEn` (text) · `bodyTr` (text) · `bodyEn` (text) · `coverImage` (text?) · `tagsJson` (text) · `readMinutes` (int4) · `status` (text) · `authorId` (text?) **[FK]** · `publishedAt` (timestamp(3)?) · `createdAt` (timestamp(3)) · `updatedAt` (timestamp(3))

#### `AuditLog` (`10` sütun · `0` canlı kayıt)

- **Görevi:** Yönetici ve satış personelinin yaptığı her kritik değişikliğin (kim, hangi rol, hangi işlem, hangi tablo/kayıt, beforeJson -> afterJson, açıklama notu, zaman) silinmez denetim günlüğü.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `actorId` -> `User.id` (N:1)
- **İlgili API / Ekranlar:** `recordAudit() üzerinden tüm yönetim/operasyon uçları`

> [!note]- Tüm Sütunlar (10 adet)
> `id` (text) **[PK]** · `actorId` (text) **[FK]** · `actorRole` (text) · `action` (text) · `entityType` (text) · `entityId` (text) · `beforeJson` (text?) · `afterJson` (text?) · `note` (text?) · `createdAt` (timestamp(3))

#### `CatalogBinary` (`4` sütun · `0` canlı kayıt)

- **Görevi:** Yönetim panelinden yüklenen yeni PDF kataloglarının ham ikili verisi (BYTEA). CatalogDocument ile 1:1 (PK=FK catalogId) bağlıdır.
- **Anahtarlar:** PK: `catalogId` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `catalogId` -> `CatalogDocument.id` (1:1)
- **İlgili API / Ekranlar:** `GET /api/catalog-docs/[id], POST /api/admin/content/catalog`

> [!note]- Tüm Sütunlar (4 adet)
> `catalogId` (text) **[PK,FK]** · `mimeType` (text) · `data` (bytea) · `updatedAt` (timestamp(3))

#### `CatalogDocument` (`15` sütun · `7` canlı kayıt)

- **Görevi:** İndirilebilir/önizlenebilir 7 resmî teknik PDF kataloğunun üst verisi (başlık, kapak, sayfa/boyut, yayın durumu).
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Kendisine Bağlanan Tablolar:** `CatalogBinary.catalogId`
- **İlgili API / Ekranlar:** `GET /tr/kataloglar, GET /api/catalog-docs/[id], /api/admin/content/catalog`

> [!note]- Tüm Sütunlar (15 adet)
> `id` (text) **[PK]** · `slug` (text) · `titleTr` (text) · `titleEn` (text) · `descriptionTr` (text) · `descriptionEn` (text) · `categoryTag` (text) · `pdfPath` (text) · `coverImage` (text?) · `pageCount` (int4?) · `fileSizeBytes` (int4?) · `sortOrder` (int4) · `isPublished` (bool) · `createdAt` (timestamp(3)) · `updatedAt` (timestamp(3))

#### `ContactMessage` (`16` sütun · `0` canlı kayıt)

- **Görevi:** İletişim formundan gelen talepler (SALES/TECHNICAL/MANUFACTURING/GENERAL). Honeypot spam korumalıdır; durum (NEW/IN_PROGRESS/RESOLVED/ARCHIVED) ve yönetim notu tutulur.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `companyId` -> `Company.id` (N:1), `handledById` -> `User.id` (N:1), `userId` -> `User.id` (N:1)
- **İlgili API / Ekranlar:** `POST /api/contact, POST /api/admin/contact/[id]`

> [!note]- Tüm Sütunlar (16 adet)
> `id` (text) **[PK]** · `code` (text) · `topic` (text) · `name` (text) · `companyName` (text?) · `email` (text) · `phone` (text?) · `message` (text) · `locale` (text) · `userId` (text?) **[FK]** · `companyId` (text?) **[FK]** · `status` (text) · `handledById` (text?) **[FK]** · `adminNote` (text?) · `createdAt` (timestamp(3)) · `updatedAt` (timestamp(3))

#### `Notification` (`17` sütun · `0` canlı kayıt)

- **Görevi:** Sipariş, havale onayı, yeni bayi başvurusu, teklif talebi ve iletişim formu olaylarında ilgili rollere veya bayiye düşen anlık uygulama içi bildirimler.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `actorId` -> `User.id` (N:1), `recipientId` -> `User.id` (N:1)
- **İlgili API / Ekranlar:** `GET/POST /api/notifications`

> [!note]- Tüm Sütunlar (17 adet)
> `id` (text) **[PK]** · `recipientId` (text) **[FK]** · `actorId` (text?) **[FK]** · `actorRole` (text?) · `category` (text) · `kind` (text) · `severity` (text) · `titleTr` (text) · `titleEn` (text) · `bodyTr` (text) · `bodyEn` (text) · `href` (text) · `entityType` (text?) · `entityId` (text?) · `actionRequired` (bool) · `readAt` (timestamp(3)?) · `createdAt` (timestamp(3))

#### `NotificationRead` (`3` sütun · `2` canlı kayıt)

- **Görevi:** Kullanıcı bazlı okundu işaretleri (bileşik tekil anahtar: userId + notificationId). Çok kullanıcılı rol bildirimlerinin kimin tarafından okunduğunu takip eder.
- **Anahtarlar:** PK: `userId, notificationId` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `userId` -> `User.id` (N:1)
- **İlgili API / Ekranlar:** `POST /api/notifications`

> [!note]- Tüm Sütunlar (3 adet)
> `userId` (text) **[PK,FK]** · `notificationId` (text) **[PK]** · `readAt` (timestamp(3))

#### `QuoteRequest` (`15` sütun · `0` canlı kayıt)

- **Görevi:** Misafir veya onaylı bayilerin gönderdiği proje/toptan teklif talepleri (RFQ). Kalem listesi snapshot'ı, durum (NEW/REVIEWED/QUOTED/CLOSED) ve ilgilenen personel kaydı saklanır.
- **Anahtarlar:** PK: `id` | UQ: `-`
- **Dışa Bağlandığı Tablolar (FK):** `companyId` -> `Company.id` (N:1), `handledById` -> `User.id` (N:1), `userId` -> `User.id` (N:1)
- **İlgili API / Ekranlar:** `POST /api/rfq/submit, POST /api/admin/rfq/[id]`

> [!note]- Tüm Sütunlar (15 adet)
> `id` (text) **[PK]** · `code` (text) · `userId` (text?) **[FK]** · `companyId` (text?) **[FK]** · `handledById` (text?) **[FK]** · `name` (text) · `companyName` (text?) · `email` (text) · `message` (text) · `itemsSnapshot` (text) · `advisoryCodes` (text) · `status` (text) · `adminNote` (text?) · `createdAt` (timestamp(3)) · `updatedAt` (timestamp(3))

#### `SiteSetting` (`2` sütun · `8` canlı kayıt)

- **Görevi:** Anahtar-değer (key PK, value) sistem ayarları: fiyat görünürlüğü (priceVisibility), varsayılan maliyet oranı (defaultCostRatio), pazaryeri kıyas komisyonu vb. (8 canlı ayar).
- **Anahtarlar:** PK: `key` | UQ: `-`
- **İlgili API / Ekranlar:** `POST /api/admin/settings`

> [!note]- Tüm Sütunlar (2 adet)
> `key` (text) **[PK]** · `value` (text)


### 9.6. Tüm 40 Foreign Key İlişkisinin Eksiksiz Sözlüğü (Neliği & Kardinalite)

| # | Kaynak Tablo.Sütun | Hedef Tablo.Sütun | Kardinalite | ON DELETE | Ne İşe Yarar (Neliği) |
|---:|---|---|---|---|---|
| 1 | `Address.companyId` | `Company.id` | N:1 (1) | `CASCADE` | Bir bayi firmasının birden fazla teslimat veya fatura adresi olabilir (1:N). Firma silinirse adresleri de otomatik temizlenir (CASCADE). |
| 2 | `Article.authorId` | `User.id` | N:1 (0..1) | `SET NULL` | Teknik blog yazısını hangi yönetici/personelin yazdığını izler (opsiyonel 0..1). Yazar silinse bile yayınlanan makale silinmez (SET NULL). |
| 3 | `AuditLog.actorId` | `User.id` | N:1 (1) | `RESTRICT` | Her denetim kaydının mutlaka bir sorumlu kullanıcısı vardır (zorunlu 1). Denetim izini bozmamak için işlem kaydı olan kullanıcı fiziksel silinemez (RESTRICT). |
| 4 | `CatalogBinary.catalogId` | `CatalogDocument.id` | 1:1 | `CASCADE` | PDF kataloğun üst verisi (CatalogDocument) ile büyük ikili dosyasını (BYTEA) 1:1 ayırır; liste sorgularında megabaytlarca PDF verisi boşuna okunmaz (CASCADE). |
| 5 | `Category.parentId` | `Category.id` | N:1 (0..1) | `SET NULL` | Kendi kendine bağlanan (self-referencing) ağaç ilişkisi. Üst kategorisi boşsa kök kategoridir; doluysa o kategorinin alt dalıdır (SET NULL). |
| 6 | `ContactMessage.companyId` | `Company.id` | N:1 (0..1) | `SET NULL` | Mesajı gönderen kişi onaylı bir bayiyse firmasını bağlar; misafir gönderimlerinde boştur (0..1, SET NULL). |
| 7 | `ContactMessage.handledById` | `User.id` | N:1 (0..1) | `SET NULL` | İletişim talebini hangi satış personelinin veya yöneticinin ele aldığını gösterir (0..1, SET NULL). |
| 8 | `ContactMessage.userId` | `User.id` | N:1 (0..1) | `SET NULL` | Mesajı giriş yapmış bir kullanıcı gönderdiyse hesabına bağlar; misafirlerde boştur (0..1, SET NULL). |
| 9 | `Notification.actorId` | `User.id` | N:1 (0..1) | `SET NULL` | Bildirimi tetikleyen eylemi kimin yaptığını gösterir; sistem kaynaklı bildirimlerde boş olabilir (0..1, SET NULL). |
| 10 | `Notification.recipientId` | `User.id` | N:1 (1) | `CASCADE` | Bildirimin kime teslim edileceğini belirler (zorunlu 1). Kullanıcı silinirse kişisel bildirimleri de temizlenir (CASCADE). |
| 11 | `NotificationRead.userId` | `User.id` | N:1 (1) | `CASCADE` | Hangi kullanıcının hangi bildirimi okuduğunu tutar (zorunlu 1, CASCADE). |
| 12 | `Order.companyId` | `Company.id` | N:1 (1) | `RESTRICT` | Siparişin hangi bayi firmasına kesildiğini kilitler (zorunlu 1). Geçmiş siparişi olan firma muhasebe bütünlüğü gereği silinemez (RESTRICT). |
| 13 | `Order.userId` | `User.id` | N:1 (1) | `RESTRICT` | Firma içinde siparişi fiilen hangi yetkili kullanıcının verdiğini izler (zorunlu 1, RESTRICT). |
| 14 | `OrderEvent.actorId` | `User.id` | N:1 (0..1) | `SET NULL` | Sipariş durum geçişini kimin yaptığını gösterir (0..1, SET NULL). |
| 15 | `OrderEvent.orderId` | `Order.id` | N:1 (1) | `RESTRICT` | Durum olayının hangi siparişe ait olduğunu bağlar (1:N, zorunlu 1). Sipariş tarihçesi silinmesin diye RESTRICT korunur. |
| 16 | `OrderItem.orderId` | `Order.id` | N:1 (1) | `RESTRICT` | Sipariş kalemini ana siparişe bağlar (1:N, zorunlu 1, RESTRICT). |
| 17 | `OrderItem.productId` | `Product.id` | N:1 (1) | `RESTRICT` | Satın alınan kalemin katalogdaki hangi ana ürüne karşılık geldiğini izler (zorunlu 1, RESTRICT; sipariş geçmişi olan ürün fiziksel silinemez, isActive=false yapılır). |
| 18 | `OrderItem.variantId` | `Variant.id` | N:1 (0..1) | `SET NULL` | Ürün çok varyantlıysa hangi ölçünün (DN/diş) alındığını bağlar; tek varyantsız ürünlerde boştur (0..1, SET NULL). |
| 19 | `Payment.orderId` | `Order.id` | N:1 (1) | `RESTRICT` | Sipariş ile ödeme kaydını birebir (1:1, UQ) bağlar; tek siparişe yanlışlıkla iki aktif ödeme kaydı açılmasını şema düzeyinde önler (RESTRICT). |
| 20 | `Payment.verifiedById` | `User.id` | N:1 (0..1) | `SET NULL` | Havale dekontunu onaylayan veya reddeden satış personelini/yöneticiyi kaydeder (0..1, SET NULL). |
| 21 | `PaymentAttempt.paymentId` | `Payment.id` | N:1 (1) | `CASCADE` | Tek bir ödeme kaydına bağlı birden fazla 3D Secure kart denemesini tutar (1:N, CASCADE). |
| 22 | `PaymentProofBinary.paymentId` | `Payment.id` | 1:1 | `CASCADE` | Ödeme kaydı ile havale dekontunun ham BYTEA dosyasını 1:1 (PK=FK) ayırır; sipariş listesi sorgularında ağır dosya verisi çekilmez (CASCADE). |
| 23 | `Price.productId` | `Product.id` | N:1 (0..1) | `SET NULL` | Fiyat satırını doğrudan ana ürüne bağlar (varyantsız ürünlerde, 0..1, SET NULL). |
| 24 | `Price.variantId` | `Variant.id` | N:1 (0..1) | `SET NULL` | Fiyat satırını belirli bir teknik varyanta bağlar (varyant bazlı fiyatlandırmada, 0..1, SET NULL). |
| 25 | `PriceImportReceipt.actorId` | `User.id` | N:1 (1) | `RESTRICT` | Toplu CSV fiyat yüklemesini hangi yöneticinin onaylayıp uyguladığını izler (zorunlu 1, RESTRICT). |
| 26 | `Product.categoryId` | `Category.id` | N:1 (0..1) | `SET NULL` | Ürünü 31 kategoriden birine bağlar (0..1, SET NULL). |
| 27 | `ProductDoc.productId` | `Product.id` | N:1 (1) | `RESTRICT` | Ürüne ait teknik PDF föylerini bağlar (1:N, RESTRICT). |
| 28 | `ProductImage.productId` | `Product.id` | N:1 (1) | `RESTRICT` | Ürüne ait fotoğraf ve teknik çizimleri bağlar (1:N, RESTRICT). |
| 29 | `ProductNorm.normId` | `Norm.id` | N:1 (1) | `RESTRICT` | Çoktan çoğa (M:N) ürün-standart ara tablosunun standart tarafı (RESTRICT). |
| 30 | `ProductNorm.productId` | `Product.id` | N:1 (1) | `RESTRICT` | Çoktan çoğa (M:N) ürün-standart ara tablosunun ürün tarafı (RESTRICT). |
| 31 | `QuoteRequest.companyId` | `Company.id` | N:1 (0..1) | `SET NULL` | Teklif talebini gönderen onaylı bayi firmasını bağlar; misafirlerde boştur (0..1, SET NULL). |
| 32 | `QuoteRequest.handledById` | `User.id` | N:1 (0..1) | `SET NULL` | Teklif talebini yanıtlayan satış personelini/yöneticiyi kaydeder (0..1, SET NULL). |
| 33 | `QuoteRequest.userId` | `User.id` | N:1 (0..1) | `SET NULL` | Teklif talebini gönderen girişli kullanıcıyı bağlar (0..1, SET NULL). |
| 34 | `Refund.actorId` | `User.id` | N:1 (0..1) | `SET NULL` | İade işlemini başlatan veya onaylayan yetkiliyi kaydeder (0..1, SET NULL). |
| 35 | `Refund.paymentId` | `Payment.id` | N:1 (1) | `CASCADE` | İadenin hangi ödemeye ait olduğunu bağlar (1:N; kısmi iadeler desteklenir, CASCADE). |
| 36 | `Shipment.orderId` | `Order.id` | N:1 (1) | `CASCADE` | Sevkiyat/kargo kaydını siparişe bağlar (1:N; parçalı sevkiyat desteklenir, CASCADE). |
| 37 | `StaffProfile.createdById` | `User.id` | N:1 (0..1) | `SET NULL` | Satış personeli hesabını hangi yöneticinin oluşturduğunu izler (0..1, SET NULL). |
| 38 | `StaffProfile.userId` | `User.id` | 1:1 | `CASCADE` | Satış personeli profilini ilgili User kaydına birebir (1:1, PK=FK) bağlar (CASCADE). |
| 39 | `User.companyId` | `Company.id` | N:1 (0..1) | `SET NULL` | Kullanıcıyı bağlı olduğu firmaya (bayi veya merkez hq) bağlar (N:1; bir firmada birden fazla yetkili kullanıcı olabilir, 0..1, SET NULL). |
| 40 | `Variant.productId` | `Product.id` | N:1 (1) | `RESTRICT` | Her teknik varyantı (DN/diş/parça kodu) bağlı olduğu ana ürün serisine bağlar (1:N, RESTRICT). |

---

## 10. Güvenlik Mimarisi, 21 Bulgu ve 4 Katmanlı Test Stratejisi

### 10.1. Uygulanan Güvenlik Katmanları (Savunmada Gururla Anlatılacak Noktalar)
1. **Parola ve Hesap Numaralandırma Koruması:** Parolalar asenkron `scrypt` ile hash'lenir; kullanıcı bulunamasa bile sahte bir `DUMMY_PASSWORD_HASH` doğrulaması yapılarak zamanlama farkıyla e-posta tespiti (timing attack / account enumeration) önlenir. `PENDING` hesap bilgisi dahi ancak parola doğru girildikten sonra gösterilir.
2. **Anlık Oturum İptali (`securityStamp` + `tokenVersion` · `HYD-02`):** Her JWT çerezi, kullanıcının `(id, email, role, status, companyId, passwordHash, tokenVersion)` değerlerinin SHA-256 özetini taşır. Çıkışta, şifre değişiminde veya hesap askıya alındığında `tokenVersion` 1 artar; eski çerez o saniye geçersiz kalır.
3. **Rol Bazlı En Az Yetki (RBAC):** `STAFF` yalnızca `CUSTOMER` hesaplarını görebilir, başka personel veya admin PII verisi sunucudan hiç serileştirilmez; firma iskontoları (`discountPct`) `STAFF`'a sıfır maskelenir.
4. **CSRF ve Hız Sınırı (`hasTrustedMutationOrigin` + `authLimiter`):** Tüm yazma (`POST`/`PATCH`/`DELETE`) API uçları `Origin`/`Host` eşleşmesi doğrular ve IP + kullanıcı + global bazlı hız sınırından geçer (`HTTP 429`).
5. **Dosya Yükleme ve IDOR Koruması (`HYD-03`):** Dekont dosyaları `4 MB` akış sınırından ve hem MIME hem de **Magic Bytes** (gerçek dosya başlık baytları; ör. `.pdf` adıyla yüklenen metin/exe veya RIFF WAVE adıyla gelen sahte WEBP reddedilir!) kontrolünden geçip `PaymentProofBinary` (`BYTEA`) tablosuna yazılır. `/api/uploads/[name]` ucu dosyayı vermeden önce kullanıcının o siparişin sahibi veya aktif personel/admin olduğunu doğrular.
6. **Fiyat Sızıntısı ve Manipülasyon Koruması:** Katalog kartları misafirlere fiyat ve maliyet alanlarını JSON'dan tamamen temizleyerek (`productCardData`) döner. Sipariş oluştururken istemcinin gönderdiği fiyata asla güvenilmez; sunucu kendi hesaplar, fark varsa `HTTP 409 PRICE_CHANGED` döner.
7. **Çift Sipariş ve Replay Koruması (`F-18` & `HYD-06`):** Sipariş oluşturmada `Order.idempotencyKey` (UQ), toplu CSV fiyat yüklemede ise tek kullanımlık `PriceImportReceipt.jti` (PK) kullanılır.
8. **HTTP Güvenlik Başlıkları:** Üretimde sıkı `Content-Security-Policy` (script `unsafe-eval` yasaklı), `X-Content-Type-Options: nosniff`, `Cache-Control: private, no-store`, `Vary: Cookie`.

### 10.2. "Bu Testleri Nasıl Yaptınız?": 4 Katmanlı Test Yaklaşımı
1. **Otomatik Birim ve Entegrasyon Testleri (`115` çekirdek test · `npm test` / `tsx --test`):**
   - Tek komutla ~3,5 saniyede çalışan otomatik test dosyaları (`tests/codex/*.test.ts`, `tests/gravity/*.test.ts`).
   - **Somut 5 Test Örneği:**
     1. *Çift sipariş engeli:* Aynı `idempotencyKey` ile üst üste iki istek atıldığında ikinci sipariş oluşmaz, ilk sipariş döner; sepet değişmişse `409` reddedilir.
     2. *Best Price iskontosu:* Ürün iskontosu `%10`, firma iskontosu `%15` ise `%15` uygulanır; `%25` ise `%25` uygulanır (asla toplanıp `%35` yapılmaz).
     3. *Ödeme onaysız durum kilidi:* `Payment = AWAITING` veya `REJECTED` iken siparişi `CONFIRMED`/`PREPARING`/`SHIPPED` yapma girişimi `HTTP 409` alır; `PAID` siparişi doğrudan iptal girişimi de `409` alır.
     4. *Sahte dosya imzası (Magic Bytes):* `.pdf` veya `.webp` uzantılı ama içeriği sahte (ör. RIFF WAVE) dosya yüklemesi reddedilir.
     5. *Toplu CSV fiyat replay koruması:* Onaylanmış CSV fiyat dosyasının aynı `JTI` biletiyle ikinci kez uygulanması engellenir ve mevcut `costAmount` değerlerinin sıfırlanmadığı doğrulanır.
2. **Güvenlik Denetimi (`21 / 21` Bulgu Kapatıldı · Black Box & Gray Box):**
   - **Black Box:** Kodu bilmeden dışarıdan normal/saldırgan kullanıcı gibi kayıt, form, dosya yükleme, yetkisiz sayfa erişimi denemeleri.
   - **Gray Box:** API uçlarını, rol sınırlarını ve veri tabanı kilitlemesini bilerek eşzamanlı iptal/onay yarışı (`HYD-01`), IDOR dekont okuma, oturum diriltme (`HYD-02`), `NEW -> ARCHIVED` notsuz arşivleme (`HYD-15`) denemeleri. Kapatılan her açık kalıcı regresyon testine bağlandı.
3. **Gerçek Tarayıcı ve Performans Ölçümü (Playwright + Headless Chrome):**
   - Otomatik tarayıcı senaryolarıyla sayfa geçişleri, giriş akışları, sepet düzeni ve açılış hızı ölçüldü; ana sayfa açılışı **5,9 saniyeden 332 milisaniyeye** indirildi.
4. **Tip ve Üretim Derleme Kontrolü (`74 / 74` · `tsc --noEmit` + `next build`):**
   - 40 Türkçe/İngilizce sayfa rotası + 34 sunucu API ucunun tamamı tip kontrolünden ve Next.js üretim derlemesinden sıfır hatayla geçti.

---

## 11. Sahada Karşılaşılan Gerçek Mühendislik Sorunları ve Çözümleri

> [!example] Hoca "Projede en çok nerede zorlandınız, hangi bug'larla karşılaştınız?" diye sorarsa bu gerçek vakalardan 2-3 tanesini anlatmanız projeyi gerçekten kendinizin yönettiğini anında kanıtlar!

| # | Karşılaşılan Gerçek Sorun | Kök Neden | Mühendislik Çözümü |
|---|---|---|---|
| **1** | **Vercel'de yüklenen dekont ve PDF'ler kayboluyordu** | Vercel sunucusuz (serverless) dosya sistemi geçici ve salt okunurdur. | Dekont ve PDF'ler için 1:1 `PaymentProofBinary` ve `CatalogBinary` (`BYTEA`) tabloları açılıp dosyalar atomik olarak PostgreSQL'e taşındı. |
| **2** | **Ana sayfa ilk pilotta 5,9 sn sürüyordu** | Her istekte ağır katalog/kategori sorguları ve fazladan round-trip yapılıyordu. | `serverCache`, hedefli `select` sorguları ve indekslenmiş PostgreSQL sorgularıyla **332 ms**'ye düşürüldü. |
| **3** | **Sepete ürün ekledikten sonra iskonto tanımlanınca sepette görünmüyordu** | Sepet `localStorage`'da ekleme anındaki eski `unitPriceUsd` ile saklanıyordu; `/sepet` sunucudan tazelemiyordu. | `POST /api/cart/quote` ucu ve `useCartLivePrices` hook'u eklendi; `/sepet` ve `/odeme` açıldığında/odaklandığında güncel indirimli fiyatlar + tasarruf özeti anında senkronlanıyor. |
| **4** | **Tablette (`768px`) "Siparişler" ve "Sepetim" iç içe giriyordu** | Masaüstü yatay menüsü `768px` (`md:`) kırılımında açılıyordu ama logo + 6 link + sepet ~930 px tutuyordu; `flex-shrink: 0` ile taşıyordu. | Başlık kırılımı `1020px`'e çıkarıldı (`0-1019px` temiz mobil çekmece), `Sepetim` ayrık köşeden alınıp ince `|` ayırıcıyla navigasyonun yanına hizalandı. |
| **5** | **Hakkımızda sayfasındaki 3D dünya ara sıra donuyordu** | `IntersectionObserver` yüksek eşik değeri ve sürükleme sırasında `pointerup` kaçırıldığında `dragging` takılı kalıyordu. | `threshold: 0` + son kayıt kontrolü, `onLostPointerCapture` + `blur`/`visibilitychange` sıfırlaması ve `dt` tabanlı zaman animasyonu eklendi. |
| **6** | **Ham veride norm sütununa ürün açıklaması karışmıştı** | Eski siteden kazınan veride "BEYAZ RENKLİ", "SÜT TOZU" gibi metinler standart sanılmıştı. | Veri temizleme betiğiyle gerçek uluslararası standartlar (SAE/EN/DIN/ISO) ayıklanıp 92 temiz `Norm` + 604 `ProductNorm` kuruldu. |
| **7** | **Eşzamanlı iptal ve havale onayında `CANCELLED + PAID` riski (`HYD-01`)** | İki personel aynı siparişe aynı milisaniyede farklı işlem gönderebiliyordu. | Tek PostgreSQL transaction içinde koşullu güncelleme (`where: id + expectedStatus`) ve `HTTP 409` kilidi eklendi. |
| **8** | **Supabase Studio'da "Download PNG" 32 tablonun yarısını kesiyordu** | Supabase'in React Flow bileşeni `onlyRenderVisibleElements` + `minZoom: 0.8` + pencere boyutu kırpması kullanıyor. | Canlı PostgreSQL `pg_catalog` verisini doğrudan Supabase'in açık kaynaklı `@dagrejs/dagre` + `@xyflow/system` algoritmasıyla tam tuval boyutunda (`3192×14766 px`) PNG olarak çıkarıp sunumun 11. slaytına (`S` tuşuyla zoom/pan) gömdük. |

---

## 12. 16 Slaytlık Sunum, 20 Dakikalık Akış, Kısayollar ve 7 Dakikalık Canlı Demo

### 12.1. 4 Bloklu Konuşmacı Dağılımı ve 16 Slayt Haritası

| Blok | Konuşmacı | Slaytlar | Süre | Ana Konular |
|---|---|---|---|---|
| **Blok 1** | **Ayşe** | Slayt 1-5 | `00.00-04.10` | Açılış & 3D model, Turalı Group & Hydrointer, Problem & CEO talebi & 10.000 $ senaryosu, 4 temel fonksiyon & finans paneli, Çevik (Agile) geliştirme süreci |
| **Blok 2** | **Asmin** | Slayt 6-7 | `04.10-06.15` | **Yalnızca 2 analiz diyagramı:** DFD Seviye 0 Bağlam Diyagramı, UML Use Case (4 aktör, 19 senaryo, `include`/`extend`, kalıtım) |
| **Blok 3** | **Selim** | Slayt 8-10 | `06.15-08.50` | Teknoloji yığını & 4 katmanlı mimari, Sipariş & havale durum makinesi, Her şey ölçüldü (`115/115` test, `21/21` güvenlik, `74/74` üretim derlemesi, `332 ms`) |
| **Blok 4** | **Ayşe** | Slayt 11-16 + Demo | `08.50-20.00` | Veri tabanı & 12 tablo vektörel ERD (`M`/`E`/`S`), Öncesi-Sonrası, Faz 2 yol haritası, Yapay zekâ kullanımı (`%70`), Slayt 15 QR + 7 dk Canlı Demo (5. adımda Selim destek), Kapanış & Soru-Cevap |

### 12.2. Metin'in Sahne Kısayolları (`Hydrointer B2B Portalı.html`)
- **`→` / `←` / `Space`:** İleri / geri adım ve slayt geçişi
- **`M`:** Slayt 11'de **680 px dairesel büyüteç** aç/kapat
- **`E`:** Slayt 11'de **12 ana tablo vektörel ERD tam ekran & 4× zoom** aç/kapat
- **`S`:** **Gerçek 32 tabloluk Supabase ERD (`3192×14766 px`)** tam ekran aç/kapat (içinde `+` / `-` / `0` / çift tık / `Ctrl+Scroll` / sürükle-kaydır!)
- **`Q` / `G`:** Köşe QR / Tam ekran QR modalı (`hydrointer.vercel.app/tr`)
- **`L`:** Canlı site geçiş ekranını (`portalWarp`) aç/kapat
- **`O`:** 16 slaytlık genel bakış ızgarası (soru-cevapta saniyede istenen slayta atlamak için!)
- **`F`:** Tam ekran · **`N`:** Konuşmacı notları · **`B`:** Ekranı karart · **`ESC`:** Açık modalı/paneli kapat

### 12.3. 7 Dakikalık Sıfırdan Canlı Demo Akışı (`12.35-19.35`)

```mermaid
flowchart TD
    D1["1. Misafir Ekranı & Canlı Bayi Başvurusu (00.55 · Ayşe)<br/>Fiyatlar kapalı -> /tr/kayit -> Hoca/sınıftan isimle başvuru -> PENDING"]
    D2["2. Yönetici Onayı & Özel İskonto (00.55 · Ayşe)<br/>Gizli pencerede hazır Admin (/tr/admin/kullanicilar) -> Onayla + %15 iskonto"]
    D3["3. Yeni Bayiyle Giriş, USD->TL & Ürün Bulucu (01.10 · Ayşe)<br/>Net fiyatlar açılır -> TCMB kuru -> Teknik Ürün Bulucu + CSV Hızlı Sipariş"]
    D4["4. Sepet, Sipariş & Havale Dekontu (01.00 · Ayşe)<br/>Canlı iskonto sepette görünür -> Havale + <=4 MB PDF/PNG dekont -> Snapshot"]
    D5["5. Dekont Onayı & Durum Makinesi (01.00 · Selim)<br/>Ödeme onaysız ilerlememe (HTTP 409) -> Dekont Onayla -> Siparişi ilerlet"]
    D6["6. Otomatik Proforma PDF (00.35 · Ayşe)<br/>Yeni bayinin bilgileri, sabit kur ve iskontosuyla tek tık Proforma PDF"]
    D7["7. Yönetici Finans & AuditLog Paneli (01.25 · Ayşe)<br/>/tr/admin/finans canlı kâr/tahsilat + /tr/admin/kullanicilar AuditLog satırları"]

    D1 --> D2 --> D3 --> D4 --> D5 --> D6 --> D7
```

> [!tip] Canlı Demo Hazır Demo Hesapları (Hem `hydrointer.vercel.app` Hem `localhost:3000`)
> - **Yönetici (`ADMIN`):** `admin@hydrointer.demo` / `admin123`
> - **Satış Personeli (`STAFF`):** `personel@hydrointer.demo` / `personel123`
> - **Onaylı Bayi (`CUSTOMER`):** `musteri@hydrointer.demo` / `musteri123`
> - **Altın Hız Tüyosu:** Normal Chrome penceresinde **Misafir / Yeni Bayi**, ayrı **Gizli Pencere (Incognito)** içinde de önceden giriş yapılmış **Admin** oturumu hazır açık durursa giriş-çıkış süresi sıfıra iner!

---

## 13. Gelecek Yol Haritası (Faz 2) ve İade Mimarisi

### 13.1. Bilinçli Olarak Faz 2'ye Bırakılan 5 Entegrasyon
1. **Gerçek Banka 3D Secure Sanal POS (İyzico / PayTR / Banka POS):** Şirketin banka ve vergi sözleşmesi gerekiyor; veri tabanında `PaymentAttempt` ve `WebhookEvent` tabloları şimdiden hazır.
2. **GİB e-Fatura & ERP Stok Köprüsü:** Özel entegratör aboneliği ve mevcut ERP entegrasyon anahtarı gerekiyor.
3. **Canlı Kargo API Entegrasyonu:** Yurtiçi/Aras/DHL sözleşmesiyle otomatik takip numarası ve teslimat webhook'u.
4. **Kurumsal Alan Adından Otomatik E-posta (SPF/DKIM/DMARC):** Şirket DNS erişimiyle sipariş/onay e-postaları.
5. **Redis + Saha Mobil Uygulaması:** Yüksek trafikte dağıtık önbellek/hız sınırı ve saha satış ekipleri için mobil paket.

### 13.2. Geleceğe Hazır İade Mimarisi (RMA + Refund)
Ödemesi onaylanmış (`PAID`) siparişlerde doğrudan iptal (`CANCELLED`) yasaktır. İade süreci iki katmanlı tasarlanmıştır:
- **RMA (İade Talebi & Fiziksel Teslim Alma):** Bayi belirli kalem ve adet için kısmi veya tam iade talebi açar -> satış ekibi inceler -> ürün depoya ulaşınca kalite kontrol onaylanır.
- **Mali İade (`Refund` tablosu):** Ödeme yöntemine göre esnek çalışır:
  - *Havale / FAST / SWIFT:* İade dekontu ve banka referansıyla `Refund` kaydı kapatılır.
  - *3D Secure Kredi Kartı (Faz 2):* Ödeme sağlayıcı API'sine `idempotencyKey` ile kısmi/tam iade çağrısı atılır, banka sonucu `WebhookEvent` üzerinden doğrulanır.
  - *Açık Hesap / Cari (Faz 2):* Alacak dekontu (credit note) olarak firma bakiyesine işlenir.

---

## 14. Hoca Soru-Cevap Bankası (Açılır-Kapanır Flashcard'lar)

> [!tip] Nasıl Çalışılır?
> Obsidian'da aşağıdaki her soruya dokununca cevabı açılır. Yolda okurken önce cevabı zihninden verip sonra kutuyu açarak kendini test edebilirsin.

### A. İşletme, Ekonomi ve Kapsam Soruları

> [!question]- 1. Neden hazır bir e-ticaret paketi (Shopify, Ticimax, WooCommerce) kurmadınız da sıfırdan yazdınız?
> Hazır paketler perakende (B2C) için tasarlanmıştır; aylık lisans/komisyon alırlar ve B2B kurallarını (kapalı fiyat, firma bazlı net iskonto vs ürün iskontosu kıyası, 2.090 teknik varyant + uluslararası norm ilişkisi, ödeme onaysız kargo kilidi, ham BYTEA dekont saklama, kâr marjı hesaplayan finans paneli) eklentisiz desteklemezler. Özel mimariyle %0 aracı komisyonu ve %100 veri/süreç mülkiyeti sağladık.

> [!question]- 2. "Komisyon %0" diyorsunuz, havalede hiç mi masraf yok?
> Aracı pazaryeri komisyonu (%15-25) sıfırdır. Doğrudan banka havalesinde çok küçük sabit EFT/SWIFT banka masrafı olabilir; ancak 10.000 $'lık siparişte 2.000 $ pazaryeri kesintisi ve 60 gün vade yükü tamamen ortadan kalkar.

> [!question]- 3. Ana fiyatlarınız neden TL değil de USD? Kur değişince eski siparişler bozulmuyor mu?
> Hydrointer ihracat odaklı, Çin/Tayvan tedarikli ve Avrupa dağıtımlı bir sanayi grubu; hammadde maliyetleri uluslararası piyasada dolar bazlı. 2.370 fiyatın tamamını USD bazlı tutarak tek listeden güncel TCMB kuruyla hem TRY hem EUR hesaplıyoruz. Sipariş kesildiği anda o anki kur (`Order.fxRate`) ve fiyat (`OrderItem.unitPrice`) siparişe kilitlendiği için kur ertesi gün değişse bile eski siparişin tutarı asla değişmez.

> [!question]- 4. Kuru nereden çekiyorsunuz? EVDS API anahtarı mı kullandınız?
> Hayır, EVDS anahtarı gerektirmeyen resmi **TCMB günlük bülten XML'ini (`https://www.tcmb.gov.tr/kurlar/today.xml`)** birincil kaynak olarak çekiyoruz (`(ForexBuying + ForexSelling) / 2`, 3 sn timeout). TCMB yanıt vermezse sistem otomatik **`open.er-api.com/v6/latest/USD`** yedeğine düşüyor ve kurları PostgreSQL `ExchangeRate` tablosunda önbellekliyor. Hafta sonu veya dış servis kesintisinde son bilinen geçerli kur korunuyor.

> [!question]- 5. Şirket bu sistemi canlıda kullanıyor mu, ne zaman geçecek?
> Teknik olarak v1.0 portalımız `hydrointer.vercel.app` üzerinde canlı bulutta eksiksiz çalışıyor. Şirketin gerçek ticari operasyonuna geçişi için vergi, banka sanal POS ve GİB e-Fatura entegratör sözleşmeleri tarafında görüşmeler sürüyor.

> [!question]- 6. Yapay zekâdan ne kadar faydalandınız? Kodu tamamen yapay zekâya mı yazdırdınız?
> Kodlama ve üretim hızlandırmada yaklaşık **%70** oranında yapay zekâ desteği kullandık ama kontrol baştan sona bizdeydi. İşletme analizini biz yaptık, 32 tabloluk veri tabanı şemasına ve iş kurallarına biz karar verdik; teknoloji seçiminde danıştık ama körü körüne uymadık, ihtiyacımıza göre eledik. Yapay zekâya ne üreteceğini adım adım biz tarif ettik, güvenlik sınırlarını biz çizdik ve 115 otomatik test + 21 güvenlik denetimiyle her satırı doğruladık.

### B. Sistem Analizi ve Diyagram Soruları

> [!question]- 7. DFD ile Use Case arasındaki fark nedir? Neden DFD Seviye 0 koydunuz?
> DFD *verinin* sistem ile dış varlıklar arasındaki akışını gösterir; Use Case ise *hangi aktörün hangi işlevi* kullanabildiğini gösterir. Sunumda karmaşayı önlemek için dış sınırları net gösteren Seviye 0 Bağlam Diyagramını kullandık; istenirse Seviye 1 (5 alt süreç + 5 veri deposu) detayını da sözlü olarak açabiliriz.

> [!question]- 8. Use Case'te `«include»` ile `«extend»` arasındaki fark nedir?
> `«include»` zorunlu alt adımdır, ana senaryo her çalıştığında mutlaka çalışır (ör. sipariş verince fiyat/kur sabitleme ve bildirim üretimi; personel/admin mutasyonlarında `AuditLog` yazılması). `«extend»` ise isteğe bağlı uzantıdır (ör. bayi isterse CSV yükleyebilir, havale seçerse dekont ekleyebilir).

> [!question]- 9. Use Case'te neden Onaylı Bayi'den Misafir'e kalıtım oku yok da Admin'den Satış Personeli'ne var?
> Çünkü kalıtım (`A ──▷ B`) A'nın B'nin *tüm* yetkilerini devralması demektir. Misafirin yaptığı "Bayi Kayıt Başvurusu" (`/tr/kayit`) giriş yapmış Onaylı Bayi'ye kapalıdır (otomatik `/hesap`'a yönlendirilir). Buna karşılık Admin, Satış Personeli'nin 4 operasyon yetkisinin tamamını eksiksiz devralıp üstüne kendi yönetim yetkilerini ekler; bu yüzden gerçek UML kalıtımı yalnızca `Admin ──▷ Satış Personeli` arasındadır.

> [!question]- 10. Finans Paneli ve AuditLog izleme ekranları neden `AuditLog` üretmiyor?
> Çünkü bunlar salt okunur (`GET`) raporlama ekranlarıdır, veri tabanında herhangi bir kayıt değiştirmezler. `AuditLog` yalnızca veri değiştiren kritik operasyonlarda (bayi onayı, dekont onayı, sipariş durumu, teklif yanıtı, iskonto, toplu fiyat yükleme, hesap askıya alma/geri yükleme) yazılır.

### C. Teknoloji ve Mimari Soruları

> [!question]- 11. Next.js'in düz React veya klasik HTML/JS'ten farkı ne?
> Düz React yalnızca tarayıcıda çalışır ve ayrı bir backend sunucusu gerektirir. Next.js sayfaları sunucuda hızlıca hazırlayıp (SSR/RSC) hem ön yüzü hem 35+ sunucu API ucunu tek TypeScript projesinde birleştirir.

> [!question]- 12. Tailwind CSS'in normal CSS'ten farkı ne?
> Normal CSS'te ayrı stil dosyaları büyüdükçe sınıf isimleri çakışır ve tutarlılık bozulur. Tailwind sabit renk/boşluk ölçeğine sahip yardımcı sınıflarla doğrudan bileşen içinde çalışır; mobil-tablet-masaüstü uyumunu çakışma olmadan çok daha hızlı ve düzenli kurmamızı sağlar.

> [!question]- 13. Prisma ORM yerine ham SQL yazsaydınız ne olurdu?
> Ham SQL'de sütun adı hataları derleme sırasında değil ancak çalışma zamanında sistem çökünce fark edilir ve parametresiz yazılırsa SQL enjeksiyonu riski doğar. Prisma tip güvenli ve parametreli sorgular üretir; ayrıca yerel SQLite'tan bulut PostgreSQL'e sorgu bozmadan geçmemizi sağladı.

> [!question]- 14. Neden NoSQL (MongoDB) yerine PostgreSQL seçtiniz?
> B2B sipariş, ödeme, iskonto ve muhasebe verilerinde sıkı ilişkisel bütünlük (`FK`), atomik çoklu tablo işlemleri (`ACID transaction`) ve kuruş kaybı yapmayan kesin ondalık (`Decimal`) hesabı şarttır. PostgreSQL bunları veri tabanı motoru düzeyinde garanti eder.

> [!question]- 15. Neden önce SQLite ile başlayıp sonra PostgreSQL'e geçtiniz?
> Çevik (Agile) yaklaşımla ilk hafta sıfır sunucu kurulumuyla hızlı prototip (v0.1) çıkarıp iş kurallarını erkenden test etmek için SQLite kullandık. Canlı yayında çoklu eşzamanlı kullanıcı, transaction kilitleme ve bulut yedeklilik için Prisma üzerinden Supabase PostgreSQL 17.12'ye geçtik.

> [!question]- 16. Faz 2'deki Redis ve Webhook tam olarak nedir?
> **Redis**, veriyi diske yazan normal veri tabanından farklı olarak sık erişilen verileri ve hız sınırlarını doğrudan RAM'de tutup milisaniyede yanıt veren bellek önbelleğidir. **Webhook** ise bizim bankaya sürekli "ödeme geldi mi?" diye sormamız (polling) yerine, banka işlem bittiği anda sonucu arka planda otomatik olarak sistemimize bildirdiği geri çağrı kapısıdır.

### D. Veri Tabanı ve İlişkiler Soruları (ERD Savunması)

> [!question]- 17. 3NF nedir, şemanızda 3NF'yi nerede ve neden bilerek esnettiniz?
> 3NF veri tekrarını ve güncelleme anomalilerini önler (her bilgi tek tabloda tutulur). Şemamızın geneli 3NF'dir; yalnızca `Order` ve `OrderItem` satırlarında sipariş anındaki ürün adı, SKU, net fiyat, maliyet, TCMB kuru ve adresi kopyalayarak (snapshot) bilinçli denormalizasyon yaptık. Böylece yarın ürün fiyatı veya kur değişse bile geçmiş faturalar ve kâr marjı raporu asla bozulmaz.

> [!question]- 18. Bir siparişin neden birden fazla ödemesi olamıyor? Bunu nasıl garanti ettiniz?
> `Payment.orderId` sütunu üzerinde veri tabanı düzeyinde **tekillik kısıtlaması (`UNIQUE`)** var. Bu sayede `Order` ile `Payment` arasında zorunlu **1:1** ilişki oluşur; kod hatası olsa bile PostgreSQL aynı siparişe ikinci `Payment` satırı yazılmasını reddeder. (Faz 2'de birden fazla kart denemesi gerekirse alt tablo olan `PaymentAttempt` 1:N çalışır.)

> [!question]- 19. Ürünlerle uluslararası standartlar (Norm) arasındaki ilişki neden ara tabloyla (`ProductNorm`) kuruldu?
> Bir hidrolik hortum birden çok standarda (ör. hem SAE 100 R2AT hem EN 853 2SN) uyabilir, bir standart da onlarca farklı üründe geçerli olabilir. İlişkisel veri tabanında bu **çoktan çoğa (M:N)** ilişki iki 1:N bağlantıya bölünerek saf ara tablo (`ProductNorm`, bileşik PK: `productId + normId`) ile çözülür.

> [!question]- 20. Alt kategorileri nasıl tutuyorsunuz?
> `Category` tablosunda kendi `id` alanına bağlanan **`parentId` (self-referencing FK)** sütunu var. `parentId` boşsa kök kategori, doluysa ilgili üst kategorinin alt dalıdır; böylece yeni tablo açmadan sınırsız derinlikte ağaç kurulur.

> [!question]- 21. Havale dekontları ve PDF kataloglar neden diske değil `BYTEA` olarak veri tabanına yazılıyor?
> Vercel sunucusuz (serverless) mimaride yerel disk geçici ve salt okunurdur; diske yazılan dosya bir sonraki istekte kaybolur. Dekontları `PaymentProofBinary` (1:1) ve katalogları `CatalogBinary` (1:1) tablolarında `BYTEA` olarak saklayarak hem kalıcılık sağladık hem de liste sorgularının ağır dosya verisini gereksiz yere okumasını engelledik.

> [!question]- 22. Fiyatlar gerçek mi, firma gerçek fiyat listesini verince eski fiyatlar ne olacak?
> Şeffaflık gereği mevcut 2.370 fiyat pazar araştırmasına dayalı temsili fiyatlardır ve `Price.isSymbolic` bayrağıyla işaretlidir. Firma gerçek listeyi verdiğinde eski satırlar silinmez; yeni tarihli (`validFrom`) satırlar eklenerek hem fiyat tarihçesi korunur hem de mevcut sipariş snapshot'ları hiç etkilenmez.

> [!question]- 23. Bir firmayı veya ürünü silmeye kalkarsak geçmiş siparişler ne olur?
> `Order.companyId`, `Order.userId`, `OrderItem.productId`, `AuditLog.actorId` gibi finansal ve denetim bağlantılarında **`ON DELETE RESTRICT`** tanımlıdır. Yani geçmiş siparişi olan bir firma, ürün veya denetim izi olan kullanıcı fiziksel olarak silinemez; yazılımda pasife çekilir (`isActive = false` veya `status = SUSPENDED/REMOVED`).

> [!question]- 24. Bir bayinin birden fazla çalışanı veya birden fazla sevkiyatı olabilir mi?
> Evet. `Company -> User` ilişkisi **1:N** olduğu için aynı firmanın birden fazla satın alma yetkilisi kendi e-postasıyla girip firmanın ortak iskontosunu kullanabilir. Benzer şekilde `Order -> Shipment` ilişkisi **1:N** olduğu için büyük bir toptan sipariş parçalı olarak birden fazla kargo/takip numarasıyla sevk edilebilir.

### E. Durum Makinesi, Güvenlik ve Test Soruları

> [!question]- 25. Bayi sipariş tuşuna internet yavaşlayınca iki kez basarsa çift sipariş olur mu?
> Hayır. İstemci sepet ve oturum için tekil bir **`Idempotency-Key`** üretir ve `Order.idempotencyKey` alanında benzersizlik kısıtlaması (`UQ`) vardır. Aynı istek tekrar gelirse yeni sipariş açılmaz, ilk oluşturulan sipariş güvenle döndürülür.

> [!question]- 26. İki satış personeli aynı anda aynı siparişi onaylarsa veya biri iptal ederken diğeri onaylarsa ne olur?
> Tüm durum ve ödeme geçişleri PostgreSQL transaction içinde koşullu güncellemeyle (`where: id + expectedStatus`) yapılır. İlk istek kazanır, milisaniye sonra gelen ikinci istek **`HTTP 409 Conflict`** (çakışma) hatasıyla durdurulur. `CANCELLED + PAID` çelişkisi asla oluşamaz.

> [!question]- 27. Ödeme onaylanmadan personel yanlışlıkla siparişi "Kargoda" yapabilir mi?
> Hayır. Durum makinesi (`order-workflow.ts`) serbest açılır liste gibi çalışmaz; `Payment.status === "PAID"` olmadan `CONFIRMED`, `PREPARING` veya `SHIPPED` geçişini sunucu `HTTP 409` ile reddeder. Aynı şekilde ödemesi onaylanmış bir siparişin doğrudan iptaline de izin vermez.

> [!question]- 28. Kullanıcı hesabı askıya alındığında elindeki eski oturum çereziyle işlem yapmaya devam edebilir mi?
> Hayır. Askıya alma, kaldırma veya çıkış anında veri tabanındaki **`User.tokenVersion`** değeri 1 artar. Her istekte JWT içindeki `securityStamp` canlı kayıtla karşılaştırıldığı için eski çerez o saniye geçersiz kalır.

> [!question]- 29. Başka bir bayi URL'deki dekont adını veya sipariş ID'sini değiştirip başkasının faturasını/dekontunu görebilir mi (IDOR)?
> Hayır. Hem `/api/orders/[id]/proforma` hem `/api/uploads/[name]` uçları dosyayı okumadan önce oturum sahibinin ya o siparişin bağlı olduğu `companyId` kullanıcısı ya da aktif `STAFF`/`ADMIN` olduğunu sunucuda doğrular; yetkisiz denemelere `403/404` döner.

> [!question]- 30. Kötü niyetli biri `.exe` dosyasının adını `.pdf` yapıp dekont diye yükleyebilir mi?
> Hayır. Yükleme ucu dosya uzantısına güvenmez; `4 MB` akış sınırından sonra dosyanın ilk baytlarını (**Magic Bytes** / gerçek dosya imzası, ör. `%PDF-`, PNG/JPEG/WEBP başlıkları) doğrular ve eşleşmeyen dosyayı reddeder.

> [!question]- 31. "115 otomatik test" ve "74 üretim derlemesi" tam olarak ne demek? Testleri nasıl yaptınız?
> 115 otomatik test, `npm test` (`tsx --test`) ile tek komutla ~4 saniyede çalışan ve çift sipariş engeli, Best Price iskonto, ödeme onaysız kargo kilidi, Magic Bytes dosya kontrolü, CSV fiyat JTI kilidi gibi 115 kritik iş/güvenlik kuralını doğrulayan kod testleridir. 74 üretim derlemesi ise 40 Türkçe-İngilizce sayfa ve 34 sunucu API ucunun tamamının `tsc` tip kontrolü ve `next build` paketlemesinden sıfır hatayla geçtiğini gösterir. Ayrıca Playwright ile gerçek Chrome'da hız (`5,9 sn -> 332 ms`) ve ekran akışlarını, Black/Gray box testlerle de 21 güvenlik bulgusunu doğruladık.

---

*Son güncelleme: 02.12.2026 · Kaynak: Canlı Supabase PostgreSQL 17.12 şeması ve Hydrointer B2B Portalı v1.0 kaynak kodu.*
