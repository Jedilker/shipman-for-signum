# Bütçe, Finans ve Gemi Ekonomisi

Kaynak kümesi: `2026 Budget Report -Updated.xlsx` · `2027_Budget_Report.xlsx` · `P&L Report.xlsx` · `Master_Butce_ve_Fiyatlandirma_Tablosu.xlsx` · `FINANSAL_KONTROL_TABLOSU-SUNDRY.xlsx` · `BLUE SAPPHIRE Isletme Maliyeti Modeli 2027.xlsx` · `Cruise_Gemisi_Isletme_Maliyeti_Modeli.xlsx` · `Cruise_Model_Hata_Analizi.xlsx` · `2027 FİYAT ÇALIŞMA .xlsx` · `VK EXCELLER SUNUM SBC.xlsx` · `BULK CARRIER MALİYET TABLOSU -.xlsx` · `Bulk Carrier İşletme Sunumu.pdf/.pptx`

## Para birimi ve döviz duyarlılığı

| Dosya | Para birimi | Not |
|---|---|---|
| `2026_Budget_Report` | **Gelir EUR**, giderler TRY + USD; Özet sayfası EUR | EUR kur 50→60 (ort. 55,2083), USD 43,8→49 (ort. 45,8833); parite 1,1416→1,2245 |
| `2027_Budget_Report` | Aynı yapı | EUR 61→77 (ort. 68,25), USD 50→63 (ort. 56,0833) → EUR/TL **+%23,6**, USD/TL **+%22,3** |
| `P_L_Report` | **USD** | 2026 9 ay kur farkı **+517.454,36 $** (sonucu doğrudan değiştiriyor) |
| `Master_Butce` | USD; **2027 bilet fiyatları EUR** | *"2027 aylık USD/EUR kuru bütçelenmediği için çevrim yapılmadı"* — **açık veri boşluğu** |
| `FINANSAL_KONTROL` | USD | Kalem seti gemiye uygun değil (aşağıda) |
| `BLUE_SAPPHIRE…2027` | USD | Bilet fiyatları da $ olarak girilmiş → **çevrim yapılmamış** |
| `Cruise_Gemisi…` | USD | Yakıt $1.450/ton, liman $20.000/uğrama, sigorta $25/GT, $75/kişi |
| `2027 FİYAT ÇALIŞMA` | **USD + EUR karışık** | Master'ın "USD'ye çevrilmemiş tek boşluk" dediği kaynak |
| `VK_EXCELLER` | EUR (ciro, PP, acente) + USD (maaş) | Acente alacakları kur riski taşır |

**Kur duyarlılığı en yüksek kalemler:** DE-03 Enerji (4,9–5,6 M $) · DE-04 Liman (4,1–5,3 M $) · OE-01 Personel (3,1–3,5 M $) · sigorta ($/GT). Liman ve yakıt sözleşmeye bağlı olduğundan EUR/USD hareketi doğrudan kâr marjını değiştirir.

**Önemli gözlem:** 2026 bütçe 2027'ye göre TRY bazlı **nominal gider artışı göstermiyor** (EUR/TL %23,6, USD/TL %22,3 artarken OE-01 Personel USD'si yalnız %13,2 artıyor, OE-02 Yiyecek-İçecek USD'si **%11,4 azalmış**). Kur etkisi ile hacim etkisi ayrıştırılmamış.

## 2027 kapasite ve gelir

> ✅ **KARAR (2026-11-10): 700 yolcu.** 275 kabin / 550 yolcu seçeneği **elendi**.
> **Kalan:** kabin sayısı **293 mu 350 mi** — ikisi de 700 pax veriyor, ancak gelir tablosu 350 kabin üzerine kurulu. Bütçe ve fiyat tabloları 700 pax üzerinden yeniden kurulmalı. Kayıt: `acik-isler.md` K1 / A5.

| Kaynak | Kabin / yatak / pax | Durum |
|---|---|---|
| `2027 FİYAT ÇALIŞMA` (HEDEF KABIN: 5+30+25+175+30+10) | 275 / 550 | ❌ **Elendi** (550 ≠ 700) |
| `Cruise_Model_Hata_Analizi` Hata #1 | 275 / 550 | ❌ **Elendi** |
| `2026/2027_Budget` "Veri" sat.18-19 | 293 / 700 | ✅ 700 pax · **kabin sayısı netleşmeli** |
| `Cruise_Gemisi…` Varsayımlar C5/C8 | 350 / 700 | ✅ 700 pax · **kabin sayısı netleşmeli** |
| `BLUE_SAPPHIRE…2027` Varsayımlar C6/C8 | C6=350 / C8=700 / C10=499,8 | ✅ 700 pax · **kabin sayısı netleşmeli** |
| `2027 FİYAT ÇALIŞMA` ADALAR sat.6 | "PAX: 700" | ✅ Tutarlı |

**Gelir etkisi:** 2027 toplam gelir **22.392.752,06 $** (BLUE SAPPHIRE modeli, 350 kabin varsayımı) ↔ **15.546.456,25 $** (iç 12.888.956,25 + dış 2.657.500) → fark **+6.846.295,81 (%+44,03)**. Modelin kendi kontrol bandı *"±%3 içinde olmalı"* → **ihlal edilmiş**. Kabin sayısı kesinleşmeden bu fark kapanmaz.

## 2026/2027 sonuç karşılaştırması

| Kaynak | 2026 net sonuç |
|---|---|
| `2026_Budget_Report` Özet sat.23 | **−1.486.006,05 EUR** (marj %−7,92) |
| `2026_Budget_Report` GERÇEKLEŞEN sayfası | −1.328.282,25 EUR |
| `Master_Butce` 3-Genel sat.39 | **−780.732,75 USD** (marj %−3,44) |
| `P_L_Report` sat.12 | **−4.451.251,28 USD** (9 ay, Oca–Eyl) |
| `VK_EXCELLER` GENEL BILGILER sat.35 | 4.451.000 ("Yıl Sonu Zarar") |

**Yıl sonu zarar tutarsızlığı:** VK 2024 → 11.129.000 / 2025 → 8.611.000; P&L sayfaları → 2024 −9.249.668,25 / 2025 −5.705.933,33.

## Enerji / yakıt

| Kaynak | Yıllık enerji (yakıt) |
|---|---|
| `2026_Budget_Report` DE-03 sat.38 | 4.904.000 $ |
| `2027_Budget_Report` DE-03 sat.38 | 5.300.721,50 $ |
| `2027 FİYAT ÇALIŞMA` TOPLAM BUTCE sat.5 | 4.551.320,30 $ (2027 sezon) |
| `BLUE_SAPPHIRE…2027` PL_Ozeti sat.13 | 5.592.687,41 $ (sezon + kış) |

**Yakıt birim fiyatı:** 1.450 $/ton ("muhafazakâr", `Cruise_Gemisi…` Varsayımlar sat.23) · **1.245 $/ton** (2027 gerçeği) · 1.150 $/ton (2026 bütçe). `Cruise_Model_Hata_Analizi` Ozet sat.20: *"gerçek etkin fiyat ~$1.245"*. Modelin kontrol bandı: ±%3.

## Liman

| Parametre | Değer | Kaynak |
|---|---|---|
| Yıllık liman ücreti | 2026: **5.285.066 $** · 2027: **5.165.066 $** (Kas/Ara liman ücreti 84.467 → 24.467 düşürülmüş) | DE-04 sat.55 |
| Liman toplamı (2027 modeli) | **4.115.666,77 $** (206 × 19.979) | `2027 FİYAT ÇALIŞMA` TOPLAM BUTCE sat.6 |
| Liman uğrama sayısı | **206** (≈5,08/sefer) ↔ **~162** (sefer × 4) | `Cruise_Gemisi…` Varsayımlar sat.42 · Hata #9 (*"4,66 günlük turda imkânsız"*) |
| Başı port ücreti (ADALAR) | 73.504,35 (3G) / 85.895,24 (4G) / 90.895,24 (5G) ↔ model 20.000 $/uğrama | `2027 FİYAT ÇALIŞMA` ADALAR sat.4-6 · Hata #9 (*"ADALAR ort. $13-16k, $20k yüksek"*) |

## Personel

| Kaynak | Kişi / maliyet |
|---|---|
| Kapasite bazlı | **420** (700 × 0,6) · 1.912 kişi-ay (bütçe Veri) · 2.596 kişi-ay (Master) |
| Fiili bazlı | **315** (700×0,6) · **309,69** (model dağılımı) · 310 (VK 2026) |
| `2027 FİYAT ÇALIŞMA` TOPLAM BUTCE sat.7 | **5.279.880 $** |
| `BLUE_SAPPHIRE…2027` Personel sat.31 + PL_Ozeti sat.12 | **4.315.837,68 $** → **963.042,32 $ fark** |
| `2026_Budget` OE-01 "Genel Toplam" | 1.912 (satır toplamı **1.730** — Master doğru olanı seçmiş) | 
| IT departmanı (Nisan) | 2026 Veri: 2 (toplam 20) · 2027: 0 (toplam 18) | OE-01 sat.14 · 2-Personel sat.13 |

## Kış (lay-up) dönemi

| Parametre | Değer | Kaynak |
|---|---|---|
| Süre | **174 gün** (gerçek, 23.10.2025–14.04.2026) ↔ 158 / 168 gün | `Cruise_Gemisi…` Kis_Bekleme sat.9 · `BLUE_SAPPHIRE…2027` Varsayımlar sat.58/60/64 |
| Yakıt | **934,9 ton** (gerçek) ↔ 705,6 / 743 ton | `Cruise_Gemisi…` sat.14 · `BLUE_SAPPHIRE…2027` Yakit sat.20 |
| İskelet kadro | 48 kişi (Deck 21 + Engine 19 + Otel 8) ↔ VK'da Güverte 48 + Makine 47 + diğer 215 = 310 | |

## Gıda, doluluk, diğer

| Parametre | Değerler | Kaynak |
|---|---|---|
| Gıda personel iaşe gün sayısı | 240 (formül) ↔ 365 (açıklama) ↔ 200 (yeni model) | `Cruise_Gemisi…` Gida sat.10 · Hata #8 |
| Yolcu gıda birim maliyeti | 18 / 14 / 17 $ | Hata #8 |
| Yolcu doluluğu | %**71,4** (gelir) ↔ %**75** (gider); 2027 bütçe aylık %54,6–%100 | Hata #5 · `2027_Budget` Veri sat.30 |
| **2026 bütçede kabin doluluk Tem–Eki %102,39** (>1) — fiziksel olarak doğrulanmalı | | `2026_Budget` Veri sat.30 |
| Yedek parça katsayısı | %**70** ↔ %**25** (model) ↔ sektör %15–25 | `Cruise_Gemisi…` Varsayımlar sat.37 · Hata #10 |
| Komisyon oranı | %**7,5** (fiyat çalışması formülü) ↔ %**8,9** (VK acente verisi: 999.996,98 / 11.244.525,56) | `2027 FİYAT ÇALIŞMA` sat.12 · `VK_EXCELLER` İLK 25 ACENTE sat.28 |
| Bilet ortalaması | 745,67 / 967,72 **EUR** ↔ 695 / 895 **$** | `Master_Butce` 1-Fiyat sat.23-24 · `Cruise_Gemisi…` Kabin sat.27-28 |
| 2027 kabin fiyatları | EUR 479/689/649/789/999… ↔ 449/646/594/722/1006 | `Master_Butce` 1-Fiyat sat.7-17 · `BLUE_SAPPHIRE…2027` Fiyat_Gelir sat.6-16 |
| Sefer karması | **51 sefer** (23×3G + 24×4G + 4×6G) ↔ 56 satır | `2027 FİYAT ÇALIŞMA` TOPLAM BUTCE sat.12-18 |
| Faal / sefer günü | 216 (2026) / 197 (2027) ↔ 189 | `2026/2027_Budget` Veri sat.13 · `2027 FİYAT ÇALIŞMA` sat.3 |

## Bulk Carrier işletme ekonomisi

**Durum:** Sunum **2023** tarihli, genel eğitim düzeyinde, BLUE SAPPHIRE ile ilişkilendirilmemiş. Maliyet tablosunda **revizyon, tarih, yazar, para birimi, IMO/bayrak bilgisi yok**; gemi adı "MV BULK CARRIER" (gerçek gemi adı değil). **Teslim tarihi, kapı (milestone) veya karar kaydı yok.**

| Parametre | Değer |
|---|---|
| Satın alma maliyeti | 6.000.000 USD |
| DWT | 11.981 ton |
| Mürettebat | 18 kişi · 65.250 USD/ay · 783.000 USD/yıl |
| En yüksek maaş | Captain 9.500 · Chief Engineer 9.000 USD/ay |
| Sabit gider | 151.930 USD/ay · 1.823.160 USD/yıl · "Daily Running Cost" 4.994,96 USD/gün |
| Değişken gider | 138.983,55 USD/ay · 1.667.802,60 USD/yıl |
| Yakıt | VLSFO 120.606,35 USD/ay · MGO 144.610,40 USD/ay |
| Navlun geliri | 479.240 USD/ay · 5.750.880 USD/yıl (ayda 2 sefer) |
| Hurda | 3.500 t light ship × 250 $ = 175.000 USD/yıl |
| Satış fiyatı (5 yıl amortisman) | 1.200.000 USD/yıl |
| Komisyon | 14.377,20 USD/ay (açıklamada "%4" — hesap **%3**) |
| Çevrim süresi | 14,67 gün (4 gün yükleme + 3,33 seyir + 4 gün boşaltma + 3,33 dönüş) |
| Yakıt tüketimi | iskele 0,054 t/saat · seyir 0,5 t/saat · jeneratör 2 × 300 kW, 180 gr/kW |
| Aylık yakıt hacmi | iskele 20,736 t + seyir 160,027 t |
| Sigorta | H&M 15.000 · ferdi kaza 1.200 · P&I 15.000 USD/ay |
| Leasing / kredi ödemeleri | **0** (finansman yok varsayımı) |
| **Net kazanç — amortisman hariç** | **188.326,45 USD/ay** |
| **Net kazanç — 5 yıl amortisman dahil** | **302.909,78 USD/ay** (KAPAK: "Aylık Kar Beklentisi") |

> **İki "net kazanç" tanımı %61 fark yaratıyor** (114.583,33 USD/ay = satış 100.000 + hurda 14.583,33 amortismanı). KAPAK'taki ham ondalık (302909.7833333333) formülsüz.

## Tespitler — şablon ve yer tutucu kalıntıları

1. **`FINANSAL_KONTROL_TABLOSU-SUNDRY`:** satır 1'de **"GEMİ ADI: XXX"**; kalemler dökme-yük gemi şablonundan (kumanya, kaptan ikramı, **navlun "5X 3150 TON ÇİMENTO (7 USD/TON)"**, boğaz fener sağlık) — cruise gemiye uyumsuz; yakıt/leasing/kiralama komisyonu bütçesi **0**.
2. **Döviz Forecast sayfası (her iki bütçe):** 2022 verisi (USD 9,80→10,94; EUR 11,40→12,88).
3. **Changelog ve Özet başlıkları:** "**Atg Hotels - 2022 Bütçe Çalışması**" (2026 ve 2027 dosyasının ikisinde de).
4. **"Cruise Bilgileri" başlığı:** "Selectum Blue Cruise - **2024** Bütçe Çalışması" (ikisinde de).
5. **2027 dosyasında ana sayfa adı "2026 BÜTÇE TABLOSU"**; 2026 dosyasında aynı veri iki kopyada.
6. **"Açıklamalar" md.3:** *"merkez tarafından belirlenen enflasyon oranı 2024 yılı için …. dir"* → placeholder.
7. Index ve Dashboard sayfaları: 31 sütun "**Pending**".
8. **Konaklama KDV Oranı** boş; Kılavuz md.13 "KDV oranı bilgisi ekle" açık.
9. Boş bütçe alanları: "Aylık Enerji Birim Fiyat Tablosu" ve "Aylık Enerji Tüketim Tablosu"; **OE-12 Merkez Ofis Payı** (tamamı 0); tüm NI-111/NI-01/NI-02/NI-03/NE-02 sayfaları (tamamı 0); 2027 dosyasında **GERÇEKLEŞEN sayfası hiç yok**.
10. **2027 "01-Bakım Onarım Maliyetleri" sayfası 2026 rakamlarını taşıyor** (Otel −4.807,69/ay; Teknik −32.673,27/ay; Güverte −8.900,99/ay).
11. **Kılavuz "To do list" 13 madde açık.** Notlarda ayrıca: *"Satış konaklama bütçelediğinde toplamı değil sadece oda konaklamayı bütçeliyor"* · *"Dolar Kırılım çarpanı olacak"* · *"Opearasyon Gelirleri Banket Geliri eklendi - Kontrol et"* · *"İk ya personel maliyetleri bütçesi istenecek"* · *"Çamaşır yıkama birim fiyattan olacak"* · *"Spa Maliyeti ayrı bütçeklenecek"* · *"Spa geliri de kiracının altından çıkacak"* · *"Satış pazarlama bütçesi ilhan dan istenecek"* · *"Merkez ofis payı biz belirleyeceğiz"*.
12. **Changelog açık madde:** "Maaş Ortalaması **Serkan bey** tarafından tekrar kontrol etmesi gerek".
13. **`VK_EXCELLER` "Sayfa1"**: etiketsiz senaryo blokları (18.900.000 / 16.600.000 / 16.800.000 / 14.500.000; Sefer 40 vs 32; Kabin 566,94 vs 619,02); GENEL BILGILER sat.32-35'te "Yıl Sonu Zarar" altında iki etiketsiz sayısal sütun.
14. **`P_L_Report` "2025" sayfası** kalem bütünlüğüyle 2024 sayfasının değerlerini tekrar ediyor ve "01-Operasyonel Kar-Zarar" O sütunu −1.463.813,02 yazıyor — **2025 verisi doğrulanmamış**.
15. **`Cruise_Gemisi` `Nasil_Kullanilir` sat.35:** *"Sadece Sigorta için doğrudan bir gerçek P&L kalemi yoktu — **hâlâ tahminidir**."*
16. `2027 Fiyat Çalışması`'nda sefer kayıtları `1900-01-01 00:00:00` boş dönüş saatleri ve aynı güne iki giriş.
17. **VK "2027 FİYATLAR" sayfasında** 2026 karşılaştırma bloğunda açıklamasız "60 | 67.5" hücreleri.

## Karar gerektiren en yüksek etkili maddeler

1. **Kapasite kararı** (275/550 · 293/700 · 350/700) — tek karar 2027 gelirini ~%44 değiştiriyor → **Genel Müdür**
2. **Tek para birimi ve tek bilet fiyat tablosu** → Genel Müdür
3. **2027 aylık USD/EUR kuru** → Accounting
4. **Komisyon oranı** (%7,5 mi %8,9 mu) → Genel Müdür
5. **Yakıt birim fiyatı** (1.150 / 1.245 / 1.450) → Operations Manager
6. **Liman uğrama sayısı ve başı port ücreti** → Operations Manager
7. **P&L mutabakatı** (4 farklı 2026 sonucu) → Accounting
8. **Bulk Carrier yatırım kararı ve finansman yapısı** (kredi satırı 0) → Genel Müdür
9. **Şablon kalıntılarının temizlenmesi** ("Atg Hotels 2022", "Selectum Blue Cruise 2024", 2022 döviz forecast, "GEMİ ADI: XXX") → Genel Müdür

## Kaynak referansları

`C:\Users\ilkerdo\Desktop\İlker Yedek\Son Çalışmalar\` altındaki yukarıda listelenen 12 dosya
