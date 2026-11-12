# İtinerary, Yakıt ve İkmal

Kaynak kümesi: `2026 ITENARY Yakıt Karşılaştırma.xlsx` · `2027 itenary update 1st September.xlsx` · `2025-2026 Bekleme Yakıt.xlsx` · `05.10.2026 LOG SHEET REQUISITION- Rev.xlsx` · `12.10.2026 LOG SHEET REQUISITION- Rev 2.xlsx`

> **Yöntem notu:** Metin çıkarımı uzun sayfalarda kırpılmış — 2026 İtinerari sayfasında 315 satırın 120'si, 2027'de 316 satırın 120'si, Bekleme Yakıt ana sayfasında 176 satırın 121'i, Log Sheet RECEIVED sayfasında ~120'si okunabilir. Aşağıdaki sayılar yalnız mevcut metinde okunabilen satırlara aittir.

## 2026 İtinerary — Yakıt Karşılaştırma

Tek sayfa: **`2026 Yeni `** (315×23). Sayfa adı "2026 Yeni" bir revizyon ima ediyor ama tarih/yazar yok.

**Sütunlar:** NIGHTS | TOUR | DATE | PORT | ARR. (LMT) | DEP. (LMT) | Distance | Speed | Voyage Time | Port Time | D/G Cons. | M/E Cons. | Boiler | Daily Total Est. Consumption | Total Estmated Cons. | NOON Report Values | ROB | Total Consumption | Difference | REMARKS + **başlıksız 3 sayısal sütun** (bunker miktarı / birim fiyat / toplam)

### Rota sabitleri

ÇEŞME⇄RODOS **172 nm** · RODOS→KOS **67 nm** · KOS→SAMOS **55 nm** · SAMOS→PATMOS **30 nm** · PATMOS→ÇEŞME **72 nm** (bazı satırlarda 71) · RODOS→PATMOS doğrudan **111 nm**. **Hız sabit 12 kn.**
Liman adı yazımı tutarsız: **CESME / ÇEŞME** ve **RODOS / RHODES** ikisi de kullanılıyor.

### Karşılaştırılan seferler (görünür bölüm 15.04.2026 – 02.07.2026)

| Sefer | Gece | Başlangıç | Liman sırası | Toplam Öngörülen (m³) | Toplam Tüketim (m³) | Fark |
|---|---|---|---|---|---|---|
| Tour 1 | 3 | 15.04 ÇEŞME | ÇEŞME→RODOS×3→ÇEŞME | 78,32 | 67,9 | +10,42 |
| Tour 2 | 4 | 19.04 ÇEŞME | ÇEŞME→RODOS→KOS→SAMOS→PATMOS→ÇEŞME | 92,72 | 93,4 | −0,68 |
| Tour 3 | 3 | 24.04 RHODES | RHODES→RHODES→ÇEŞME | 63,08 | 58,5 | +4,58 |
| Tour 4 | 4 | 27.04 RODOS | RODOS→KOS→SAMOS→PATMOS→ÇEŞME | 79,72 | 76,7 | +3,02 |
| Tour 5 | 3 | 01.05 RHODES | RHODES→RHODES→ÇEŞME | 65,88 | 59,2 | +3,88 |
| **BREAK** | 3 | 25.05 ÇEŞME | ÇEŞME (bekleme) | **39** | 29,258 | +9,742 |
| Tour 6–19 | 3–4 | 08.05–29.06 RODOS | değişken | 65,88 / 79,72 | 55,5–80,2 | −0,72 … +14,42 |
| **CANCEL** | — | 01.06 ÇEŞME | ÇEŞME (bekleme) | **52** | 46,6 | +5,4 |

### Bekleme yakıt hesabı

| Parametre | Değer |
|---|---|
| Limanda günlük D/G tüketimi (24 saat) | **12 m³** (0,5 m³/h) |
| Kazan (Boiler) tüketimi | **1 m³/gün** |
| **Bekleme günü toplamı** | **13 m³/gün** |
| M/E seyir tüketimi | **0,84 m³/saat = 0,07 m³/nm** @12 kn |
| BREAK haftası (25–27.05) | **39 m³** = 3 × 13 |
| CANCEL haftası (01–04.06) | **52 m³** = 4 × 13 |

**ROB zinciri:** 853,1 (15.04) → 780,5 → 679,2 → 542,4 → 447,5 → 391,4 → 327,0 → 270,4 → 201,4 → **261,5** (28.05, ikmal sonrası) → … → 01.06 ikmali sonrası **851,7** → 790,2 → 643,2 → 578,1 → 506,5 → 448,3 → 381,9 → 325,0 (29.06) → 308,4 → 288,3 → 271,6 (02.07).

### Bunker (ikmal) kayıtları

| Tarih | Liman | Miktar (MT) | Birim Fiyat | Tutar | Not |
|---|---|---|---|---|---|
| 15.04.2026 | İSTANBUL | 750 | 1307 | 980.250 | Remarks: "İSTANBUL" |
| 25.05.2026 | ÇEŞME | 149,258 | 1590 | 237.320,22 | Remarks: "ÇEŞME" |
| 01.06.2026 | ÇEŞME | 650 | 1510 | 981.500 | Remarks: "ÇEŞME" |

**Para birimi dosyada yazılı değil.** Birim fiyat dönem içinde 1307 → 1590 → 1510 değişiyor.

**Farkın fiyatlandırılması:** Başlıksız sütundaki değerler **Difference × o dönemin birim fiyatı**dır ve sonraki satırlara taşınır. Örnekler: Tour 1 +10,42 × 1307 = **13.618,94** · Tour 7 +14,42 × 1307 = **18.846,94** · Tour 17 +13,82 × 1510 = **20.868,20** · Tour 13 −0,48 × 1510 = **−724,80**.

### Hesaplama mantığı

Belgede **yazılı formül yoktur** — katsayılar hücrelerdeki sayılardan türetilmiştir. `Total Estmated Cons.` sefer başındaki satıra yazılır; `Total Consumption` ve `Difference` sütunları **gerçekleşen** tüketimle kıyas içindir.

## 2027 İtinerary (1 Eylül güncellemesi)

Tek sayfa **`2027`** (316×19). Görünür bölüm **18.04.2027 – 02.07.2027**. "1 Eylül" bilgisi **yalnızca dosya adında** vardır; sayfada revizyon tarihi alanı yoktur.

**Sütunlar:** NIGHTS | TOUR | DATE | PORT | ARR. | DEP. | Distance | Speed | Voyage Time | Port Time | D/G Port Cons. | D/G Voyage Cons. | M/E Cons. | Total Estmated Cons. | (başlıksız) | Using Engine | RPM | Average Speed | Consumption Per Day m³

### Hesap yöntemi (2026'dan daha açık)

`Total Estmated Cons.` = **D/G Port Cons. + D/G Voyage Cons. + M/E Cons.** toplamı.
Tour 2 doğrulaması: 27,64 + 15,61 + 5,85 + 0,5 + 12,11 = **61,713** ✓

| Parametre | Değer |
|---|---|
| D/G Port Cons. | 0,5 m³/saat × Port Time (16 h→8; 15 h→7,5; 1 h→0,5; 24 h→12) |
| D/G Voyage Cons. | 0,5 m³/saat × Voyage Time |
| M/E @12 kn | 0,84 m³/saat (0,07 m³/nm) |
| M/E @10 kn | 0,70 m³/saat (0,07 m³/nm) |
| M/E @11 kn | 0,70 m³/saat (0,0636 m³/nm) |
| M/E @10,5 kn | 0,70 m³/saat (0,0667 m³/nm) |
| M/E @9 / @8 kn | 0,63 / 0,56 m³/saat |
| M/E @5 kn | 0,315 m³/saat (0,063 m³/nm) |
| Bekleme (BREAK) günü | 24 h, D/G Port 12, **Total Est. 20** (kazan kolonu 2027'de yok; 12 dışındaki 8 m³ açıklanmamış) |

### 2027 sefer tablosu

| Sefer | Gece | Başlangıç | Liman sırası | Port saatleri | Total Est. (m³) |
|---|---|---|---|---|---|
| Tour 1 | 4 | 19.04 RODOS | RODOS→KOS→SAMOS→PATMOS→ÇEŞME | 15,7,5,2,16,1,8 | — |
| Tour 2 | 3 | 23.04 RODOS | RODOS→PATMOS→SAMOS→ÇEŞME | 14,7,5,1,8 | 61,713 |
| Tour 3 | 4 | 26.04 RODOS | RODOS→KOS→SAMOS→PATMOS→ÇEŞME | 15,7,5,2,16,1,8 | 73,713 |
| Tour 4–7 | 3–4 | 30.04–07.05 RODOS | değişken | — | 61,713 / 73,713 |
| **BREAK** | — | 14.05 ÇEŞME | bekleme | 24 | **20** |
| **Tour 8** | **6** | 15.05 ÇEŞME | ÇEŞME→RODOS→KOS→**LEROS**→PATMOS→SAMOS→ÇEŞME | 16,14,15,15,15,15,16 | **95,063** |
| **BREAK** | — | 22.05 ÇEŞME | bekleme | 24 | **20** |
| Tour 9–19 | 3–5 | 23.05–28.06 RODOS/ÇEŞME | değişken | — | 61,713 / 73,713 / 85,063 |

### 2026 ile farklar

1. **Hızlar düşürülmüştür.** 2026'da tüm bacaklar 12 kn; 2027'de 172 nm'lik RODOS bacağı 10–11 kn, 67 nm'lik KOS bacağı 8–9 kn, 30 nm'lik PATMOS bacağı 5 kn, 71 nm'lik ÇEŞME bacağı 10,5 kn.
2. **Yeni liman: LEROS** (18.05.2027) ve birleşik **"KOS/LEROS"** (29.06.2027).
3. **2027'de gerçekleşme/ROB sütunları yok** — 2026'daki NOON Report / ROB / Total Consumption / Difference kolonları 2027'de bulunmuyor. 2027 **saf plan/hesap** dosyasıdır.
4. D/G 0,5 m³/h sabit; 2026'da bu tek kolonda gizliydi.
5. **Bekleme 13 m³/gün değil 20 m³/gün** yazılmış.
6. **Bunker kolonları 2027'de yok** (bir satır hariç: 18.04.2027'de başlıksız kolonda 750).
7. Son dört kolon (**Using Engine / RPM / Average Speed / Consumption Per Day m³**) satır satır ilerleyen bir **motor performans referans tablosudur**; sefer satırlarının hızıyla örtüşmez (11 kn'lik bacakta RPM 120 / ortalama 16,5 kn / 50 m³/gün yazıyor).

**Liman kalmış saat artışı:** Tour 8'de toplam **106 saat** (2026'ya göre artış). 0,5 m³/h D/G ile sefer başına ~53 m³ ek liman tüketimi demek; dosya bu yorumu kendisi yapmaz.

## 2025-2026 Bekleme Yakıtı

8 sayfa: **`Bekleme Yakıt `** (176×20) + aylık **OCT 25, NOV 25, DEC 25, JAN 26, FEB 26, MAR 26, APR 26** (noon report).
Ana sayfa **23.10.2025 – 18.02.2026** dönemini kapsıyor.

**Sütunlar:** DATE | PASSAGE (FROM-TO)/ANCHOR/PORT/AT SEA | PORT | ARR | DEP | DIST. (nm) | REQ. SPEED | STEAMING TIME | PORT TIME | D/G liman harcam | D/G seyir harcam | M/E harcam | MGO | TOPLAM Öngörülen MİKTAR | ROB MİKTARI | FARK | (bunker miktarı) | (birim fiyat) | (toplam) | REMARKS

| Parametre | Değer |
|---|---|
| Başlangıç ROB | **779,2 m³** (23.10.2025, ÇEŞME) |
| Bitiş ROB (görünür) | **385,6 m³** (18.02.2026, ÇEŞME) |
| D/G **liman** izni | Günlük izin × (liman saati / 24); izin: **3,5 m³** (96 satır) · **5 m³** (14) · **8 m³** (8) · **10 m³** (1 — 23.10.2025) |
| D/G **seyir** harcamı | **0,4167 m³/saat** (21 satır) veya **0,2083 m³/saat** (18 — DRIFT satırları) |
| M/E | **0,84 m³/saat** (39 satırın tamamı) |
| MGO (günlük hesaplanan) | D/G liman + D/G seyir + M/E |
| TOPLAM Öngörülen MİKTAR | Noon report'taki **ME(MGO) + AE(MGO)** (örn. 05.12.2025: 0,35+0,35+4,5+2,59 = 7,79) |
| FARK | Hesaplanan MGO − Öngörülen (23.10: **−8,8** · 24.10: **−7,9176** · 10.11: **+2,6017** · 03.02: **+9,347**) |
| Bekleme günü tipi | PORT 77 · DRIFTING 21 · ANCHOR 13 · SAILING 4 · AT SEA 2 · DRIFT 2 |
| Liman dağılımı | RHODES 58 · ÇEŞME 17 · MARMARIS 16 + 27 GPS konumu |

**Bunker kayıtları:** 23.10.2025 ÇEŞME 779,2 MT × 1035 = 806.472 · 07.02.2026 ÇEŞME 115,26 × 990 = 114.107,40 · 08.02.2026 ÇEŞME 134,74 × 990 = 133.392,60. **Para birimi yazılı değil.**

**Aylık sayfalar** noon report şeması: DATE | PASSAGE/ANCHOR/PORT | SHIP'S POSITION | NOON-DEPARTURE-ARRIVAL | DISTANCE SAILED | AVR WIND FORCE | SEA STATE | ME1,ME2 (MGO) | ME1,ME2 (LSFO) | ME3,ME4 | AE1–AE4 (MGO/LSFO) | BOILER NO1,NO2 | EMERGENCY DIESEL GEN. | BUNKERING MGO/LSFO | ROB MGO/LSFO | CREW | PAX ON BOARD | FW CONSUMPTION | FW ROB | FW BUNKERING.
**Örnekler:** MAR 26 sayfasında **26.02–18.03.2026 DRY DOCK / YALOVA (kuru havuz)**; 20.03.2026 "SAILING YALOVA TO KUMKAPI ANC" 261,5 nm; 21.03 "KUMKAPI ANCHORAGE TO CHIOS" 261,5 nm; 22.03 ÇEŞME 7,79 nm. APR 26'da ÇEŞME'de bekleme sürerken AE tüketimi artıyor (01.04: 4,3 → 14.04: 5,2+5,8).

## Requisition Log Sheet (Rev / Rev 2)

**Log sheet nedir:** Gemi tarafından hazırlanan satın alma / ikmal takip logu. 4 sayfa: **`ACTIVE REQ`** (açık talepler), **`PO- GENERATE`** (boş!), **`RECEIVED`**, **`CANCELLED AND CLOSED`**.

**Sütunlar (ACTIVE REQ):** Requisition number | Department | Requisition name | Requisition content | Issuance date | Status | Priority | RECEIVED PARTIALLY/WRONG DELIVERY | RECEIVED AS PER REQUEST | PO-NUMBER/INVOICE NO. | RESPONSIBLE PERSON | ACIKLAMA | (5 boş) | Not
**CANCELLED sayfasında** ilave **REASON** sütunu var.

**Kapsam:** ENGINE, HOTEL, AC, ELECTRIC, CHEMICAL, PLUMBER, ETO, IT MANAGER, ENGINE BRIDGE, ENGINE AND ELECTRIC, ENGINE AND AC, ENGINE HOTEL, ENGINE PLUMBER, ENGINE ELECTRIC.
**Sorumlular:** Staff Chf. Engineer, First Engineer, Chief Engineer, Second Engineer, Chief Electrician, First Electrician, Chief Plumber, Hotel Engineer, A/C Engineer, Engine Storekeeper, IT Manager, ETO.

**Requisition numaraları:** `PO-YYYY-MM-NNNN` (örn. PO-2026-09-0007) — "PO-NUMBER/INVOICE NO." sütunundan **ayrı** bir alandır. **Aktif 30 kaydın hiçbirinde PO numarası dolu değildir** (her iki revizyonda). `PO-GENERATE` sayfası **her iki revizyonda da tamamen boştur**.

**Miktar / birim fiyat / toplam sütunu YOKTUR.** Tek parasal veri, yakıt/itinerari dosyalarındaki bunker birim fiyatlarıdır. RECEIVED sayfasında yalnız PO/fatura numaraları var (EIR2024000001270, ARN2024000000082, 528729, TOM2024000001423, DNP2024000001851, AAA2024000000148 vb.).

### Rev → Rev 2 farkı

**Kayıt sayısı:** Rev 30, Rev 2 30 (ACTIVE REQ).

**Rev'den çıkan 3 kayıt** (Rev 2'de yok, kapanış kaydı da görünmüyor):

| Requisition | Departman | İçerik | Rev'deki Not |
|---|---|---|---|
| PO-2026-03-0005 | HOTEL | Fire screen door pneumatic control unit (Press button, Pneumatic Valves, REXROTH 04983-178-04 Solenoid Coil 220V, ONLY PNOMATIK PISTON WITH O-RING) | "16.09.2026 tarihinde sevk edilecek" |
| PO-2026-06-0001 | ENGINE | ELECTRIC MOTOR REQ FOR REVERSE OSMOSIS (60 Hz / 5,50 kW, 440–460–480 V, 3450–3460–3480 rpm, 33,5 kg) | "09.07.2026 Tarihinde 50% ödemesi yapıldı. Ağustos sonu teslim edilecek" |
| PO-2026-07-0016 | ENGINE | pump req. 8L/min 1450rpm, Max 200 bar, 3,0 kW | "Onaylandı, 10.009.2026 tarihinde ödemesi yapılacak" |

**Rev 2'de eklenen 3 kayıt:**

| Requisition | Departman | İçerik | Tarih | Priority | Sorumlu | Not |
|---|---|---|---|---|---|---|
| PO-2026-04-0010 | ENGINE | URGENT REQ. FOR ENG. DEPT. REAGENTS — TBN REAGENT PACK, UNITOR EASYSHIP WATER IN OIL REAGENT PACK | 2026-04-30 | **1** | First Engineer | "ÖDEME LİSTESİNDE HATIRLATMA YAPILACAK." |
| PO-2026-09-0009 | HOTEL | GYM EQUIPMENT — Life Fitness Aspire treadmill + SL console; Integrity CLST motor controller; SportsArt T645 running belt; XT20 seat slide rail/carriage/cushion; 5 kablo istasyonu | 2026-10-10 | 2 | Hotel Engineer | "İSTEK GELMEDİ." |
| PO-2026-09-0010 | ENGINE | STARTING AIR VALVE PACKING RING — PME CYLINDER COVER, PACKING RING | 2026-10-10 | 2 | First Engineer | "İSTEK GELMEDİ." |

**Değişen 26 kayıt:** Requisition number, içerik, tarih, Status ve Priority **değişmemiştir**; değişiklikler yalnız **ACIKLAMA** ve **Not** sütunlarında (ilerleme/sonraki aksiyon takibi). Öne çıkanlar:

- **PO-2026-07-0010** (STARTING AIR COMPRESSOR) ve **PO-2026-07-0017** (STARTING AIR COMP. NO 3, Connected rod bearing): *"Konu gönderiler nakliye esnasında **Blue Carrier 2 gemisinde çıkan yangında kayıp** olmuştur"* → **"TRANSFERDE YANDI, SİGORTADAN PARASI ALINACAK, YENİDEN SİPARİŞ AŞAMASINA GETİRİLECEK."**
- **PO-2026-08-0006** (HIGH PRESSURE CLEANER): "İptal edildi"; Not **"SİLİNECEK İPTAL"** — Status hâlâ "Active" (satır silinmemiş).
- **PO-2026-08-0002** (M.E. FUEL INJECTOR): "LEO MARINE GELDİ, YAF DIESEL SÜRECİ DEVAM EDİYOR, TEKLİFTE"
- **PO-2026-09-0003** (ALTERNATOR BEARINGS 6334 MC3): **"GEMİDE 1 ADT MEVCUT."**
- **PO-2026-09-0004** (VENTILATION BLOWER/FAN): "Üretimi olamayan ürün… TUZLA'DA ÜRETİCİ FİRMA ÜRÜN TUZLAYA GELİRSE BİREBİRİNİ ÜRETEBİLECEĞİNİ SÖYLÜYOR… ALTERNATİF HAZIR TEKLİFLER ALINDI ANCAKA ÖLÇÜLERİ TUTMUYOR. **ÖZEL YAPIM OLMASI GEREKİYOR.**"
- **PO-2026-08-0009** (URGENT REQ. FOR AC): "SON İKİ KALEM İÇİN ÖZEL ÜRETİM GEREKİYOR, ALTERNATİF BAKILIYOR."
- **PO-2026-04-0002**: isim **"REQUEST FOR LAU+A4+C3+C4:D4" → "REQUEST FOR LAUNDRY"** düzeltildi; "2 ADET TESLİM EDİLDİ, 2 ADET BEKLEMEDE"
- **PO-2026-04-00017** (HYGROMATIK STEAM GENERATOR): "Alarko Fanlarda Gecikme var, teslimi Ekim sonu olarak güncellendi"
- **PO-2025-08-0023** (A/E TURBOCHARGER): **"İLKER BEY İLE GÖRÜŞÜLECEK."**

**RECEIVED ve CANCELLED sayfaları:** Rev ile Rev 2 arasında anlamlı fark yoktur (22 kapanış kaydı birebir aynı).

**CANCELLED sayfasındaki rol kanıtı:** **PO-2025-08-0024** (HIGH-FOG SMOKE FLUID) — Reason: **"İstek, Teknik Müdür tarafından iptal edilmiştir."**

## Tespitler

| Konu | Değer A | Değer B |
|---|---|---|
| ROB (yakıt elde kalan), Şubat 2026 | Bekleme sayfası: 01.02 = 208,1 · 02.02 = 200,9 · 03.02 = 187,4 · 07.02 = 288,3 · 08.02 = 419,6 | FEB 26 sayfası: 209,1 · 201,9 · 188,4 · 289,3 · 420,6 → **Bekleme sayfası tam 1,0 m³ daha düşük** (ayrışma 01.02'de başlıyor; 31.01.2026'da ikisi de 213,6) |
| Günlük D/G liman izni, 23.10.2025 | 10 m³/24 h (tek istisna) | Dosyanın geri kalanında 3,5 / 5 / 8 m³ (96/14/8 satır) |
| 2026 "Total Estmated Cons." ↔ satır toplamı | Tour 2: 92,72 | Satır toplamı 104,76 → 12,04 fark |
| Aynı — Tour 4 | 79,72 | 84,76 → 5,04 fark |
| Aynı — Tour 5 | 65,88 | 63,08 → 2,80 fark |
| **"Daily Total" ≠ D/G + M/E + Boiler** | KOS 21,54 (12+4,69+1=17,69) · SAMOS 15,10 (13,00) · PATMOS-30nm 18,04 (13,00) · PATMOS-111nm 22,87 (20,77) · SAMOS-1h 17,97 · RODOS-1h 25,04 | Fark çoğunlukla **çıkış bacağının M/E değerine** eşit (3,85 / 2,10 / 5,04 / 2,10 / 4,97 / 12,04) |
| Bunker birim fiyatı | 1307 → 1590 → 1510 (2026); 1035 → 990 (2025-26) | **Para birimi hiçbir dosyada yazılı değil** |
| Mesafe tutarsızlığı | 2026: PATMOS→ÇEŞME 72 nm | 2027: 71 nm; 2026'da bazı satırlarda da 71 |
| Bekleme günü maliyeti | 2026: 13 m³/gün | 2027: 20 m³/gün (12 + açıklanmamış 8) |
| Bekleme yakıt referans tabanı | Bekleme dosyası: ME+AE (noon report gerçekleşen) | 2026 İtinerari: tahmin ↔ gerçekleşen kıyası — iki farklı taban karşılaştırılıyor |

**Şablon / yer tutucu:**
- 2026 dosyasında `DEP` alanına **`1900-01-01 00:00:00`** (Excel epoch artığı) onlarca kez.
- 2027 dosyasında BREAK satırlarında ARR/DEP tamamen boş; **"23:59"** birçok liman çıkışında yer tutucu.
- 2027'nin ilk satırında `Total Estmated Cons.` hücresinde **83,1238888888889** ve başlıksız kolonda **750** — açıklamasız.
- Log sheet numaralandırma hatası: `PO-2026-04-00017` (5 hane; kalıp 4 hane).
- Log sheet'te Rev'deki bozuk isim `REQUEST FOR LAU+A4+C3+C4:D4`.
- RECEIVED sayfasında eski kayıtlarda "-" requisition numarası, karışık tarih formatları, Status'u "Active" kalmış bir kayıt (PO-2024-10-0017).
- Liman adı yazımı: CESME/ÇEŞME, RODOS/RHODES, 2027'de ayrıca KOS/LEROS.

**İtinerari dosyaları hazırlayan/onaylayanı kaydetmiyor:** 2026'da tek sayfa "2026 Yeni"; 2027'de "1st September" yalnız dosya adında; Bekleme Yakıt'ta hazırlayan/onaylayan yok. **Hiçbir dosyada imza, onay tarihi veya versiyon numarası bulunmamaktadır** — SQEMS CH 4.2 açısından izlenebilirlik boşluğu. İptal/onay yetkisi yalnız log sheet'te görünür ("İstek, Teknik Müdür tarafından iptal edilmiştir").

## Karar gerektiren maddeler

> **Durum:** Maddelerin karara bağlanmış / açık kalan ayrımı ve sahipliği `acik-isler.md` içinde tutulur. **A3 (requisition log sheet) açık iş olarak onaylandı (2026-11-10)** — dikkate alınacak.

1. **2026 "Daily Total" konvansiyonu** (çıkış bacağı mı giriş bacağı mı fazlalığı) düzeltilmeden dosya bunker planlama temeli olarak kullanılamaz. → A32
2. **Tour 2 / 4 / 5** toplamlarının satır toplamlarıyla mutabakatı.
3. **Bunker fiyatlarının para birimi ve geçerlilik süresi** (1307 / 1590 / 1510 / 1035 / 990). → A35
4. **2027'nin 2026'yı ikame edip etmediği** — hiçbir versiyon/onay/tarih damgası yok. → A33
5. **2027'deki düşük hızların (10–11 kn) ticari/sözleşmesel taahhüdü** — sefer süresini ve liman saatlerini artırıyor (Tour 8'de 106 saat).
6. **SQEMS CH 7.17.2'deki alternatif sefer planı bu klasörde yok** — ayrı doküman olarak aranmalı veya oluşturulmalı. → A34
7. **Bekleme günü D/G izninin (10→8→5→3,5 m³) teknik gerekçesinin** kaydı yok.
8. **Rev'den sessizce çıkan 3 talebin** teslim/ödeme kanıtı. → **A3 (açık iş, onaylandı)**
9. **BLUE CARRIER 2 yangınında yanan iki baş air compressor** talebinin sigorta süreci ve yeni sipariş bütçesi. → A4
10. **`PO-GENERATE` boşluğunun** kapatılması ve 30 aktif kayda PO numarası verilmesi. → **A3 (açık iş, onaylandı)**

## Kaynak referansları

`C:\Users\ilkerdo\Desktop\İlker Yedek\Son Çalışmalar\` altındaki yukarıda listelenen 5 dosya
