# Karar ve Açık İş Kaydı — Son Çalışmalar

**Kaynak:** `C:\Users\ilkerdo\Desktop\İlker Yedek\Son Çalışmalar` · **Sahiplik matrisi:** `gorev-dagilimi.md`
**Son güncelleme:** 2026-11-10

Bu dosya, çalışma kümelerinden çıkan maddelerin **karara bağlanmış** ve **açık kalan** olarak ayrımını tutar. Kaynak dosyalarda hiçbir imza, onay tarihi veya versiyon numarası bulunmadığı için bu kayıt, kararların tek izlenebilir yeridir.

## Karara bağlanmış maddeler

| # | Konu | Karar | Karar sahibi | Sonuç / kalan iş |
|---|---|---|---|---|
| K1 | **2027 kapasite** | **700 yolcu** | Kullanıcı (2026-11-10) | 275 kabin / 550 yolcu seçeneği **elendi**. Kalan: kabin sayısı **293 mu 350 mi** — ikisi de 700 pax veriyor ancak gelir tablosu 350 kabin üzerine kurulu (22.392.752 $). Bütçe ve fiyat tabloları 700 pax üzerinden yeniden kurulmalı |
| K2 | **PMS tedarikçi seçimi** | **Alesta PMS kabul edildi** | Kullanıcı (2026-11-10) | Teklif **AQ-2026-002, 11.11.2026'ya kadar geçerli** → 29 günlük imza penceresi. Kalan: sözleşme şartları, donanım bütçesi, veri aktarımı, 366/382 kabin mutabakatı, ISM/siber değerlendirme |
| K3 | **A/E system oil (Taro 40 XL)** — 200 L stok / 4.800 L aylık tüketim | **Kullanıcı tarafından düzeltildi** | Kullanıcı (2026-11-10) | Kapandı — yeniden açılmadı. `stok-kimyasal-ve-yag-raporlari.md` ve `teknik-bakim-ve-alarm-analizi.md` güncellendi |
| K4 | **PROGRESS LM3 GREASE negatif stok (−12)** | **Kullanıcı tarafından düzeltildi** | Kullanıcı (2026-11-10) | Kapandı — Düzeltme #26 uygulanmış kabul edilir |

## Açık kalan işler — dikkate alınacak

Aşağıdaki maddeler **açık** olarak kayıt altındadır; sahiplik `gorev-dagilimi.md` matrisindeki ilgili satırlarla aynıdır.

| # | Açık iş | Sahip | Kaynak | Öncelik notu |
|---|---|---|---|---|
| A1 | **Alarm logu aksiyonlarının yürütülmesi**: 23 SPARE kanalın inhibit/disable edilmesi; 31 toplu olayın haberleşme/besleme/PLC-MMI yeniden başlatma kayıtlarıyla karşılaştırılması; sahte alarmlarda on-delay/histerezis/deadband ve running-inhibit parametrelerinin gözden geçirilmesi; bloklama koşulunun emniyet fonksiyonu açısından doğrulanması; **Aksiyon_Listesi'nin "Durum" ve "Sorumlu" sütunlarının doldurulması** (124 maddenin 116'sı boş) | Teknik Müdür (teknik kısım) + DPA (durum/sorumlu ve denetim izi) | `teknik-bakim-ve-alarm-analizi.md` | Alarm gecikmesi/histerezisi kalıbı 15 YÜKSEK maddenin 12'sinde tekrar ediyor; kök neden alanı kalıp bazında, sahada teyit gerekiyor |
| A2 | **MLC dinlenme süresi kanıtının oluşturulması**: 10 h/24 h, 77 h/7 gün, 10 saatin ≤2 döneme bölünmesi (1'i ≥6 h, boşluk ≤14 h), nöbetçi istisnası (3 dönem). Mevcut dosyalarda **nöbet çizelgesi, vardiya planı, dinlenme kaydı veya saat/günlük formu yok**; `Rotation Plan` 304 kişiden 1 satır; `Contract Length = 3` 77 saatlik kurala kanıt değil | Master + DPA (iç kontrol) + HR Manager | `kadro-murettebat-ve-maas.md` | **Yasal gereklilik.** SQEMS CH 4.2 iç kontrol, CH 3.4.6 rotasyon ve yorgunluk |
| A3 | **Requisition log sheet'in düzeltilmesi**: `PO-GENERATE` sayfasının işletilmesi ve 30 aktif kayda PO numarası verilmesi; **Rev'den sessizce çıkan 3 talebin** (PO-2026-03-0005, -06-0001, -07-0016) teslim/ödeme kanıtının bulunması; "SİLİNECEK İPTAL" işaretli kaydın satırdan düşülmesi; 15 gün kuralının kanıtının tutulması | Purchasing + Accounting + DPA (iç kontrol) | `itinerary-yakit-ve-ikmal.md` | PO-2026-06-0001'de "%50 ödemesi yapıldı", PO-2026-07-0016'da "ödemesi yapılacak" — teslim kanıtı olmadan ödeme yapılmış |
| A4 | **BLUE CARRIER 2 yangınında yanan iki baş air compressor** talebinin sigorta süreci ve yeni sipariş bütçesi (PO-2026-07-0010 / 0017) | Genel Müdür (P&I sigorta) + Accounting + Purchasing | `itinerary-yakit-ve-ikmal.md` | Not: "TRANSFERDE YANDI, SİGORTADAN PARASI ALINACAK" |
| A5 | **2027 kabin sayısının kesinleştirilmesi** (293 mu 350 mi) ve gelir tablosunun buna göre kurulması | Genel Müdür + Accounting | `butce-finans-ve-gemi-ekonomisi.md` | K1 sonrası kalan tek bütçe belirsizliği |
| A6 | **Alesta sözleşme şartlarının kesinleştirilmesi**: minimum süre, fesih/iptal, SLA ve kesinti taahhüdü, yenileme, lisans denetimi, veri çıkış formatı ve teslim süresi, özel fiyat/indirimlerin kalıcılığı (%54,7 toplam indirim, 7 kalem %100), seyahat/gün aşımı tavanı | Genel Müdür + DPA + Accounting | `yatirim-projeleri-ve-teknoloji.md` | Teklif geçerliliği 11.11.2026 |
| A7 | **PMS donanım ve ağ bütçesi**: POS terminali/PC/yazıcı/tablet/telefon, Windows ve SQL Server lisansları, ağ kurulumu ve kablolama, ağ sertifikasyonu — teklifte kapsam dışı | Teknik Müdür + Accounting | `yatirim-projeleri-ve-teknoloji.md` | Gerçek TCO bu kalemlerle büyür; iki teklifte de eşit muafiyet |
| A8 | **PMS veri aktarımı (Fidelio/RESCO → Alesta) ve cut-over planı** — hangi veri, hangi format, kim doğrulayacak | Teknik Müdür + IT Manager + Hotel Ops. | `yatirim-projileri-ve-teknoloji.md` | Alesta'da 10 ücretsiz adam-gün; fazlası 950 EUR/gün |
| A9 | **PMS siber/ISM değerlendirmesi**: veri işleme yeri (Alesta Central ile kara ofisinden canlı izleme), siber sorumlu ataması, User Logs yetkileri, ISM etkisi, Safety modülünün SOLAS toplanma prosedürüyle uyumu | Teknik Müdür + DPA | `yatirim-projeleri-ve-teknoloji.md` | Hiçbir teklif/analiz dosyasında değerlendirilmemiş |
| A10 | **PMS kabin mutabakatı: 366 mu 382 mi** — teklif, kurulum, fiyatlama ve sertifika tarafında hangisinin esas alınacağı | Genel Müdür + Operations Manager + Hotel Ops. | `yatirim-projeleri-ve-teknoloji.md` | Alesta 366, CruisePAL 382/764 pax; analiz "Kritik risk" olarak işaretlemiş. K1 sonrası 700 pax teyitli, kabin sayısı hâlâ net |
| A11 | **Tek para birimi ve tek bilet fiyat tablosu** (EUR/USD karışık, 4 farklı fiyat seti, bilet ortalaması 745,67/967,72 EUR ↔ 695/895 $) | Genel Müdür + Accounting + Hotel Ops. | `butce-finans-ve-gemi-ekonomisi.md` | |
| A12 | **2027 aylık USD/EUR kurunun belirlenmesi** (açık veri boşluğu) | Accounting | `butce-finans-ve-gemi-ekonomisi.md` | |
| A13 | **Komisyon oranının kesinleştirilmesi** (%7,5 formül ↔ %8,9 acente verisi) | Genel Müdür | `butce-finans-ve-gemi-ekonomisi.md` | |
| A14 | **Yakıt birim fiyatı** (1.150 / 1.245 / 1.450 $) ve tüketim kaynağının seçilmesi (itinerary 3.655,68 ton ↔ bütçe DE-03 392+560+570+550+550+530+462 ton) | Operations Manager + Teknik Müdür | `butce-finans-ve-gemi-ekonomisi.md` | |
| A15 | **P&L mutabakatının kapatılması** — 2026 için dört farklı sonuç: −1.486.006,05 EUR (bütçe) / −1.328.282,25 EUR (gerçekleşen) / −780.732,75 USD (Master) / −4.451.251,28 USD (P&L 9 ay) / 4.451.000 (VK) | Accounting + Genel Müdür | `butce-finans-ve-gemi-ekonomisi.md` | `P&L Report` "2025" sayfası 2024'ün kopyası — 2025 verisi doğrulanmamış |
| A16 | **Bütçe dosyalarındaki şablon kalıntılarının temizlenmesi** — "Atg Hotels - 2022 Bütçe Çalışması", "Selectum Blue Cruise - 2024", 2022 döviz forecast, `FINANSAL_KONTROL`'da "GEMİ ADI: XXX" ve çöp-yük gemi kalemleri, 2027'de 2026'nın kopyası olan sayfalar, MERKEZ OFİS PAYI = 0 | Genel Müdür + Accounting + Operations Manager | `butce-finans-ve-gemi-ekonomisi.md` | Belge kontrolü ve denetim izi |
| A17 | **Bulk Carrier net kazanç tanımının tek tanıma bağlanması** — 188.326,45 (amortisman hariç) ↔ 302.909,78 USD/ay (dahil), %61 fark; komisyon açıklaması %4 ama hesap %3; jeneratör tüketimi tek jeneratörün değeri; DWT 11.981 ↔ 3.500 t light ship bağı | Accounting + Operations Manager | `butce-finans-ve-gemi-ekonomisi.md` | |
| A18 | **Tender istasyon ölçümü ve A/B senaryo kararı** — ilk 4 haftalık ölçüm yapılmamış, karar verilmemiş; ölçülebilir veri eksik (bot boy/en/empty/yüklü/motor/davit SWL fotoğraflarda yok) | Teknik Müdür | `yatirim-projeleri-ve-teknoloji.md` | Ölçüm olmadan senaryo seçilemez; T0 = 02.11.2026 varsayımı |
| A19 | **Tender onay kapsamının kesinleştirilmesi** — SOLAS III, LSA Code, lifeboat tip onayı, kıyı devleti/bayrak değerlendirmesi; "Gezi teknesi CE belgesi tek başına 150 yolculu ticari işletme için yeterlilik kanıtı kabul edilmemelidir" | DPA | `yatirim-projeleri-ve-teknoloji.md` | |
| A20 | **Tender eş şartnameli fiyat toplama** — en az 3 firma, teslim yeri/tarihi/geçerlilik şartları tanımlanmamış, hiçbir firmaya fiyat talebi gönderilmemiş | Purchasing + Genel Müdür | `yatirim-projeleri-ve-teknoloji.md` | |
| A21 | **Tender Rev. 1** — boyut/maliyet setinin onaylı üretici teklifine dönüştürülmesi; +3–6 ay (yeni lifeboat tip onayı veya bağımsız 100 nm kapsamı) program etkisi | DPA + Genel Müdür + Purchasing | `yatirim-projeleri-ve-teknoloji.md` | |
| A22 | **Minimum stok / reorder seviyelerinin ve SKT takibinin tanımlanması** — 13 dosyanın hiçbirinde yok; Eylül'de 16 kimyasal + 4 yağ sıfır stokta, kimyasal girişi 0 | Teknik Müdür + Purchasing | `stok-kimyasal-ve-yag-raporlari.md` | Kıtlık eşiği olmadan satın alma alarmı kurulamıyor |
| A23 | **Kimyasal tehlike sınıflandırması** (UN/H-kodu/SDS referansı) — depoda hidroklorik asit, hidroklorik asit %33-35 ve %12-15 hipoklorit var; tatbikat gerekçesi doğrudan bu stoğa dayanır | Teknik Müdür + DPA | `stok-kimyasal-ve-yag-raporlari.md` | |
| A24 | **Düzeltilmiş ledger ile imzalı aylık rapor arasındaki 9 kalemlik ayrışmanın hangisinin geçerli olduğunun kararlaştırılması** (belge kontrolü) | DPA + Teknik Müdür | `stok-kimyasal-ve-yag-raporlari.md` | İki belge seti gemide aynı anda tutuluyorsa hangisinin esas olduğu belirsiz |
| A25 | **Stok değerleme ve para birimi alanının eklenmesi** — 13 dosyanın hiçbirinde değer/fiyat sütunu yok; SQEMS CH 3.4.10 fiyat veritabanı bu veriyle karşılanamıyor | Genel Müdür + Purchasing + Operations Manager | `stok-kimyasal-ve-yag-raporlari.md` | |
| A26 | **Eylül TANK tüketim anomalisi** (16.580 L vs Ağustos 8.380 L, giriş yalnız 2.000 L) | Teknik Müdür + Chief Engineer | `stok-kimyasal-ve-yag-raporlari.md` | |
| A27 | **12 aylık raporun imza ve Remarks alanlarının** doldurulması; 6 dosyada sayfa adı/ay uyuşmazlığının düzeltilmesi | DPA | `stok-kimyasal-ve-yag-raporlari.md` | Kanıt/izlenebilirlik açığı |
| A28 | **MSMD'nin temin edilerek fiili kadroyla karşılaştırılması** ve eksik-kadro bildiriminin SKAN'a yapılması | Operations Manager + Crewing + DPA | `kadro-murettebat-ve-maas.md` | Hiçbir dosyada MSMD yok |
| A29 | **Beş ayrı engine kadro tablosunun** (39/22/21/19 pozisyon vs fiili 46) tek kaynağa indirgenmesi ve maaş para biriminin belirlenmesi | Operations Manager + HR + Accounting | `kadro-murettebat-ve-maas.md` | |
| A30 | **Belge geçerlilik boşluklarının kapatılması** — 3 kişide SB No/Exp boş, 1 kişide STCW=NO, 1 kişide süresi geçmiş SB, 31.03.2027'ye kadar 5 pasaport + 5 SB; CBA/SEA formlarının dosyaya eklenmesi; `Crew Confirmation` formlarının imzalanması (10 kişi, 46 kişi formda hiç yok) | HR Manager + Technical Manager + DPA | `kadro-murettebat-ve-maas.md` | SQEMS CH 3.4.6 |
| A31 | **Sözleşme vadesi ve rotasyon planının tamamlanması** — 10 kişinin Contract Max'ı geçmiş, 13 kişide başlangıç < imza, 1 satır 2028 | HR Manager | `kadro-murettebat-ve-maas.md` | |
| A32 | **2026 "Daily Total" konvansiyonunun düzeltilmesi** (KOS/SAMOS/PATMOS satırlarında 3,85/2,10/5,04/4,97/12,04 fazlalık) — düzeltilmeden dosya bunker planlama temeli olamaz | Operations Manager | `itinerary-yakit-ve-ikmal.md` | |
| A33 | **2026/2027 itinerary dosyalarının onaylı revizyon olarak yeniden düzenlenmesi** — hazırlayan, onaylayan, revizyon no ve tarih alanları yok; hiçbir dosyada imza var | DPA | `itinerary-yakit-ve-ikmal.md` | SQEMS CH 7.16 §1.14 gereği gemi yorumuna açık onaylı plan |
| A34 | **SQEMS CH 7.17.2 alternatif sefer planının** (sığınak limanlarıyla) oluşturulması — mevcut dosyalarda yok | Master + Operations Manager + Genel Müdür | `itinerary-yakit-ve-ikmal.md` | |
| A35 | **Bunker fiyatlarının para biriminin ve geçerlilik süresinin** belirlenmesi (1307/1590/1510/1035/990) | Accounting + Purchasing | `itinerary-yakit-ve-ikmal.md` | Hiçbir dosyada para birimi yazılı değil |
| A36 | **Kış bakım programında "Cost" sütununun doldurulması** (51 kalemde tamamen boş) ve bütçe/sapma takibi | Accounting + Teknik Müdür | `teknik-bakim-ve-alarm-analizi.md` | 410.000 tahminle gerçekleşme arasında takip yok |
| A37 | **Yedek parça darboğazlarının kapatılması** — Jacuzzi pH/klor kartı, SPA ısıtma elemanları (stokta hiç yok), kabin termostat/aktüatör 25 adet açık, AHU K9-03 blower, provision plant LT kompresör 4 (2 yıldır çalışmıyor) | Teknik Müdür + Purchasing | `teknik-bakim-ve-alarm-analizi.md` | 1.2 kaleminde uzun teslimli siparişler için teslim tarihi yok |
| A38 | **Alarm sınıflandırma mantığının sistem dokümanıyla teyidi** (bloklama koşulu, emniyet fonksiyonu doğrulaması; Error/FAIL/C-OFF/HWBLK/OPBLK tanımları) | DPA + Teknik Müdür | `teknik-bakim-ve-alarm-analizi.md` | |
| A39 | **Tüm çalışma dosyalarının belge kontrolüne alınması** — revizyon no, tarih, hazırlayan, onaylayan alanlarının eklenmesi | DPA + Genel Müdür + Teknik Müdür | `gorev-dagilimi.md` | Hiçbir dosyada imza, onay tarihi veya versiyon numarası yok |

## Kapandı — kaynak dosyada düzeltildi, izlemeye gerek yok

| Konu | Durum |
|---|---|
| A/E system oil (Taro 40 XL) — 200 L stok / 4.800 L aylık tüketim | Kullanıcı tarafından düzeltildi (2026-11-10) |
| PROGRESS LM3 GREASE negatif stok (−12) / Düzeltme #26 | Kullanıcı tarafından düzeltildi (2026-11-10) |

## Kaynak referansları

`context/kararlar.md` · `context/calisma-kumeleri/gorev-dagilimi.md` ve konu dosyaları
