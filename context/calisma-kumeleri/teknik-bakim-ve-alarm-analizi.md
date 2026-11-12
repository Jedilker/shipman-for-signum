# Teknik Bakım ve Alarm Analizi

Kaynak kümesi: `Blue Sapphire Engine Winter Maintenance Schedule 2026-2027.xlsx` · `AlarmLog/` klasörü (120 günlük CSV + `AlarmLog_Analiz_Raporu.xlsx`) · `MV BLUE SAPPHIRE GEMİ TEDARİK YÖNETİMİ.xlsx` · `MONTHLY LUB OIL INVENTORY OCTOBER 2026 .xlsx`

## Kış Bakım Programı 2026-2027

| Alan | Değer |
|---|---|
| Sayfalar | `Schedule` (55×11), `Gantt-Monthly` (54×16) |
| Kapsam | MV BLUE SAPPHIRE — 10 iş akışı (WBS 1.1 → 10.1) |
| İş kalemi | **51** + 3 kilometre taşı (M1/M2/M3) |
| Proje penceresi | **01.11.2026 – 15.04.2027** |
| M2 (Class işleri tamam) | **10.04.2027** |
| M3 (kış bakım kapanışı) | **13.04.2027** |
| Aktivite süresi toplamı | **831 takvim günü** (türetilmiş) |
| Tahmini bütçe | **410.000** — para birimi dosyada belirtilmemiş |
| "Cost" sütunu | **Tamamen boş** |
| Durum | Tüm aktiviteler **"Not started"** |

### Bütçesi olan kalemler

| Kalem | Bütçe |
|---|---|
| 4.12 DG2/DG3 jeneratör overhaul | 120.000 |
| 5.5 Alternatör bakımı | 100.000 |
| 8.8 PMS/IT-PMS (Alesta testi) | 58.000 |
| 1.2 Vendor enquiries / uzun teslimli siparişler | 50.000 |
| 4.5 Silindir kapağının karaya gönderilmesi | 20.000 |
| 5.3 Motor/pompa bakımı | 15.000 |
| 8.1 Sunucu incelemesi | 15.000 |
| 8.9 Dizüstü / AP Wi-Fi 6 | 10.000 |
| 9.2 Yangın ve kurtarma ekipmanı testi | 10.000 |
| 5.2 Priz/soket değişimi | 5.000 |
| 1.3 Class survey teyidi | 2.000 |
| 5.10 UPS bataryaları | 2.000 |
| 8.2 VLAN 3016 / 8.4 POS LAN / 8.7 5G-4G modem | 1.000'er |

### İş akışları ve sorumlular

| No | İş akışı | Öne çıkan kalemler | Sorumlu |
|---|---|---|---|
| 1 | Project Controls | Kick-off, scope freeze, izinler, HSE; **Class survey kapsam teyidi**; vendor enquiries | Project Manager / Technical Superintendent |
| 2 | PSC / Compliance | *Gantt'te yalnız:* crew rest-hours, çalışma dili/eğitim ve kayıt incelemesi | — |
| 3 | Hull / Piping | Balast hava vantilatörü ve erişim güverte saç demiri onarımı; **tüm sea chest filtrelerinin temizliği**; yangın pompası/bilge pompası/enjektör odası boruları; gri su emiş ve aft galley tank kaynak onarımları; chiller istasyonu borası | Chief Officer / Shipyard |
| 4 | Main Engines / Generators | Ana motor start-air emniyet vanası conta/indikatör lastikleri, silindir yağlama ve buffer unit kontrolleri, non-return valve, **2 silindir kapağının karaya gönderilmesi**, LT cooler temizliği, hidrolik van tankı yağ contası, DG1–DG4 alternatör soğutma suyu boruları, **DG2 ve DG3 tam overhaul** | Engine Department / Service / Yard |
| 5 | Electrical | Mooring winch paneli kontaktör/joystick; **yolcu kabin prizleri ve G24q→E27 lamba soketleri**; motor fan bakımı; mutfak ocak kontrolü; alternatör bakımı; hastane-köprü alarmı; KD-30 alarm overhaul + gemi geneli kısa devre kontrolleri; hot-well/boiler otomatik dolum; yangına dayanıklı kablo; UPS bataryaları; TV/PA/telefon hattı | Electrical Department / IT / AV |
| 6 | Hotel Engineering | Deck 2/6/7/8 kabin ve drenaj onarımları; vakum hatları; **ProMinent dozaj/ölçüm bakımı ve kalibrasyonu**; jacuzzi pH-klor kontrol kartı (araçtaki yedek uyumsuz, uygun kart yok); SPA buhar jeneratörü otomasyonu ve **ısıtma elemanları stakta hiç yok** | Hotel Engineering / Purchasing / Yard |
| 7 | A/C | Tüm AHU drenaj/sızıntı, coil kimyasal temizlik + HP yıkama, fan rulman gresleme; chiller kondenser ve leak test; **Chiller 1 kompresör sızıntısı**; kabin termostat ve aktüatör (40 sipariş, 15 geldi, **25 açık**); Deck 9 A/C modifikasyonu (coil'ler sızdırıyor, sistemde su var); **provision plant LT kompresör 4 — 2 yıldır çalışmadı**; **sunucu odası klima kontrolü en az 2 günde bir** | A/C Engineer / Service |
| 8 | IT / Network | Sunucu incelemesi ve VM etiketleme; **VLAN 3016 standardizasyonu, DHCP kapatma, statik IP**; CCTV testi ve kablolama; POS LAN; IP telefon/numara; yazıcılar; 5G/4G modem; **Alesta PMS testi (RESCO'nun son yılı)**; 4 dizüstü + Wi-Fi 5→6 | IT Department |
| 9 | Class / Safety | Class survey dosyası ve punch list; **yangın kapıları/damperler/dedektörler, acil aydınlatma, kaçış yolları, can kurtarma ekipmanı testi (PSC odaklı)**; Class katılımı, punch list düzeltme, yazılı close-out | Technical Superintendent / Safety Officer |
| 10 | Devreye Alma | Entegre sistem testleri, teslim dokümanları, yedek parça envanteri | Project Manager / Bölüm Şefleri |

### Yedek parça darboğazları (dosyada açıkça belirtilen)

Jacuzzi pH & klor kontrol kartı (araçtaki yedek uyumsuz, uygun kart bulunamadı) · SPA buhar jeneratörü otomasyon yedekleri (teslim bekliyor) · **SPA buhar jeneratörü ısıtma elemanları — stokta hiç yok** · Kabin termostat ve aktüatörler (25 adet açık) · AHU K9-03 blower (sipariş verildi, teslim bekliyor) · Provision plant LT kompresör 4 (2 yıldır çalışmıyor) · 4 dizüstü bilgisayar ve Wi-Fi 6 yükseltmesi (onay varsayımı) · AP/firewall/antenn yükseltmesi (onaylanmamış, karar kapısı).

**1.2 notu:** *"Order immediately; delivery dates not supplied."* · **4.5 notu:** *"Transport/repair lead time must be confirmed."* · **4.12 notu:** *"Source note says after 20.01.2026; schedule provisionally assumes 20.01.2027. Confirm."*

## Alarm Log Analiz Raporu

### Kaynak ve ölçek

| Parametre | Değer |
|---|---|
| Kaynak sistem | **AutroMMI Alarm Log** (`D:\AutroMMI\AlarmLog`, `alarmYYYYMMDD.csv`) |
| Dönem | **25.06.2026 – 22.10.2026** |
| Günlük dosya sayısı | **120** — tarih dizisi eksiksiz, mükerrer yok |
| Günlük kayıt aralığı | min **144** (20.10.2026) – maks **1.561** (11.09.2026) |
| Toplam log kaydı | **55.252** |
| Olay veren toplam nokta | **405** |
| Rapor sayfaları | Özet, Aksiyon_Listesi, Spare_Alarmlar, Fake_Chattering, Saatlik_Tekrar, Arıza_Blok, Toplu_Olaylar, Saat_Dağılımı, Günlük_Trend, Tüm_Noktalar, Yöntem, Ham_Veri |

**Ham CSV şeması:** `tarih-saat | nokta kodu | (boş) | değer | nokta adı | durum | birim`
Durum kodları: `NORM`, `XA`, `PIAL`, `PIAH`, `TIAH`, `TIAHH`, `TIAL`, `DTIAH`, `DTIAL`, `LAL`, `LAH`, `LAL/H`, `PDAH`, `FAL`, `C-OFF`, `HWBLK`, `Error`, `FAIL.`, `(kodsuz)`.
**NORM kayıtları normal dönüştür; NORM olmayan her kayıt alarm/arıza olayıdır.**

### Kategori dağılımı

| Kategori | Kayıt | Oran | Olay içindeki pay |
|---|---|---|---|
| NORM (normale dönüş) | 24.443 | %44,24 | — (analiz dışı) |
| **Proses alarmı** | 26.148 | %47,33 | **%84,87** |
| **Arıza / Blok** | 4.661 | %8,44 | %15,13 |
| **Toplu (sistem geneli) olay** | 3.462 | %11,24 (olay içinde) | %11,24 |
| **SPARE kanallardan gelen olay** | 1.304 | %4,23 (olay içinde) | %4,23 |
| **Toplam alarm/arıza olayı** | **30.809** | %55,76 | %100 |

### En çok tekrar eden alarmlar

| Alarm tipi | Adet | Yoğunluk | Kök neden (rapor kalıbı) |
|---|---|---|---|
| **AE 2 LO PRESSURE INLET** (103121) | **1.581** | 120/120 gün; maks 31 olay/gün; medyan alarm süresi 59,7 dk | on-delay/histerezis artır, sensör-klemens-kablo kontrol, limit bandı gözden geçir, **duran ekipmanda inhibit (running sinyali) tanımlı mı** |
| **HYDRAULIC AGGREGAT FAILURE** (109101) | **1.519** | maks 25/gün; durum **%100 XA** | aynı kalıp |
| **AE 4 STARTING AIR PRESSURE** (104122) | **1.056** | maks 17/gün; PIAL @ **18,00 bar** | aynı kalıp |
| **BOILER FW FILTER TANK LEV.H.** (108214) | **968** | 120/120 gün | arıza/blok veya chattering |
| **EXH BOILER WATER LEV.L/H.** (108206) | **927** | 100 gün; medyan 83,7 dk | aynı kalıp |
| **BOILER FW FILTER TANK LEV.L.** (108215) | **872** | 120/120 gün | — |
| **AE 1 LO FILTER DIFF. PRESS.** (106108) | **638** | 113 gün; medyan **138,8 dk** (en uzun) | filtre tıkanması |
| **ICE ROOM TEMP.** (108901) | **602** | 116 gün | — |
| **ME PRT NOZZLE FCW INL.TEMP.** (101429) | **591** | 118 gün; TIAL 302 / TIAH 273 | aynı kalıp |
| **SPARE 109834** | **547** | **112 gün** | *"Kullanılmayan kanal sürekli alarm/arıza üretiyor"* |
| **FISH ROOM TEMP.** (108903) | **510** | 114 gün | aynı kalıp |
| **ME STB FO INLET PRESS.** (100101) | **492** | 117 gün | — |
| **ME SB SCAV.AIR TEMP COOLER AFT** (100203) | **484** | 119 gün | — |
| **ME STB CYL.2 FCW OUTL.TEMP.** (100420) | **469** | **Arıza/Blok 79, FAIL 70** | *"Sensör/kablo/giriş kartı kontrolü (FAIL/Error: açık devre, kısa devre, kopukluk)"* |
| **ME PS SCAV.AIR TEMP.COOLER AFT** (101203) | **460** | 116 gün | — |

### 15 YÜKSEK öncelikli madde

| # | Kategori | Nokta | Adet |
|---|---|---|---|
| 1 | Toplu sistem olayı | Sistem geneli | 3.462 |
| 2 | Fake / chattering | AE 2 LO PRESSURE INLET | 1.539 |
| 3 | SPARE kanal alarm veriyor | 109834 | 547 |
| 4 | Fake / chattering | AE 4 BIG END BEARING CYL6 TEMP | 426 |
| 5 | Fake / chattering | AE 4 LO PRESSURE INLET | 419 |
| 6 | SPARE | 109134 | 345 |
| 7 | SPARE | 108905 | 260 |
| 8 | Fake / chattering | ME HFO SEPARATOR 2 FAILURE | 185 |
| 9 | Sensör arızası | AE 4 EXH. GAS TEMP. TC OUTLET | 177 (FAIL) |
| 10 | Fake / chattering | AE 1 LO TEMP. INLET | 113 |
| 11 | Sensör arızası | ME STB CYL.2 FCW OUTL.TEMP. | 70 (FAIL) |
| 12 | Sensör arızası | AE 1 LO TEMP. INLET | 54 (FAIL) |
| 13 | Sensör arızası | AE 1 MAIN BEARING 6 | 52 (FAIL 24 + C-OFF 28) |
| 14 | Sensör arızası | AE 2 CRANKCASE PRESS. | 33 (FAIL) |
| 15 | Sensör arızası | EXH BOILER PRESS. | 20 (FAIL) |

Öncelik dağılımı: YÜKSEK **15** · ORTA **38** · DÜŞÜK **63** (çıkarılan 116 madde).

### Sistem sıcak noktaları (raporun Pareto listesi gruplandırılarak)

| Sistem | Olay | Pay | Top alarm tipi |
|---|---|---|---|
| **Ana Makine (ME)** | 11.026 | %35,8 | ME PRT NOZZLE FCW INL.TEMP. |
| **Yardımcı Jeneratör (AE)** | 6.950 | %22,6 | AE 2 LO PRESSURE INLET |
| **Kazan / Boiler** | 3.822 | %12,4 | BOILER FW FILTER TANK LEV.H. |
| Soğutma / Depo | 1.737 | %5,6 | ICE ROOM TEMP. |
| Hidrolik | 1.519 | %4,9 | HYDRAULIC AGGREGAT FAILURE |
| SPARE (tanımsız) | 1.195 | %3,9 | SPARE 109834 |
| Dümen | 643 | %2,1 | STEERING GEAR 2 PRT FAILURE |
| ANALOG INP (anonim) | 353 | %1,1 | ANALOG INP.02 Pt100, -50-420°C |
| Bilge / Sisin | 284 | %0,9 | BILGE 21 INCINERATOR RM |
| HVAC | 162 | %0,5 | TK.34-AC SYS.CONDENS TK.LA H/L |
| Bow Thruster | 143 | %0,5 | BOW THRUSTER FAILURE |
| Yangın | 41 | %0,1 | FIRE ALARM IN ENGINE ROOM |

> **Tespit:** Alarm sistemi **motor/makine ağıklıklıdır.** Kış bakım programındaki otel, A/C ve BT kalemlerinin büyük kısmı bu logda görünmez. Bu da bir tespit kalemidir.

### Aylık dağılım (raporun Günlük_Trend sayfasından türetilmiş)

| Ay | Gün | Kayıt | Alarm/arıza | SPARE | Arıza/Blok | Günlük ortalama |
|---|---|---|---|---|---|---|
| 2026-06 (25–30) | 6 | 3.076 | 1.691 | 85 | 317 | 281,8 |
| 2026-07 | 31 | 16.656 | 9.159 | 378 | 1.233 | 295,5 |
| 2026-08 | 31 | 13.367 | 7.441 | 254 | 1.019 | 240,0 |
| 2026-09 | 30 | 13.158 | 7.545 | 290 | 1.285 | 251,5 |
| 2026-10 (1–18) | 18 | 7.534 | 4.103 | 248 | 584 | 227,9 |

**En yüksek alarm günleri:** 11.09.2026 (1.561 kayıt / 535 arıza-blok) · 07.07.2026 (1.133) · 12.09.2026 (957) · 30.08.2026 (777) · 12.07.2026 (781).

### Saatlik dağılım

| Saat | Olay | Toplu hariç | Pay |
|---|---|---|---|
| **06** | 2.933 | **2.514** | **%9,19** |
| 14 | 2.196 | 1.605 | %5,87 |
| 05 | 1.835 | 1.835 | %6,71 |
| 09 | 1.756 | 1.355 | %4,95 |
| 21 | 1.727 | 1.595 | %5,83 |
| 07 | 1.654 | 1.645 | %6,02 |
| 12 | 1.543 | 1.169 | %4,27 |
| 11 | 1.493 | 949 | %3,47 |
| 04 | 819 | 819 | %2,99 |
| 03 / 02 | 675 / 676 | — | %2,47 |
| 00 / 01 | 527 / 584 | — | %1,93 / %2,14 |

Düzgün dağılım beklentisi **~%8**. Saatlik tekrar (26 nokta, 4.607 olay) **05:00–07:00** bandında baskın: `ME PRT CONTROL AIR PRESS.` 146 olay (%62,3 bu aralıkta), `STEERING GEAR 2 PRT FAILURE` 298 olay (%31,9), `ME PS SEA WATER PRESS.` 321 olay (%30,8). Rapor yorumu: *"Hemen her gün aynı saat aralığında → rutin operasyon (kalkış/manevra, vardiya, test, otomatik döngü) ile ilişkili."*

### Toplu (sistem geneli) olaylar

Tanım: *"Aynı dakikada ≥15 farklı noktanın alarm/arıza vermesi."* **31 olay, 3.462 olay kaydı.** Tipik görünüm: önce Error dalgası, ardından XA/FAIL toplu dalgası. Rapor teşhisi: *"Sensör değil; haberleşme, besleme veya sistem yeniden başlatma şüphesi."*

| Başlangıç | Süre | Nokta | Olay |
|---|---|---|---|
| 22.10.2026 15:10 | 11 dk | **135** | 206 |
| 12.09.2026 09:18 | 8 dk | **125** | **256** |
| 27.06.2026 22:00 | 3 dk | 85 | 120 |
| 07.07.2026 11:52 | 12 dk | 85 | 270 |
| 07.07.2026 09:51 | 3 dk | 87 | 110 |
| 11.09.2026 14:22 | 14 dk | 96 | 208 |
| 30.08.2026 11:29 | 1 dk | 68 | 68 |

18 farklı tarih: 27.06 · 07.07 (×2) · 12.07 · 19.08 · 26.08 · 27.08 · 28.08 (×3) · 29.08 · 30.08 (×5) · 11.09 (×5) · 12.09 (×2) · 14.09 · 30.09 · 02.10 · 04.10 · 15.10 · 20.10 · 22.10.

### Teknik eşikler

| Parametre | Değer |
|---|---|
| Toplu olay | Aynı dakikada **≥15 farklı nokta** (±1 dk) |
| Fake/chattering | (a) alarm→NORM **<60 sn** ≥10 olay, (b) 10 dk içinde tekrar ≥30, (c) günde ≥20 |
| Saatlik tekrar | ≥20 olay; en yoğun 2 saatlik pencerede ≥**%30** ve pencerede ≥10 farklı gün |
| Düzgün saat dağılımı | ~**%8** |
| SPARE öncelik eşiği | ≥100 YÜKSEK, ≥10 ORTA |
| Fake öncelik eşiği | ≥30 kısa alarm veya ≥100 hızlı tekrar YÜKSEK |
| Saatlik öncelik eşiği | Pay ≥%50 ORTA |
| Arıza öncelik eşiği | Error+FAIL ≥20 YÜKSEK; C-OFF/HWBLK/OPBLK ≥50 ORTA |
| Proses durum kodları | PIAL, PIAH, TIAL, TIAH, TIAHH, TAH, LAL, LAH, LAL/H, PDAH, PAL, EIAL, EIAH, DTIAL, DTIAH, DTAHH, FAL, XA, LOW |
| Arıza/Blok durum kodları | Error, FAIL., FAIL, C-OFF, HWBLK, OPBLK, (kodsuz) |

**Logdaki sabit değerler (limit değeri olabilir, rapor ölçüm olarak yorumlamıyor):** AE 2 LO PRESSURE INLET 3,50 bar · AE 4 STARTING AIR PRESSURE 18,00 bar · AUX BOILER 2 PRESS. 4,50 bar · ME STB NOZZLE FCW PRESS. 2,800 bar · ME PS LO INLET PRESS.BEF.ENG 1,800 bar · ME PS SEA WATER PRESS. 1,000 bar · ICE/FISH ROOM TEMP −5,0 °C · ME STB CYL.5 FCW OUTL.TEMP. 83,0 °C.

### Raporun açık sınırlamaları

- *"Bir alarmın gerçek mi fake mi olduğu yalnızca log ile kesin söylenemez; listelenenler 'aday'dır, sahada teyit gerekir."*
- Error/FAIL/C-OFF/HWBLK/OPBLK tanımları *"sistem dokümanınızdan teyit edilmelidir."*
- **Aksiyon_Listesi'nin "Durum" ve "Sorumlu" sütunları boştur** — *"Durum" ve "Sorumlu" sütunlarını siz doldurabilirsiniz."*
- 22.10.2026 dosyasındaki 1 yarım kalmış satır okunamadı.

## Gemi Tedarik Yönetimi (MV BLUE SAPPHIRE)

Sayfalar: `ALIM LİSTESİ` (40×19), `FATURALAR` (11×10), `TEDARİKÇİLER` (11×7), `KAYIT DETAYI` (40×14), `BELGE ARŞİVİ` (19×4).
**Kapsam:** satın alma & ikmal talebi → PO → fatura → tedarikçi → belge arşivi. Yedek parça *stok seviyesi* değil, **tedarik akışı** yönetimi.

**Yönetim ilkeleri (dosyanın ifadeleri):** *"Boş bilgi tahmin edilmez. Eksik belge geldiğinde mevcut kayıt tamamlanır; ikinci kez alım oluşturulmaz."* · *"İngilizce talep metni korunur, Türkçesi yanında yer alır."* · *"Her tedarikçi bir kez kaydedilir."*

**Onay zinciri:** SATINALAN = Ebru Arslan · TEKNİK ONAY = Mustafa Muşdal (SAFETY, DECK) / İlker Doğruok (Motor Bakımı) / boş-teyit bekliyor (yakıt, Legionella) · YÖNETİM ONAYI = Nilda Ture.

| Tedarikçi | Kapsam | Ödeme koşulu |
|---|---|---|
| **ADAMAR** | Emniyet ekipmanı + lojistik (filika içme suyu 5.270 PCS, Red Hand Flare, Rocket Parachute Flare, SOLAS reflektif bant, can halatı, anti-slip tape) | Teslimden **30 gün** |
| **KPI OCEANCONNECT** | Yakıt: LSMGO 200 MTS (1.768 $/MTS) + 350 MTS (1.680 $/MTS) | Teslimden **45 gün** |
| **INTERNATIONAL PAINT** | Boya — 13 kalem / 833 L (Interthane 990, Interprime 198, Interlac 665, tinerler, Interline 975) | **60 gün** vade |
| **AR BOBİNAJ** | Motor bakımı ve yeniden sarım (4 kW, 11,5 kW BBC, 3 kW) | **30 gün** vade |
| **BIOETHICO** | Legionella analizi — 10 numune, 1.250 TRY/numune | Teyit bekliyor |

**Harcama:** toplam **960.077,65 USD** (yakıt payı **941.600 USD = %98,0**) + 12.500 TRY. 5 faturanın **5'i de "Teyit Bekliyor"**. ALIM LİSTESİ'nde yalnız Legionella satırı "ÖDENDİ".

## Aylık Yağ Envanteri (Ekim 2026)

42 kalem · sütunlar: `DESCRIPTION | UNIT/PAILS | STOCK LAST MONTH (LTR) | RECEIVED (LTR) | CONSUMPTION (LTR) | STOCK THIS MONTH (LTR) | LOCATION`
**RECEIVED sütunu 42 kalemin hiçbirinde dolu değil. LOCATION sütunu 42 kalemin hiçbirinde dolu değil.** `Remarks` ve `CHIEF ENGINEER NAME & SIGNATURE` boş.

| Yağ tipi | Miktar | Birim | Eylül tüketimi | Durum |
|---|---|---|---|---|
| KUNLUN® Marine cylinder oil™ DCA5070H | 3.000 | TANK | 8.000 L | **Kritik — 0,4 ay** |
| ~~**A/E system oil Taro 40 XL 40**~~ | ~~200~~ | TANK | ~~4.800 L~~ | ✅ **Kullanıcı tarafından düzeltildi (2026-11-10) — kapandı, izlemeye alınmaz** (`acik-isler.md` K3) |
| ME SYSTEM OIL VERITAS 800 MARINE 30 | 12.200 | TANK | 3.300 L | 3,7 ay |
| Hydraulic HVI Plus™ 15 / 32 / 68 | 800 / 400 / 620 | TANK | 0 / 400 / 80 | HVI 32 = 1,0 ay |
| PETROL OFISI Compressor Oil™ SP 68 | 25 | 20Ltr | 20 | 1,3 ay |
| **PROGRESS LM3 GREASE** | ~~−12~~ | 16Kg | ~~12~~ | ✅ **Kullanıcı tarafından düzeltildi (2026-11-10) — kapandı** (`acik-isler.md` K4) |
| ADERCO® Fuel conditioner 2055G™ · ALPET® ALL GEAR 220 · COMPRESSOR OIL 68 · TEXACO® Rando™ HDZ 68 | **0** | — | 0 | **Stok yok** |

## Tespitler

1. **Alarm raporunun kök neden sütunu nokta bazında değil, kalıp bazında.** 15 YÜKSEK maddenin kök neden ve aksiyonları aynı beş kalıbı tekrar ediyor. Sahada teyit gerekiyor.
2. **23 SPARE kanal** toplam 1.304 kayıt üretmiş (109834: 547 / 112 gün; 109134: 345; 108905: 260) — hiçbiri kapanmamış.
3. **31 toplu olayın** haberleşme/besleme/PLC-MMI yeniden başlatma kayıtlarıyla karşılaştırılması yapılmamış.
4. Kış bakım programında **"Cost" sütunu tamamen boş** — 410.000 tahmini bütçe ile gerçekleşme arasında takip yok.
5. **Kuru havuz planı bu dosyalarda yok**; karşılığı "kış bakım / winter lay-up" programı. Tek bir "dry-dock" ibaresi geçmiyor.
6. **"Class-related?" sütunu karışık**: 9 kalemde "Potential", 3 kalemde "Yes", 1 kalemde "No", geri kalanı Critical/High/Medium — sütun yanlış doldurulmuş.
7. **Teklif/tedarik dosyalarında onay imzası yok**: satın alan ve teknik onay veren isim var, yönetim onayı var ama **tarih ve versiyon numarası hiçbir dosyada yok.**
8. `MONTHLY LUB OIL INVENTORY OCTOBER 2026 .xlsx` dosyasının sayfa adı **"SEPTEMBER 2026"**.
9. **Birim belirsizliği:** yağ raporunda miktar sütunu "(LTR)" ama UNIT sütunu kova/varil hacmi veriyor; kimyasal raporunda başlık "(PAILS)" ama UNIT sütunu karma hacim/ağırlık taşıyor. Toplamlar fiziksel litre değildir.
10. Alarm logu **A/C, otel oda sıcaklığı ve BT alarmlarını temsil etmiyor** — kış bakım programındaki o kalemlerin alarm tarafı bu logla doğrulanamaz.

## Kaynak referansları

`C:\Users\ilkerdo\Desktop\İlker Yedek\Son Çalışmalar\Blue Sapphire Engine Winter Maintenance Schedule 2026-2027.xlsx` · `\AlarmLog\` (120 CSV + `AlarmLog_Analiz_Raporu.xlsx`) · `\MV BLUE SAPPHIRE GEMİ TEDARİK YÖNETİMİ.xlsx` · `\MONTHLY LUB OIL INVENTORY OCTOBER 2026 .xlsx`
