# Kadro, Mürettebat ve Maaş

Kaynak kümesi: `CREW LIST 23.09.2026.XLSX` · `ENGINE KADRO 2025.xlsx` · `26 ENGINE Winter Crew List.xlsx` · `ENGINE WINTER LIST 2026.XLSX` · `2025-26 DECK KIŞ DÖNEMİ MAAŞ LİSTESİ.xlsx` · `2025-26 ENGINE KIŞ DÖNEMİ MAAŞ LİSTESİ.xlsx`

> **Kişisel veri uyarısı:** `CREW LIST 23.09.2026.XLSX` gerçek mürettebat adları, doğum tarihleri, pasaport no/süresi, denizcilik cüzdanı no/süresi ve T.C. Kimlik No içerir. Bu alanlar **bilinçli olarak bağlama kopyalanmamıştır** ve kaynak dosyada kalır. Aşağıdaki tüm sayılar toplu/istatistiksel düzeydedir.

> **Yöntem notu:** Crew List çıkarımı 4 sayfada satır 120'de kesilmiş (`Crew Data` 520→120, `IMO Crew List` 495→120, `Anex Crew list` 454→120, `Contract exp` 409→120). Toplam ~1.398 satır metinde yoktur. 120 satırın altındaki sayfalar tamdır.

## Genel Crew List (23.09.2026) — 24 sayfa

| Sayfa | Boyut | İçerik | Durum |
|---|---|---|---|
| `Crew Data` | 520×109 | Ana mürettebat veri tabanı (32 sütun) | **Kesik (satır 120)** |
| `IMO Crew List` | 495×24 | Resmi IMO mürettebat listesi | **Kesik** |
| `Anex Crew list` | 454×21 | Ek liste + departman alt toplamları | **Kesik** |
| `Nationalities` | 43×10 | Uyruk sayacı (26 ülke) + cinsiyet, toplam **304** | Tam |
| `Crew Strenght` | 16×3 | Departman bazlı mevcut kadro, toplam **304** | Tam |
| `Contract exp` | 409×19 | Sözleşme başlangıç/bitiş, Min/Max | **Kesik** |
| `Cabins` | 53×16 | Kabin doluluk durumu + 31 isimlik efsane listesi | Tam — **efsane kalıntısı** |
| `Cabin Label Full` / `Cabin Label Single` | 97×12 / 25×12 | Kabin etiketi blokları (24 ve 12 bloklu iki sürüm) | Tam |
| `Turkish Crew ID` | 40×6 | T.C. Kimlik No listesi — 13 kişi | Tam — **kişisel veri, kopyalanmadı** |
| `Temperature check` | 64×15 | Mürettebat vardiya/ateş kontrolü — kolon tarihleri **2021-07-24 … 2021-08-04** | Tam — **eski şablon** |
| `IMO Crew List (2)` | 72×9 | Boş form — tarih `2021-07-18`, port `0`, `#REF!` | Tam (boş form) |
| `IMO Passenger list` | 36×53 | Boş yolcu listesi formu (IMO FAL Form 6) | Tam (boş) |
| `Crew Confirmation` / `Crew Confirmation Deck` | 64×8 / 55×8 | "Safe Working Practice – Mooring Operations" onay formu — **10'ar kişi**, tüm tarih/imza boş | Tam |
| `Crew Cash Advance` | 64×12 | Nakit avans talep formu, "Amount in USD" | Tam — **başlıklar boş** |
| `Crew Change` | 37×22 | Sign-on/off formu | Tam — **veri satırı yok** |
| `Rotation Plan` | 100×11 | Rotasyon planı | Tam — **yalnız 1 satır dolu** |
| `Crew effects` | 75×8 | Eşya beyan formu | Tam — **kalıp isimler** |
| `Key log` / `NIL List` | 53×6 / 19×9 | Anahtar teslim / NIL beyan formu | Tam — boş şablon |
| `Sheet2` | 20×4 | Disembarkasyon günlük programı (15:00–16:30) | Tam |

## Manning özeti — departman bazında

**Kaynak: `Crew Strenght` (tam sayfa, 23.09.2026)**

| Departman | Toplam |
|---|---|
| DECK DEPT | 48 |
| ENGINE DEPT | 46 |
| HOTEL ADMINISTRATION | 15 |
| PROVISION | 4 |
| GALLEY | 57 |
| HOUSE KEEPING | 59 |
| F&B DEPT | 48 |
| ENTERTAINMENT | 19 |
| TOURS | 3 |
| SPA | 3 |
| CASINO | 0 |
| SUPERNUMERARY | 2 |
| **GENEL TOPLAM** | **304** |

**Kaynak: `Crew Data` görünür 108 satır** — DECK 48 (12 subay / 36 rüsubaş) · ENGINE 46 (19 / 27) · HOTEL & ADMIN 12 (7 / 5) · TWENTY9 2 (0 / 2) → **TOPLAM 108 (38 subay / 70 rüsubaş)**
*Dosyada "Subay / Rüsubaş / Diğer" sınıflandırma kolonu **yoktur**; bu sayılar rütbe adlarından türetilmiştir. `Crew Strenght`'teki 12 departmanın tamamı `Crew Data`'nın kesik kısmında; `TWENTY9` departmanı `Crew Strenght` listesinde yok.*

## Rütbe kırılımı (görünür 108 satır)

**DECK (48):** MASTER 1 · STAFF CAPTAIN 1 · SAFETY OFFICER 1 · CHIEF OFFICER 1 · 2ND OFFICER 3 · 3RD OFFICER 1 · TRAINEE OFFICER 1 · DECK CADET 6 · BOSUN 1 · DEPUTY BOSUN 1 · ABLE SEAMAN 8 · ORDINARY SEAMAN 3 · CARPENTER 3 · TILER 1 · CHIEF FIRE PATROL 1 · AB FIRE PATROL 3 · ENVIRONMENTAL OPERATOR 3 · CHIEF SECURITY 1 · DEPUTY CHIEF SECURITY OFFICER 1 · SECURITY GUARD 5 · DOCTOR 1 · NURSE 1

**ENGINE (46):** CHIEF ENGINEER 1 · STAFF CHIEF ENGINEER 1 · HOTEL ENGINEER 1 · 1ST ENGINEER 1 · 2ND ENGINEER 3 · 3RD ENGINEER 3 · ENGINE CADET 5 · DECK MECHANIC 2 · ENGINE MECHANIC 3 · AC ENGINEER 1 · AC MECHANIC 3 · FITTER 2 · CHIEF PLUMBER 1 · PLUMBER 3 · CHIEF ELECTRICIAN 1 · 1ST ELECTRICIAN 1 · 2ND ELECTRICIAN 1 · 3RD ELECTRICIAN 1 · ETO 1 · ETO CADET 2 · DONKEY MAN 1 · **IT MANAGER 1** · IT SUPERVISOR 1 · ELEVATOR TECHNICIAN 1 · MOTORMAN 3 · WIPER 2

**HOTEL & ADMIN (12):** HOTEL OPERATION DIRECTOR 1 · HOTEL FINANCIAL DIRECTOR 1 · ASSISTANT OPERATION MANAGER 1 · FRONT OFFICE MANAGER 1 · CREW PURSER 1 · FRONT OFFICE SUPERVISOR 1 · ASSISTANT ADMIN 1 · RECEPTIONIST 4 · SANITATION OFFICER 1

**TWENTY9 (2):** TWENTY9 CASHIER 1 · TWENTY9 SLOT 1

## Uyruk dağılımı (tam sayfa, toplam 304)

| Uyruk | Adet | | Uyruk | Adet |
|---|---|---|---|---|
| **INDONESIA** | **128** | | GREECE | 3 |
| **TURKIYE** | **123** | | AZERBAIJAN · BULGARIA · KYRGYZSTAN · MAURITIUS · MONTENEGRO · TUNISIA · UZBEKISTAN | 1'er |
| **INDIA** | **27** | | BELGIEM · BELARUS · BRAZIL · GERMANY · GEORGIA · GHANA · KAZAKHSTAN · ROMANIA · RUSSIA · SERBIA · USA | 0 |
| CUBA | 6 | | | |
| EGYPT · UKRAINE | 5'er | | | |

**Cinsiyet:** F 43 / M 261 / Toplam 304. **19 uyruk, 42,1 % Endonezya, 40,5 % Türkiye, 8,9 % Hindistan.**

## İzlenen belge alanları (görünür 108 satır)

| Alan | Durum |
|---|---|
| `Passport No.` / `Issue Dt.` / `Exp. Date` | 108/108 dolu |
| `Crew ID` | 108/108 dolu, tekrar yok |
| `SB No.` (Seaman's Book) | **3 boş**: IT SUPERVISOR, ELEVATOR TECHNICIAN, ASSISTANT OPERATION MANAGER |
| `SB Exp. Date` | **3 boş** (aynı 3 kişi) |
| `STCW` (bayrak endosmanı) | 108/108 dolu — **107 "YES", 1 "NO"** (ELEVATOR TECHNICIAN) |
| `TURKISH SEAMANS BOOK` | 39 dolu (36 "X"), 69 boş |
| `COMPETANCE CODE'S` | 105 dolu, **20 farklı Y-kodu**: Y001(8), Y002(7), Y004(7), Y006(10), Y007(1), Y009(20), Y010(17), Y013(1), Y027(1), Y028(3), Y029(1), Y035(1), Y036(1), Y038(1), Y039(1), Y041(5), Y042(4), Y043(3), Y046(1), Y059(12) |
| `DUTY CODES` | 105 dolu, **17 farklı kod**: 10,11,12,13,16,17,18,22,26,27,29(32),30(17),32(10),33(7),34,35,37 |
| `Medicals` | 107 dolu, **1 boş** (SECURITY GUARD) |
| `Turkish ID` | 51 dolu, 57 boş (Türk olmayanlar için normal) |
| `Full name` / `DOB` / `POB` | 108/108 dolu |

**Dosyada uyarı bayrağı, son kullanma uyarısı veya SKAN/St. Kitts & Nevis endosmanı kolonu YOKTUR.** Aşağıdaki bulgular tarih karşılaştırmasıyla türetilmiştir.

### Türetilmiş geçerlilik bulguları (referans 23.09.2026)

- **Süresi geçmiş denizcilik cüzdanı: 1** — WIPER, SB Exp 08.06.2026
- **Geçersiz tarih: 1** — SECURITY GUARD, SB Exp "17.16.2029" (ay 16 → geçersiz)
- **31.03.2027'ye kadar biten pasaportlar: 5** — CHIEF PLUMBER 06.12.2026 · AB FIRE PATROL 30.12.2026 · CHIEF ELECTRICIAN 07.02.2027 · SECURITY GUARD 26.03.2027 · DECK CADET 05.01.2027
- **31.03.2027'ye kadar biten SB'ler: 5** — 16.02.2027 · 17.01.2027 · 14.03.2027 · 26.12.2026 · 22.12.2026
- **SB Exp = "UNLIMITED"** (metinsel değer, tarih değil): 3 kişi (Master, Chief Engineer, IT Manager)
- **Minimum yaş:** görünür 108'de 18 altı **yok** (en genç 19). **ENGINE CADET DOB 17.08.1933 → 93 yaş: kayıt giriş hatası**
- **Yazılı hata:** RECEPTIONIST, Passport Issue Dt = Passport Exp = 12.09.2033

## Sözleşme ve rotasyon

| Alan | Durum |
|---|---|
| `Date Sign On` | 108/108 dolu — en yeni 21.09.2026 (Chief Engineer) ve 20.09.2026 (×2) |
| `Place Sign On` | 108/108 dolu — **ÇEŞME 89, YALOVA 17, RHODES 2** |
| `Contract start` | 108/108 dolu |
| `Contract Length` | 108/108 dolu — **tümünde "3"** (ay cinsinden olduğu **dosyada belirtilmemiş**) |
| `Contract Min` / `Max` | 108/108 dolu — genellikle başlangıç + 2 ay / + 4 ay |
| `Rotation Plan` | **Yalnız 1 satır dolu**: Master, Yunanistan, 31.01.2026, RHODES, PLANNED DATE SIGN OFF **boş**. Kalan 303 kişi için plan satırı yok |
| `Crew Change` | Kolonlar tanımlı, **hiç veri satırı yok** |

**Sözleşme tutarsızlıkları:**
- **10 kişinin `Contract Max` tarihi 23.09.2026'dan önce geçmiş** (en faz tarihi dolmuş)
- **13 kişide `Contract start` < `Date Sign On`** (en uç: 20.09.2026 imza / 11.06.2026 başlangıç)
- **1 satır tüm dosyadan 2 yıl sapmış** — ABLE SEAMAN: Contract start 02.07.2028, Min 02.09.2028, Max 02.11.2028 (muhtemelen 2026 yazım hatası)

## Engine kadro ve maaş listeleri

| Dosya | Pozisyon | Toplam | Kolon başlığı |
|---|---|---|---|
| `ENGINE KADRO 2025.xlsx` | **39** | **123.550** | `Salary` |
| `26 ENGINE Winter Crew List.xlsx` (2026) | **22** | **55.600** | `Monthly 'First Contract Salary 2026` |
| `ENGINE WINTER LIST 2026` → MEVCUT | **21** (4'ü 0 ücretli) | **36.450** | `Monthly 'First Contract Salary 2026` |
| `2025-26 ENGINE KIŞ MAAŞ LİSTESİ` | **19** | **53.100** | `Monthly 'First Contract Salary **2024**` ← dosya adı 2025-26 |
| `ENGINE WINTER LIST 2026` → Bonus List | **16 + 6** toplu | 2.400 + 600 = **3.000** | `Bonus` / `Durumu` (İNDİ / GEMİDE) |
| `2025-26 DECK KIŞ MAAŞ LİSTESİ` | **21** | **44.000** | `LAID UP SALARY` |

**Para birimi hiçbir maaş dosyasında belirtilmemiş.** (Dosyalardaki tek para birimi ipucu, `Crew Cash Advance` formundaki "Amount in USD" alanıdır — ücret listeleriyle ilgisi yoktur.)

### ENGINE KADRO 2025 (39 pozisyon, toplam 123.550)

Chief Engineer 12.500 · Staff Engineer 8.500 · Hotel Engineer 6.500 · 1st Engineer 6.500 · 2nd Engineer 4.500 ×3 · 3rd Engineer 3.500 ×3 · Chief Electrician 6.750 · ETO 6.000 · 1st Electrician 5.250 · 2nd Electrician 3.750 · Elevator Technician 3.250 · Asst Electrician 1.300 ×2 · Cadet for Engine Store Keeper 500 · Cadet for Engine 250/250/500/250 · Donkey Man 2.750 · Deck Fitter 2.500 · Engine Fitter 2.500 · A/C Engineer 5.000 · A/C Mechanic 1.800 ×2 · Engine Mechanic 1.900 ×2 · Deck Mechanic 1.900 · Motorman 1.800 ×3 · Chf Plumber 2.250 · Plumber 1.750 ×2 · Wiper 1.500 ×2

### 2025-26 DECK KIŞ (21 pozisyon, toplam 44.000)

MASTER 8.000 · CHF OFFICER 6.000 · 2ND OFFICER 4.250 ×2 · DECK CADET 250 ×4 · BOSUN 2.600 · CARPENTER 1.850 · AB FIRE PATROL 1.700 ×2 · ABLE SEAMAN 1.700 ×3 · ORDINARY SEAMAN 1.300 ×4 · GARBAGE MAN 1.100 · DEPUTY CHIEF SECURITY 1.250

### 2025-26 ENGINE KIŞ (19 pozisyon, toplam 53.100)

Chief Engineer 8.000 · 1st Engineer 6.000 · 2nd Engineer-1 4.250 · 3rd Engineer-1 3.250 · 3rd Engineer-2 3.250 · Chief Electrician 5.000 · ETO 4.000 · Asst Electrician-1 1.300 · IT 0 · Donkey Man 2.600 · Engine Fitter 2.250 · A/C Mechanic 1.700 ×2 · Engine Mechanic 1.800 · Motorman 1.700 ×3 · Plumber 1.600 · Wiper 1.300

**Maaş satırı içeriği:** sıra no + departman + rütbe + tek aylık tutar. **Kişi adı, sözleşme tarihi, ulus, belge, ek ödeme/fazla mesai kalemi yoktur.**

**Kış sezonu tarihleri hiçbir dosyada yazılı değildir** — yalnız dosya adı ve kolon başlıklarından dönem çıkarılabilir.

## Tespitler — çelişkili sayılar

| Konu | Değer A | Değer B |
|---|---|---|
| **Engine pozisyon sayısı** | **39** (ENGINE KADRO 2025) | **22** (26 Engine Winter) · **21** (Engine Winter MEVCUT) · **19** (2025-26 Engine KIŞ) · fiili **46** (Crew Strenght) — beş ayrı kadro büyüklüğü, hiçbiri fiili 46 ile örtüşmüyor |
| **Engine ücret toplamı** | 123.550 (2025 kadro) | 55.600 / 53.100 / 36.450 — Chief Engineer 12.500 (2025) ↔ 8.000 (kış) |
| **Engine rütbe bileşimi (2026)** | 26 Engine listesi: ETO, A/C Mechanic-2, Engine Mechanic, Chief Plumber, 2nd Engineer-1 **var** | Engine Winter MEVCUT: ETO, A/C Mechanic-2, Engine Mechanic, Chief Plumber **yok**; 2nd Engineer-2 var |
| **DECK kış ücret listesi kapsamı** | **21 kişi** | **48 kişilik** DECK DEPT |
| **Departman alt toplamları** | Anex Crew list: MASTER 1 / DECK DEPT 47 / ENGINE DEPT 46 | Contract exp: MASTER 1 / DECK DPT 37 / ENGINE DPT 35 / ADMINISTRATION 14 / PROVISION (kesik) |
| **Engine 1st Engineer** | 1st Engineer (Mısır) — Crew List, imza 16.07.2026 | İLKER DOĞRUOK — Engine Winter List MEVCUT (daha eski kadro) |
| **Chief Engineer** | GRC, imza 21.09.2026 — Crew List | Engine Winter MEVCUT: Chief Engineer satırı boş, fazladan kolonlarda 1st Engineer'ın adı |
| **Bonus List "Durumu" ↔ aktif kadro** | 16 kişinin 11'i İNDİ/GEMİDE olarak işaretli | Crew List 23.09.2026'da aynı kişilerin Contract Max'ı 2026-12'ye kadar geçerli |
| **Bonus listesi rütbi** | "WIPER" | Crew List: aynı kişi **1ST ENGINEER** |
| **ELMUTEVELLI HIKMET uyruğu** | Crew Data: **TURKIYE** | IMO Crew List: **GREECE** |
| **Port bilgisi** | Crew Data: PATMOS / PYTHAGOREIOE | Nationalities: **KOS, GREECE**; IMO Crew List: PATMOS + CESME; Crew effects / IMO Passenger list: **0** ve **#REF!** |
| Plan/başlık tutarlılığı | Dosya adı "2025-26 ENGINE KIŞ" | Kolon başlığı "…Salary **2024**" |

**`Contract exp` sayfasının departman başlıkları gerçek rütlere göre kaymış** — ENVIRONMENTAL OPERATOR "ENGINE DPT" altında, ENGINE rütbeleri "ADMINISTRATION" altında, IT SUPERVISOR / ELEVATOR TECHNICIAN / MOTORMAN "PROVISION" altında gösteriliyor. Halbuki `Crew Data`'da hepsi ENGINE departmanındadır. Alt toplamlar kendi içinde tutarlı (37/35/14) ama `Anex Crew list` gruplarıyla uyuşmuyor.

## Şablon / kalıntı sayfaları

`Crew effects` — 8 isim mevcut listede **örtüşmüyor** (Staff Captain, Safety Officer, Chief Officer, 2nd Officer, Chief Engineer, Carpenter, Supernumerary dahil).
`Cabins` efsanesi — 31 isimlik liste; büyük kısmı mevcut listede yok.
`Cabin Label Single` — 8062 kabininde mevcut listede bulunmayan bir kayıt.
`Temperature check` — kolon tarihleri **2021**.
`IMO Crew List (2)` — 2021 tarihli boş form.

## MLC / SKAN yükümlülüklerinin desteklenme durumu

| Yükümlülük | Durum | Kanıt / boşluk |
|---|---|---|
| **Minimum yaş 18** (tüm departmanlar) | **Destekleniyor** | Görünür 108'de 18 altı yok. Ancak 1933 doğum kaydı düzeltilmeli. Kesik alandaki ~196 kişinin DOB'ları görünmüyor |
| **Minimum dinlenme 10 h/24 h, 77 h/7 gün; 10 h ≤2 dönem (1'i ≥6 h, boşluk ≤14 h); nöbetçi istisnası 3 dönem** | **HİÇBİR ŞEKİLDE DESTEKLENMİYOR** | Bu dosyalarda **nöbet çizelgesi, vardiya planı, dinlenme kaydı veya saat/günlük formu YOKTUR**. `Rotation Plan` pratikte boş (1 satır). `Contract Length = 3` 77 saatlik kurala kanıt değil |
| **10+ kişide sertifikalı aşçı** | **Kısmen** | 304 kişi → eşik aşıldı; GALLEY 57 kişi; Türk Crew ID listesinde aşçı ve aşçı yardımcısı kayıtları var. Ancak **aşçının sertifika numarası, geçerlilik tarihi veya bayrak endosmanı yok**; `Crew Data`daki galley satırları kesik alandadır |
| **100+ kişide nitelikli tıp doktoru** | **Kısmen** | `Crew Data`da DOCTOR ve NURSE mevcut. 304 mürettebat ≥ 100 → doktor taşınması karşılanıyor. Ancak **doktorun tıbbi belgesi/flag endorsement alanı yok**. **Yolcu sayısı `IMO Passenger list` sayfasında boş** olduğu için toplam kişi sayısı kesin değildir |
| **SKAN MSMD ve eksik-kadro bildirimi** | **HİÇBİR ŞEKİLDE DESTEKLENMİYOR** | Hiçbir dosyada MSMD, emniyet kadrosu tablosu veya SKAN bildirim kaydı yok. `Crew Strenght` fiili kadroyu (304) verir; MSMD ile karşılaştırma yapılamıyor |
| **STCW / MLC uygunluk belgesi takibi** | **Kısmen** | `Crew Data` STCW bayrak bayrağı, `COMPETANCE CODE` ve `DUTY CODES` alanlarını taşıyor; ancak **başlık/format açıklaması olmadan** duruyor. **DOS/DOS kaydı, sertifika numarası-süresi veya sefer öncesi belge kontrol listesi yok** |
| **CBA ve SEA'nın imza öncesi anlatılması** (CH 3.4.6) | **Desteklenmiyor** | `Crew Confirmation` formları yalnız "Safe Working Practice – Mooring Operations" başlıklı, 10'ar kişilik, **tüm tarih/imza boş**. **CBA ve SEA formu bu dosyalarda YOKTUR** |
| **Rotasyon programının eksiksiz ve güncel olması** (CH 3.4.6) | **Desteklenmiyor** | Rotation Plan'da 304 kişiden 1 satır; Contract exp'te 10 kişinin Max tarihi geçmiş |
| **Sözleşme sürelerinin yorgunluk yaratmayacak şekilde olması** | **Kısmen** | Tüm görünür satırlarda Contract Length = 3 (birim belirtilmemiş). 13 kişide başlangıç < imza; 1 kişide 2028 tarihleri |

**Olumlu ve doğrulanabilen noktalar:** 23.09.2026 itibarıyla gemide **304 mürettebat** var (üç bağımsız sayfa mutabık: `Crew Data`, `Nationalities`, `Crew Strenght`); 48 kişilik DECK ve 46 kişilik ENGINE kadro; 19 uyruk; 1 doktor + 1 hemşire; 13 kişilik Türk mürettebat listesi; 2 kişilik imza günü/limanı değişikliği (21.09.2026 RHODES; 31.01.2026 RHODES); 3 kişilik düşük primli ekip (TWENTY9 CASHIER / SLOT).

## Karar gerektiren maddeler

> **Durum:** Maddelerin karara bağlanmış / açık kalan ayrımı ve sahipliği `acik-isler.md` içinde tutulur. **A2 (MLC dinlenme süresi kanıtı) açık iş olarak onaylandı (2026-11-10)** — dikkate alınacak.

1. **Hangi engine kadro tablosu geçerli?** (39 / 22 / 21 / 19 pozisyon vs fiili 46) — bütçe ve MSMD hangisine göre hazırlanacak? → A29
2. **Maaş para birimi** — 5 ücret listesinde de belirtilmemiş. 2025 kadrosu ile kış listeleri arasındaki Chief Engineer farkı (12.500 vs 8.000) sözleşme yenilemesi mi, kış farkı mı? → A29
3. **Kış sezonunun kesin tarihleri** — laid-up dönemi, rotasyon uzunluğu ve işe dönüş planı tanımlanmalı.
4. **Departman gruplamasının tek kaynağı** — dört farklı gruplama var (`Crew Data` / `Anex Crew list` / `Crew Strenght` / `Contract exp`).
5. Sözleşme vadesi geçmiş 10 kişi ve 2028 tarihli 1 satır için sözleşme yenileme kararı. → A31
6. Belge boşlukları (3 SB boş, 1 STCW=NO, 1 süresi geçmiş SB, 5 pasaport + 5 SB 2027-Q1) — yenilenecek mi, değiştirilecek mi? → A30
7. Veri giriş hataları (1933 doğum, "17.16.2029", pasaport tarihleri eşit, 2028 sözleşme).
8. `Contract exp` departman başlıklarının yeniden hizalanması.
9. **Dinlenme süresi kanıtının** oluşturulması (hiçbir dosyada yok) — MLC 10h/24h, 77h/7gün. → **A2 (açık iş, onaylandı)** ⚠️ Yasal gereklilik
10. **MSMD'nin** temin edilerek fiili kadroyla karşılaştırılması. → A28
11. **CBA/SEA imza formlarının** dosyaya eklenmesi (SQEMS CH 3.4.6 açığı). → A30
12. `Crew Confirmation` formlarının imzalanması (10 kişi, 46 kişi formda hiç yok). → A30
11. **CBA/SEA imza formlarının** dosyaya eklenmesi (SQEMS CH 3.4.6 açığı).
12. `Crew Confirmation` formlarının imzalanması (10 kişi, 46 kişi formda hiç yok).

## Kaynak referansları

`C:\Users\ilkerdo\Desktop\İlker Yedek\Son Çalışmalar\` altındaki yukarıda listelenen 6 dosya
