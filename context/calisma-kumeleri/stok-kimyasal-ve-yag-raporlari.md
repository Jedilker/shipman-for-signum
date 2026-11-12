# Stok, Kimyasal ve Yağ Raporları

Kaynak kümesi: `Aylık Raporlar/2026-03_2026-09_Duzeltilmis_Stok_Raporu.xlsx` · `Aylık Raporlar/Kimyasal Raporları/` (6 dosya) · `Aylık Raporlar/Yağ Raporları/` (6 dosya)

> **Doğrulama notu:** Tüm sayısal tablolar hücre hücre yeniden ayrıştırılarak doğrulandı. 42 yağ × 7 ay = 294 ve 114 kimyasal × 6 ay = 684 hücre bloğunun **tamamı** `Kapanış = Açılış + Giriş − Tüketim` denklemini sağlıyor. **Tek bir denge ihlali yok.**

## Düzeltilmiş Stok Raporu (2026-03 → 2026-09)

3 sayfa:

| Sayfa | Ölçü | Kapsam |
|---|---|---|
| `Yağ Ledger` | 46×30 | 42 yağ kalemi; **Nisan–Eylül 2026** + boş **Ekim 2026** sütun grubu |
| `Kimyasal Ledger` | 118×26 | 114 kimyasal kalem; **Mayıs–Eylül 2026** + boş **Ekim 2026** sütun grubu |
| `Düzeltmeler` | 28×9 | 26 düzeltme kaydı (#, Rapor, Dönem, Kalem, Alan, Eski, Yeni, Fark, Gerekçe) |

**Kural cümleleri (birebir):**
- Yağ: *"Her ayın açılışı önceki ayın düzeltilmiş kapanışıdır. Kapanış = Açılış + Giriş − Tüketim. Sarı: düzeltilmiş, turuncu: sayım farkından hesaplanan giriş/tüketim."*
- Kimyasal: *"Her ayın açılışı önceki ayın düzeltilmiş kapanışıdır. Nisan 2026 raporu bulunmadığı için o dönem boştur; Mayıs açılışı Mart kapanışına eşittir."*

**Değer / para birimi hiçbir dosyada yok.** 13 dosyanın tamamında `değer`, `fiyat`, `USD`, `EUR`, `TRY`, `$`, `€` araması → **0 eşleşme**. Hiçbir sütun başlığı fiyat/stok değeri taşımıyor. SQEMS 3.4.10'un "fiyat veritabanı" gereksinimi bu veriyle karşılanamaz.

### Düzeltme kayıtları (26 kayıt; 25'i kimyasal, 1'i yağ)

| Gerekçe tipi | Adet | Örnek |
|---|---|---|
| "Elle girilen kapanış denklemi tutmuyor; fark tüketime eklendi" | 1 | BW Conditioner, Mayıs Tüketim 0→6 |
| "Açılış önceki ay kapanışına taşınmamış" | 10 | Açılış alanı düzeltildi |
| "Sonraki ayın açılışına göre eksik giriş eklendi" | 2 | MAT MARINE Sodium Hypochloride Mayıs 0→30; HEMS-ALC Ağustos 10→0 |
| "Sonraki ayın açılışına göre eksik tüketim eklendi" | 2 | CAS SCALE EASY Haziran 10→15; ER Electric SD Electro Ağustos 0→1 |
| "Satır önceki aydan güncellenmemiş; tekrarlanan giriş/tüketim sıfırlandı" | 12 | Eylül: MAT MARINE Sodium Hypochloride, CW Thread, Tank Thread Alk., CESOL CARBON REMOVER, HEMS-ALC EXTRA, TRIO SODIUM YPOCLORITE, TRIO PROCLEAN APC, TRIO HYDROLORIC ACID, TRIO PROCLEAN HANG |
| "Negatif stok; tüketim stokla sınırlandı" | 1 | **PROGRESS LM3 GREASE, Eylül Tüketim 12→0 ⚠️ UYGULANMAMIŞ** |

**Düzeltilmiş ledger ↔ imzalı aylık rapor ayrışması (Eylül kimyasal, 9 kalem):**

| Kalem | Aylık Eylül raporu (A/G/T/K) | Düzeltilmiş ledger (A/G/T/K) |
|---|---|---|
| MAT MARINE Sodium Hypochloride | 15 / – / 15 / 0 | 0 / – / 0 / 0 |
| MAT MARINE CW Thread | 6 / – / 2 / 4 | 4 / – / 0 / 4 |
| MAT MARINE Tank Thread Alk. | 24 / – / 24 / 0 | 0 / – / 0 / 0 |
| CESOL CARBON REMOVER | 15 / – / 5 / 10 | 10 / – / 0 / 10 |
| HEMS-ALC EXTRA | 0 / 10 / – / 10 | 10 / – / 0 / 10 |
| TRIO SODIUM YPOCLORITE %12-15 | 0 / 40 / 24 / 16 | 35 / – / 24 / 11 |
| TRIO PROCLEAN APC | 0 / 10 / – / 10 | 10 / – / 0 / 10 |
| TRIO HYDROLORIC ACID %33-35 | 0 / 5 / – / 5 | 5 / – / 0 / 5 |
| TRIO PROCLEAN HANG | 0 / 50 / – / 50 | 50 / – / 0 / 50 |

### Aylık toplam hareket (ledger)

| Dönem | Yağ TANK Giriş (L) | Yağ TANK Tüketim (L) | Yağ diğer birim Tüketim | Kimyasal Giriş (kova) | Kimyasal Tüketim (kova) |
|---|---|---|---|---|---|
| Nisan | 0 | 3.070 | 29 | — (rapor yok) | — |
| Mayıs | 12.010 | 7.570 | 43 | 107 | 27 |
| Haziran | 0 | 9.960 | 762 | 0 | 33 |
| Temmuz | 18.000 | 7.500 | 130 | 10 | 20 |
| Ağustos | 0 | 8.380 | 124 | 105 | 52 |
| Eylül | 2.000 | **16.580** | 124 | **0** | 40 |

### Eylül yağ hareketleri (ledger)

| Kalem | Giriş | Çıkış | Kalan |
|---|---|---|---|
| KUNLUN® Marine cylinder oil™ DCA5070H (TANK) | – | 8.000 | 3.000 |
| A/E system oil Taro 40 XL 40 (TANK) | – | 4.800 | 200 |
| ME SYSTEM OIL VERITAS 800 MARINE 30 (TANK) | – | 3.300 | 12.200 |
| Hydraulic HVI Plus™ 15 (TANK) | 800 | – | 800 |
| Hydraulic HVI Plus™ 32 (TANK) | 800 | 400 | 400 |
| Hydraulic HVI Plus™ 68 (TANK) | 400 | 80 | 620 |
| PETROL OFISI MAXIMUS T.D. EXTRA 15W-40 | 800 | – | 800 |
| COMPRESSOR OIL 100 | 160 | 20 | 175 |
| TEXACO® CETUS PAO™ 68 | 600 | 50 | 595 |
| PETROL OFISI Compressor Oil™ SP 68/SCH-AF-68 | – | 20 | 25 |
| MOBIL® Mobilith SHC™ 100 (GREASE) | – | 4 | 13 |
| **PROGRESS LM3 GREASE** | – | **12** | **−12** |

### Eylül kimyasal hareketleri (hareketli 10 kalem)

TRIO SODIUM YPOCLORITE %12-15 (24→11) · ERTEK DESCALEX LIQUID (3→1) · ERTEK ES-3D CWT (3→3) · ERTEK Hydrochloric Acid 32% (2→4) · GÜNSU Cappel™ P 116 (2→8) · UNITOR™ Carbon Remover™ (2→5) · ERTEK Hydroflouric Acid (1→1) · TIRIO Trio-Bio Safe™ NaOCl 6% (1→1) · TIRIO T-WELL YAK750 Low Sulphur (1→0)

## Aylık Kimyasal Envanteri (May–Eylül 2026)

Her dosya tek sayfa; başlık `VESSEL NAME: M/V BLUE SAPPHIRE | MONTH: <ay> | DATE: <tarih>`.
**7 sütun:** `DESCRIPTION | UNIT/PAILS | STOCK LAST MONTH (PAILS) | RECEIVED (PAILS) | CONSUMPTION (PAILS) | STOCK THIS MONTH (PAILS) | LOCATION`
Altta `Remarks:` ve `CHIEF ENGINEER NAME & SIGNATURE` — **12 dosyanın 12'sinde de boş.**

**Kalem sayısı:** Mart/Nisan 98 · Mayıs 106 · Haziran 106 · Temmuz 107 · Ağustos 111 · Eylül 111. Mart/Nisan dosyasında **8 kalem yok** (1 Mayıs'ta eklendi): SODIUM HYPOCHILORITE, CAS SCALE EASY, CESOL CARBON REMOVER, MAT LUBRICITY, AQUATUFF CALK SENSE, CESOL ELECTRO FLY HD, SEPERATOR DISCLEANER, TRIO T-WELL COOL-D.

**Konum dağılımı (Eylül, 111 kalem):** DECK 4 STB CHEM STR = 80 · DECK 7 AFT PORT SIDE = 30 · DECK 4 ve DECK 7 = 1 (UNITOR™ Vaptreat™)

### Kritik stok durumları (Eylül 2026 kapanışı)

| Kimyasal | Miktar | Birim | Tüketim | Durum |
|---|---|---|---|---|
| **TRIO SODIUM YPOCLORITE %12-15** | 11 | 25ltr | 24 | **En hızlı düşüş — iki ayda 64'e düştü, giriş kaydı yok** |
| **T-WELL YAK750 Low Sulphur** | **0** | 25ltr | 1 | **Stok tükendi** |
| **ERTEK DESCALEX LIQUID** | 1 | 25ltr | 3 | **Kritik** (Temmuz'da 2 tüketmişti) |
| **ERTEK Hydroflouric Acid** | 1 | 25ltr | 1 | **Kritik** |
| **TIRIO Trio-Bio Safe™ NaOCl 6%** | 1 | 25ltr | 1 | **Kritik** |
| ERTEK ES-3D Cooling Water Treatment | 3 | 25ltr | 3 | Tüketimde |
| ERTEK Hydrochloric Acid 32% | 4 | 25ltr | 2 | Tüketimde |
| GÜNSU Cappel™ P 116 | 8 | 5ltr | 2 | Tüketimde |
| GÜNSU Tas Asidi™ | 5 | 35kg | 1 | Tüketimde |
| UNITOR™ Carbon Remover™ | 5 | 25ltr | 2 | Tüketimde |

**Sıfır stoklu 16 kimyasal:** ER-Teepol · Seprator disc cleaner · ERYAK LS EXTRA · CHLORINATING TABLET 40G · Sodium hypochlorite 12-15% · Descaling Liquid · Descaling Acid · Trio T-WELL ACC 9TR · T-WELL YAK750 · Sodium hipoklorit · MAT MARINE Sodium Hypochloride · MAT MARINE Diesel Power Lubricity · MAT MARINE Aquaclean · MAT MARINE Tank Thread Alk. · SODIUM HYPOCHILORITE · CAS SCALE EASY

**Biriken (giriş var, tüketim kaydı yok):** TRIO PROCLEAN HANG **50 kova** (Ağustos girişi, 3 aydır hareketsiz — 250 kg) · HEMS-ALC EXTRA 10 · TRIO PROCLEAN APC 10 · TRIO HYDROLORIC ACID 5 (Ağustos girişleri).
**5 aydır hiç hareket yok:** UNITOR Vaptreat 32 · ER-BIO TD 16 · MAT LUBRICITY 16 · Sodium Thiosulfate 24 · UNITOR Condensate Control 11 · UNITOR Oxygen Scavenger 10 · UNITOR Reefer Cleaner 12 · PERFORMANCE PWT544 11 · TRIO T-WELL COOL-D 10 · AQUATUFF CALK SENSE 10 · CESOL CARBON REMOVER 10

### Tehlike sınıflandırması ve sistem eşlemesi

- **H-kodu, SDS referansı, GHS sınıfı, UN sütunu YOK.** UN numarası yalnız 3 ürün adının içinde geçiyor: `Avista UN 3267 Ro Clean L211 Un`, `Salt separation Services UN3262 SSMT10 (2.5kg)`, `Salt separation Services UN2967 SSMT20 (1kg)`.
- Sınıflandırılmamış ama asit/alkali/klorür içeren kalemler: Hydrochloric Acid 32% · Hydroflouric Acid · TRIO HYDROLORIC ACID %33-35 · TRIO SODIUM YPOCLORITE %12-15 · T-WELL YAK750 · MAT LUBRICITY · Trio-Tas™ · GÜNSU Tas Asidi.
- **Dosyalarda IPM'e hiçbir referans yok.** Aşağıdaki eşleme ürün adlarından türetilmiştir (dosyada yazılı değil):

| Sistem | İlgili kalemler (Eylül stok) |
|---|---|
| Kazan suyu | ERTEK EK-5 WH (2) · ERTEK EK-IJ (1) · ERTEK BOILER COAGULANT (1) · VECOM Boiler Treat Combi (3) · UNITOR Boiler Coagulant (4) · UNITOR Condensate Control (11) · VECOM Condensate Treat (4) · TRIO BWT (4) · UNITOR Oxygen Scavenger (10) · UNITOR Gamazyne 700 FN (8) |
| Soğutma suyu | ERTEK ES-3D CWT (3) · ERTEK ProPure CWT ES-3D (10) · VECOM Cool treat NCLT (1) · TRIO T-WELL COOL-D (10) · TIRIO Trio Cool-D AL (4) · UNITOR Vaptreat (32) · TRIO T-WELL ACC 9TR (0) |
| Atık su / balast | UNITOR Bilge Water Flocculant (2) · VECOM Liquid Coagulant (2) · MAT MARINE Tank Thread Alk. (0) · UNITOR Alkleen Liquid (1) |
| İçme suyu | PERFORMANCE Potable Water Stabilizer (3) · UNITOR Portable water stabilizer (2) · TIRIO Trio-Wabac (1) |

## Aylık Yağ Envanteri (Nisan–Eylül 2026)

42 kalem (sabit). Başlık `VESSEL NAME: M/V BLUE SAPPHIRE | MONTH: <ay> | DATE: <tarih>`.
**`LOCATION` sütunu 6 dosyanın 6'sında da tüm satırlarda BOŞ.** `Remarks` ve `CHIEF ENGINEER NAME & SIGNATURE` — 6/6 boş.

| Yağ tipi | Miktar | Birim | Eylül tüketimi | Kalan süre (türetilmiş) | Durum |
|---|---|---|---|---|---|
| KUNLUN® Marine cylinder oil™ DCA5070H | 3.000 | TANK | 8.000 L | 0,4 ay | **Kritik** |
| **A/E system oil Taro 40 XL 40** | **200** | TANK | 4.800 L | **0,04 ay ≈ 1 gün** | **EN KRİTİK** |
| ME SYSTEM OIL VERITAS 800 MARINE 30 | 12.200 | TANK | 3.300 L | 3,7 ay | Sağlıklı |
| Hydraulic HVI Plus™ 15 | 800 | TANK | 0 | — | Yeni ikmal (800 L) |
| Hydraulic HVI Plus™ 32 | 400 | TANK | 400 | 1,0 ay | Tüketimde |
| Hydraulic HVI Plus™ 68 | 620 | TANK | 80 | 7,8 ay | Tüketimde |
| ADERCO® Fuel conditioner 2055G™ | **0** | 20Ltr | 0 | — | **Stok yok** |
| ALPET® ALL GEAR 220 | **0** | 16Kg | 0 | — | **Stok yok** |
| COMPRESSOR OIL 68 | **0** | 20Ltr | 0 | — | **Stok yok** |
| TEXACO® Rando™ HDZ 68 | **0** | 20Ltr | 0 | — | **Stok yok** |
| **PROGRESS LM3 GREASE** | **−12** | 16Kg | 12 | negatif | **NEGATİF STOK** |
| PETROL OFISI Compressor Oil™ SP 68 | 25 | 20Ltr | 20 | 1,3 ay | Tüketimde |
| MOBIL® Mobilith SHC™ 100 (GREASE) | 13 | 16Kg | 4 | 3,3 ay | Tüketimde |
| TEXACO® CETUS PAO™ 68 | 595 | 20Ltr | 50 | 11,9 ay | Tüketimde (600 giriş) |
| COMPRESSOR OIL 100 | 175 | 20Ltr | 20 | 8,8 ay | Tüketimde (160 giriş) |
| PETROL OFISI MAXIMUS T.D. EXTRA 15W-40 | 800 | 20Ltr | 0 | — | Birikim (800 giriş, tüketim yok) |
| REXOIL® Rexoil™ E Gear boxes 220 | 120 | 200Ltr | 10 | 12,0 ay | Tüketimde |
| ROLL: GRAVIS M220 310 · SPEEDOL SpeedComp 396 · TOTAL Epona Z320 190 · Z460 50 · SHELL Rimula 60 · SPEEDOL EP F460 198 | — | — | **0** | — | **Hareketsiz** |

**Toplamlar (türetilmiş):** 6 TANK kalemi = **17.220 L** · 36 kova/varil/gres kalemi = 3.997 (karışık birimler — litre/kilogram/paket karışık, toplanamaz).

**Anomali:** Eylül TANK tüketimi **16.580 L**, Ağustos 8.380 L, Temmuz 7.500 L. Eylül'de giriş yalnız 2.000 L. Dosyalarda açıklama yok — ya gerçek artış (bakım/seyahat koşulu) ya da kayıt hatası.

## Tespitler

1. **Düzeltme #26 uygulanmamış** — tek gerçek boşluk. `Düzeltmeler` sayfası #26'yı "PROGRESS LM3 GREASE | Yağ | EYLÜL 2026 | Tüketim (E) | Eski 12 → Yeni 0" diye kaydediyor; ancak ledger'da Eylül tüketimi **hâlâ 12**, kapanış **−12** ve imzalı Eylül yağ raporunda da aynı. Negatif stok Ekim'e taşınıyor.
2. **`Düzeltmeler` sayfa başlığı ile içerik uyuşmuyor** — başlık: *"DÜZELTME KAYITLARI — 68 satır"*; sayfa 28 satır, kayıt #1–#26. **26 kayıt var, 68 değil** — başlık ya eski sürümden kalmış ya da 42 kayıt eksik.
3. **Sayfa adı ≠ içerik ayı:**

| Dosya | Sayfa adı | Başlıktaki ay/tarih |
|---|---|---|
| CHEMICAL SEPTEMBER 2026 | `JULY 2026` | SEPTEMBER 2026 / 30/09/2026 |
| CHEMICAL AGUST 2026 | `JULY 2026` | AGUST 2026 / 31/08/2026 |
| CHEMICAL APRIL (00000003) | `FEBRUARY 2026` | **MARCH 2026** / 31/03/2026 |
| LUB OIL AGUST 2026 | `JULY 2026` | AGUST 2026 / 31/08/2026 |
| LUB OIL JUNE 2026 | `MAY 2026` | JUNE 2026 / 30/06/2026 |
| LUB OIL APRIL | `MARCH 2026` | APRIL 2026 / 30/04/2026 (tutarlı) |

4. **Ekim 2026 sütunu tamamen sahte** — 42 yağ + 114 kimyasalın tamamında Ekim giriş/tüketimi boş; Ekim açılış = Eylül kapanış, Ekim kapanış = aynı (PROGRESS LM3 hariç −12). Planlama değil, boş kopya.
5. **Nisan raporu ledger'a işlenmemiş** — Kimyasal ledger notu *"Nisan 2026 raporu bulunmadığı için o dönem boştur"* diyor, ancak aynı klasörde Nisan kimyasal raporu **mevcut** (Mart verisli, sayfa adı FEBRUARY). Doğrulama: Mart/Nisan raporundaki BW Conditioner Mart kapanışı 16 = ledger Mayıs açılışı 16 ✓; ER-BIO TD 16 = 16 ✓. Yani **rapor mevcut ama ledger'e işlenmemiş**; Mayıs açılışları zaten Mart kapanışlarına eşit.
6. **Birim/bölüm uyumsuzluğu (en kritik yapısal sorun)** — yağ raporunda miktar sütunu "(LTR)" ama UNIT sütunu kova/varil hacmi veriyor; `SPEEDOL SpeedComp SYN-VP NS 68` = 396 → 396 L (1,9 varil) makul, 396 varil (82.368 L) makul değil → **değerler litre**, ama bu dosyada yazılı değil. Kimyasal raporunda başlık "(PAILS)" ama UNIT sütunu karma hacim/ağırlık taşıyor. **Toplamlar fiziksel litre değildir.**
7. **Eksik alanlar — hiçbir dosyada yok:** Değer · Para Birimi · Reorder/minimum stok seviyesi · SKT/son kullanma tarihi · SDS referansı · H-kodu/GHS · IPM referansı · Satın alma emri/PO no · İkmal limanı/tarihi · LOCATION (yağ raporlarında tüm satırlarda) · Tank/seri no (kova/varil yağlar) · Sayım farkı (legend'de geçiyor ama sayı yok).
8. **İmza ve not alanları boş** — 12 aylık raporun 12'sinde de `Remarks` ve `CHIEF ENGINEER NAME & SIGNATURE` boş. Kanıt/izlenebilirlik açığı.
9. **"Eksik" kelimesi yalnız düzeltme gerekçelerinde geçiyor** (3 eşleşme). Hiçbir rapor kendi içinde "stok eksik" uyarısı taşımıyor → **kıtlık eşiği tanımlı değil**, dolayısıyla satın alma alarmı mevcut değil.
10. **Aylık raporların aritmetiği — 2 ihlal (ikisi de düzeltildi):** PERFORMANCE CHEMICAL® BW Conditioner™ Mayıs (16→10, alım/tüketim boş) ve Haziran (16→10). Düzeltme #1 ve #2 ile kapatıldı. Yağ raporlarının 6'sında ve diğer kimyasal aylarında ihlal yok.
11. **"Yeni satır" kayıtları sıfır stoklu kalemlerle karışıyor** — Temmuz'da "yeni satır" olarak beliren kalemlerin bir kısmı Mayıs–Haziran'da zaten boş satır olarak mevcuttu.
12. **`MONTHLY LUB OIL INVENTORY OCTOBER 2026 .xlsx`** sayfa adı **"SEPTEMBER 2026"**. Ayrıca Eylül'de `COMPRESSOR OIL 100` adı **"COMPRESSOR OIL 100 (Petrol Ofisi COMPRESSOR OIL XT 100)"** olarak değiştirilmiş — veri değil, etiket sorunu.

## Karar gerektiren maddeler

1. ~~**Düzeltme #26 uygulanacak mı, yoksa negatif stok gerçek mi (sayım farkı mı)?**~~ ✅ **Kullanıcı tarafından düzeltildi (2026-11-10) — kapandı, izlemeye alınmaz.** Kayıt: `acik-isler.md` K4.
2. **`Düzeltmeler` başlığındaki "68 satır" ile 26 kayıt arasındaki 42 kayıt farkının** açıklanması.
3. **İmzalı aylık raporlar düzeltilmiş ledger ile değiştirilecek mi, yoksa ikisi birlikte mi tutulacak?** (Belge kontrolü kararı) → A24
4. **Reorder / SKT / değer / para birimi alanlarının** eklenmesi — Eylül'de 16 kimyasal + 4 yağ sıfır stokta ve kimyasal girişi 0. → A22, A25
5. ~~**A/E system oil (Taro 40 XL) için ikmal emri açıldı mı?** (200 L stok / 4.800 L aylık tüketim)~~ ✅ **Kullanıcı tarafından düzeltildi (2026-11-10) — kapandı, izlemeye alınmaz.** Kayıt: `acik-isler.md` K3.
6. **Yağ raporlarının `LOCATION` sütunu** neden boş?
7. **Eylül TANK tüketim anomalisi** (16.580 vs 8.380 L) doğrulanmalı. → A26
8. **Nisan raporunun ledger'a işlenmesi.**
9. **Kimyasal tehlike sınıflandırmasının** (UN/H-kodu/SDS) eklenmesi — depoda hidroklorik asit, hidroklorik asit %33-35 ve %12-15 hipoklorit var; tatbikat gerekçesi doğrudan bu stoğa dayanır. → A23

## Kaynak referansları

`C:\Users\ilkerdo\Desktop\İlker Yedek\Son Çalışmalar\Aylık Raporlar\` altındaki yukarıda listelenen 13 dosya
