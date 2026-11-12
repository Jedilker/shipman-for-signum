# Siber Güvenlik

Kaynak: `Cyber Security Manual`, 79 sayfa. Issued by D.P.A., Approved by General Manager, 15/01/2022, Issue 1. Şirketin imzalı **Cyber Security Policy** 15/04/2020 tarihlidir.

## Belge kapsamı

Bölüm 1 Giriş (siber güvenlik nedir, unsurları, denizcilik sektörünün kırılganlığı, gemi sistemlerinin dayanıklılığı, tehditler, saldırganların hedefleri, risk yönetimi ihtiyacı) · 2 Şirket Siber Güvenlik Politikası · 3 Tehditleri Tanımlama (ağ, bilgisayar, saldırı aşamaları) · 4 Zafiyetleri Tanımlama · 5 Risk Değerlendirme · 6 Koruma Önlemleri (parola, erişim, ağ, uygulama, değişiklik yönetimi, prosedürel, farkındalık) · 7 Acil Durum ve Müdahale Planı.

**Hukuki dayanak:** Çözümlenebilir bir SOLAS bölümü, IMO kararı veya genelgesi **yoktur**. Yalnız Ship Security Plan (SSP) §1.8 ve Şirket SQEMS §1.3 referans alınır. Risk yönetimi **CIA modeli** (Confidentiality, Integrity, Availability) üzerine kuruludur (§5.2).

## Politika taahhütleri (§2)

1. Güvenlik açığına açık sistemlerin gizlilik, bütünlük ve erişilebilirlik kaybından korunması · 2. Düzenleyici ve mevzuat gerekliliklerinin karşılanması · 3. Siber Güvenlik Acil Durum Planlarının üretilmesi · 4. Tüm personele eğitim imkânı · 5. Tüm ihlallerin (gerçek veya şüpheli) raporlanması ve araştırılması.

## Parola ve kimlik doğrulama

| Kural | Değer | Referans |
|---|---|---|
| Parola bileşimi | En az **1 büyük harf, 1 küçük harf, 1 rakam, 1 sembol** | §6.14.1 |
| Parola uzunluğu | En az **8 karakter** | §6.14.1 |
| Parola değiştirme sıklığı | "Sık" değiştirilir, tahmin edilmesi zor olmalı — belirli aralık verilmemiş | §6.14.1 |
| Parola saklama | Yapışkan not veya kâğıda düz yazım **yapılmaz** | §6.14.1 |
| Grup / ortak kimlik bilgisi | **Yasak**; ortak giriş yok, kimlik bilgisi paylaşımı yok | §6.10 (b) |
| İki faktörlü kimlik doğrulama | Hassas kaynaklara ve ağ üzerindeki varlıklara uzaktan erişim için **zorunlu** | §6.10 (c) |
| Üçüncü taraf erişimi | 2FA veya güçlü, kolay tahmin edilemeyen parola | §6.10 (e) |
| Uzaktan erişim hesap verilebilirliği | Tüm uzaktan erişimler güvenlik/doğrulama sistemlerinden geçer; eylemler kaydedilir; **sorumluluksuz erişim yok** | §6.10 (g) |
| Ayrıcalıklı hesaplar | Yalnız iş gereksinimi olan personel; belirli sistemlerle sınırlı; **ayrıcalıklı hesaplara internet erişimi yok** | §6.10 (h), (i) |
| Giriş başarısızlığı koruması | Parola tahminini önlemek için giriş başarısızlığı zaman aşımı | §6.10 (k) |
| Misafir kablosuz ağı | Kullanım takibi için giriş bilgileri zorunlu | §6.10 (j) |
| Ayrılma / hesap devri | Eski personel derhal yetkisiz kılınır; **genel kullanıcı adıyla hesap devredilmez** | §6.10 (m); §6.13.5 |
| Yönetici profilleri | Yalnız **kıdemli subaylara**; kullanıcı profilleri sistem değiştirmeye veya yeni program kurmaya izin vermemeli | §6.8 |
| Fiziksel güvenlik ekipmanı varsayılan parolaları | Kameralar, sensörler, elektronik kilitler, ağ erişimi: varsayılan parolalar değiştirilir, önemsiz olmayan ve kriptografik olarak güçlü | §6.3 (c) |

## Ağ ve iletişim

| Kural | Değer | Referans |
|---|---|---|
| Kablosuz ağ erişimi | Yalnız uygun yetkili cihaz ve personel; **güçlü şifreleme anahtarı** ile güvenceye alınır ve **düzenli olarak değiştirilir** | §6.5 |
| Kablosuz ağ sınıflandırması | Normalde her kablosuz ağ **kontrolsüz** kabul edilir; crew özel internet/misafir ağları **kontrolsüz ağlardan ayrılır** | §6.5 |
| Ağ bölümleme | Gemi içi ağlar **güvenlik duvarlarıyla** güvenli bölgelere ayrılır; bölge başına daha az bağlantı/cihaz daha güvenli; gizli ve emniyet açısından kritik sistemler **en korumalı bölgede** | §6.5 |
| Kontrollü / kontrolsüz ağ | Gemi operasyonu için kritik ağlar ve tedarikçilerin OT'ye uzak erişimi kontrol altında olmalı; kontrolsüz ağlar **yalıtılır** | §6.5 |
| Kara bağlantısı | VPN trafiği uluslararası kabul edilebilir standarda göre şifrelenir; sunucuların/computerların önünde **ateş duvarı**; **hem karada filtreleme hem gemi ateş duvarı** gerekir | §6.6 |
| IT → OT trafiği | IT kontrol sistemlerinden OT'ye tüm trafik **kısıtlanır ve filtrelenir**; OT'ye bağlanma yetkisi olan makinelerden sıradan protokoller (e-posta, FTP) **kısıtlanır** | §6.4 (b), (d) |
| OT / fiziksel güvenlik ayrımı | Fiziksel güvenlik sensörü beslemeleri üretim ağından **mantıksal olarak ayrı**; fiziksel güvenlik verisi kaydeden sistemler kontrol ağıyla **paylaşmamalı** | §6.3 (b); §6.4 (f) |
| Yazılım güncelleme kökeni | İmzalı kopyalar kullanılır; yalnız üreticilerle çalışılır | §6.4 (c) |
| İşletim sistemi güncelliği | En güncel işletim sistemi, tüm güvenlik güncellemeleriyle kurulur — **manuel §6.4(i) bu gemilerde ana işletim sisteminin hâlâ Windows XP olduğunu ve Nisan 2014'ten beri desteklenmediğini açıkça yazar** | §6.4 (i) |
| Ağ cihazı yapılandırması | Güvenlik duvarı, yönlendirici, anahtar yapılandırması | §6.5 |

## Yedekleme, kötü yazılım ve çıkarılabilir medya

| Kural | Değer | Referans |
|---|---|---|
| Yedekleme sıklığı | Tüm önemli dosyalar **haftalık** yedeklenir; PC ve dizüstü bilgisayarların haftalık yedeği alınır; yedekler **ofis dışında ayrı bir yerde** saklanır, tercihen bilgisayarın üzerinde değil | §6.9; §6.14.1 |
| Anti-virüs güncellemesi | Düzenli güncelleme; en az imza dosyaları; tarama motoru da güncellenmeli; "ayda **500'den fazla** yeni virüs keşfediliyor" | §6.9 |
| Kişisel bilgisayarlarda anti-virüs | Gemideki **tüm** işle ilgili kişisel bilgisayarlarda kurulu, bakımlı ve güncel; gemi bilgisayarları ofis seviyesinde korunur | §6.7 |
| Çıkarılabilir medya genel kuralı | Kontrolsüz ve kontrollü sistemler arasında bilgi aktarımı için **normalde kullanılmaz**; kontrol ağına bağlı olmayan bilgisayardaki medya kullanılmadan önce taranır; gemide tarama imkânsızsa gemiye binmeden önce taranır, sonuç ve zaman belgelenir | §6.13.2 |
| Taranması gereken dosya türleri | Yük dosyaları ve yükleme planları; ulusal, gümrük ve liman makamı formları; ikmal ve yağlama yağı formları; gemi erzak ve provizyon listeleri; makine bakım dosyaları — **5 kategori** | §6.13.2 |
| USB/CD gönderimi | Yazılım veya veri içeren USB/CD, **IT Manager'ın önceden onayı olmadan** gemilere gönderilmez | §6.9 |
| Dış kaynaklı yazılım/veri | Şirket dışından disk/CD'den yazılım veya veri kopyalanmaz | §6.9 |
| Ziyaretçi bilgisayar erişimi | Hassas OT ağlarına erişim **yasak**; ziyaretçi bilgisayar/yazıcı erişimi için **kontrol ağlarından tamamen hava boşluğuyla (air-gapped) ayrı bilgisayar**; diğer tüm fiziksel erişilebilir bilgisayar ve ağ portlarında çıkarılabilir medya engelleyici; ziyaretçiler yazıcıya doğrudan USB bağlayabilir | §6.13.4 |

## Yazılım, yama ve değişiklik yönetimi

| Kural | Değer | Referans |
|---|---|---|
| Yama testi / beyaz liste | Sistem ve uygulama yamaları operasyonel sistemlere uygulanmadan önce **test ortamında** test edilir; yazılım test edilmiş ve onaylı ile sınırlı (whitelisting) | §6.11 (b), (c) |
| Değişiklik yetkilendirmesi | Donanım, yazılım, firmware ve mimari/yapılandırma yükseltmeleri için yetkilendirme süreci; kritik sistemlerde **beklenmeyen, gözetimsiz veya yetkisiz değişiklik yok** | §6.12 (a) |
| Değişiklik kayıtları | İş açısından kritik sistemler için **loglar, sistem şemaları ve değişiklik kayıtları** tutulur | §6.12 (c) |
| Zafiyet taraması | Şirket periyodik zafiyet taraması yapar; zafiyet bildirilen sistemlerin bağlantıları yama önceliğini belirler | §4.1 |
| Erişim izleme | Fiziksel koruma altındaki sistemler; yetkili personel logu düzenli güncellenir; ayrıcalıklı personel **işe alım öncesi tarama ve periyodik arka plan kontrolüne** tabidir | §6 |
| Gözetimsiz erişim | Kontrollü alanlara veya hassas sistemlere erişen, taranmamış personel **yetkili bir kişinin gözetimindedir** | §6 (c) |

## Bilinçlilik programı (§6.13.1)

En az **8 konu** zorunlu: e-posta ve phishing · internet, sosyal medya ve bulut depolama · kendi cihazlarınız · enfekte donanım/yazılım · kötü güvenlik pratiği · parola ve sertifikaların korunması · gözetimsiz üçüncü taraf teknisyenler · şüpheli faaliyeti tespit etme ve bildirme.

Seminarlar (5 konu): gözetimsiz bırakılan iş istasyonlarını kilitlemek; parolaları korumak; yetkisiz yazılım kullanmamak; sosyal medyanın sorumlu kullanımı; taşınabilir depolama ve bellek çubuklarının kötüye kullanımını önleme/kontrol.

Beceri eğitimi posterleri: **Personel ve gemiler için** erişilebilir olacak şekilde şirket merkezinde ve gemilerde asılır.

### Kompromise belirtilerleri (10)

Cevapsız veya yavaş sistem · beklenmeyen parola değişiklikleri veya kilitlenmeler · beklenmeyen program hataları · beklenmeyik disk alanı/bellek değişiklikleri · beklenmedik geri dönen e-postalar · ağ bağlantısı zorlukları · sık çökmeler · anormal sabit disk/işlemci etkinliği · beklenmeyen tarayıcı/yazılım/kullanıcı ayarı değişiklikleri.

## Olay müdahalesi (§7)

### Aşamalar

**1** Tanımla → **2** Hedefleri belirle ve araştır → **3** Uygun eylemi al → **4** Sistem, veri ve bağlantıyı kurtar.

### Müdahale planı asgari içeriği

Planın hangi sistemlere uygulanacağı · kapatılacak mı yoksa çalışır tutulacak mı · haberleşme bağlantılarının kapatılması · önceden kurulu güvenlik yazılımının etkinleştirilmesi · IT'de kimin aranacağı ve bağlantılar kesilirse ne yapılacağı — **5 kalem**.

### Olay müdahale planı (IRP) içeriği

Öğrenilen dersler · bildirim listeleri · iç iletişim planı · dış kurumlarla iletişim planı · personel/sistem tehlikeleri için kontrol planı · kurum dışına taşabilecek tehlikeler için kontrol planı · kurtarma planı — **7 kalem**.

### Uygulama kuralları

| Kural | Değer | Referans |
|---|---|---|
| Ekip büyüklüğü | En az **iki kişi**: biri olayları kaydeder, diğeri teknik görevi yürütür | §7.1 |
| Belgeleme | Tespitten sonuçlandırmaya kadar **her adım belgelenir ve zaman damgalanır**; her belge tarihlenir ve olay sorumlusu tarafından imzalanır; mahkemede delil olarak kullanılabilir | §7.1 |
| Önceliklendirme — işlevsel etki | Yok / Düşük / Orta / Yüksek — **4 kategori** | §7.1, Tablo 1 |
| Önceliklendirme — bilgi etkisi | Yok / Gizlilik ihlali / Mülkiyet ihlali / Bütünlük kaybı — **4 kategori** | §7.1, Tablo 2 |
| Önceliklendirme — kurtarılabilirlik | Normal / Destekli / Genişletilmiş / Kurtarılamaz — **4 kategori** | §7.1, Tablo 3 |
| **Araştırma tetikleyicisi** | **İşlevsel etki ≥ Orta** **veya** **Bilgi etkisi ≥ Mülkiyet İhlali** **veya** **Kurtarılabilirlik ≥ Genişletilmiş** | §7.1 (Tablo 1–3 sonrası) |
| Olay şiddeti ölçeği | Düşük / Orta / Yüksek (CIA kaybı) | §5.2 |
| İlk araştırma verileri | 1 Tarih/saat · 2 IP adresi (dahili veya harici) · 3 Port (kaynak/hedef), alan adı ve dosya · 4 Sistem (donanım üreticisi, işletim sistemi, uygulamalar, amaç, konum) — **4 kalem** | §7.2 |
| Takip araştırma adımları | 1 Daha ayrıntılı araştır · 2 Paydaşlara raporla · 3 Olay sonrası gözden geçirme · 4 Ders çıkar ve paylaş · 5 Anahtar bilgi, kontroller ve süreçleri güncelle · 6 Eğilim analizi — **6 adım** | §7.2 |
| Olay sonrası gözden geçirme soruları | 10 soru (personel/yönetim performansı, daha erken gerekli bilgi, kurtarımı engelleyen eylemler, öngörülmeyen olaylar, sonraki seferde fark, bilgi paylaşımı, düzeltici faaliyetler, öncü göstergeler, sonuçların risk değerlendirmesine beslenmesi, ders çıkarılan konular) | §7.2 |

### Sorumluluk ve iletişim

| Kural | Değer | Referans |
|---|---|---|
| Şirket olayı soruşturmacıları | **IT Manager / Information Security Manager** | §7.2 |
| Gemi olayı soruşturmacıları | **İlk: SSO (Ship Security Officer)** · **Takip: IT Manager / Information Security Manager** | §7.2 |
| Acil durum planlarının biçimi | Bilgi silme ve haberleşme kesintisi yaşanabileceği için **elektriksiz olmayan** biçimde bulunmalı | §7 |
| Gemide acil durum planı gerektiren olay türleri | Elektronik seyir ekipmanının kullanılamaz hâle gelmesi veya seyir verisi bütünlüğünün bozulması; GNSS dâhil harici veri kaynaklarının kullanılamaz hâle gelmesi veya bütünlüğünün bozulması; GMDSS dâhil temel kara bağlantısının kaybı; itici ve yardımcı sistemler dâhil endüstriyel kontrol sistemlerinin kullanılamaz hâle gelmesi; ransomware veya denial-of-service olayı — **5 tür** | §7 |
| Siber olay tatbikatı | Şirket periyodik olarak, kritik sistem, veri ve işlevleri etkileyen bir siber güvenlik olayını tanıma, kontrol etme ve kurtarma tatbikatı yapar | §7 |
| Masa başı tatbikat | Periyodik masa başı tatbikatları (felaket planlarının gözden geçirilmesi, yeni personel için başlangıç eğitimi, deneyimliler için tazeleme) | §7 |
| OT kaybı = ekipman arızası | Siber olay nedeniyle OT kaybı, **herhangi bir ekipman arızası gibi ele alınır**; mevcut acil durum planları gereksiz kılınmaz | §7 |
| Medya | Kaptan, medya taleplerine yanıt vermemeye güçlü biçimde tavsiye edilir; sorular rehbirin ana dilinden farklı bir dilde sorulursa soru netleşene kadar yanıt verilmez (SOPEP §5.4) | SOPEP §5.4 |

## Rol ve yetki

| Rol | Görev | Referans |
|---|---|---|
| Üst Yönetim | Güvenlik farkındalık/eğitim programlarında dayatılan davranışları uygulamakla yükümlü; karar için yeterli sıklık ve miktarında siber güvenlik bilgisi alır | §2, §6.2(b) |
| Bilgi Güvenliği Yöneticisi | Tüm bilgi/teknoloji işlemlerini ve altyapısını izler; iç/dış politika uyumunu izler; güvenlik olay müdahale programını tanımlar; bilgi güvenliği politikalarını başlatır/sürdürür; güvenlik risklerini belirler ve güvenlik denetçisi olarak görev yapar; politika ve prosedürleri belgeler; farkındalığı artırır; ağ üzerinde uygulanan güvenlik planlarını gözden geçirir; **IT, bilgi sistemleri ve veri güvenliği için tek hesap verebilirlik noktası** | §6.1, §6.2(c) |
| Bölüm Şefleri | Haberleşme sistemlerindeki sorunları ve arızaları **derhal IT Manager'a** bildirir | §6.1 |
| Gemi Kaptanı | Tüm personelin görevlerini etkili biçimde yerine getirebilecek biçimde iletişim kurabilmesini sağlar; Şirket Siber Güvenlik Politikası'na uygunluğu gözetir; gizli iletişimlerin gizliliğini korur | §6.1 |
| IT Manager | Gemilere USB/CD gönderimi ve dış disk/CD kopyalama için onay verir veya **reddeder**; şirket olaylarında ilk ve takip soruşturmacı; arıza bildirimlerinin alıcısı | §6.1, §6.9, §7.2 |
| SSO (Ship Security Officer) | Gemi siber güvenlik olaylarında **ilk** soruşturmacı; siber güvenlik acilen kıdemli yönetim düzeyinde devredilmemelidir | §7.2, §6 |
| Tüm yöneticiler | Politikayı kendi bölümlerinde uygulamaktan doğrudan sorumludur | §2, madde 4 |
| Her çalışan / mürettebat | Siber Güvenlik Politikasına uymaktan sorumludur | §2, madde 5 |
| Üçüncü taraf teknisyen / tedarikçi | Risk faktörü: gemi operasyonlarına ilişkin derin bilgi ve sistemlere tam erişim; erişim kısıtlanır, gözetim altında, 2FA/güçlü parola ile kimlik doğrulanır, çıkarılabilir medya bağlanmadan önce taranır | §6.13.2, §6.13.4, §6.13.5 |
| Ziyaretçiler (makamlar, teknisyenler, acenteler, liman memurları, sahip/operatör temsilcileri) | Gemide bilgisayar erişimi kısıtlanır; hassas OT ağ bilgisayarlarına yetkisiz erişim yasaktır | §6.13.4 |

## Saldırı ve tehdit arka planı

| Kural | Değer | Referans |
|---|---|---|
| Saldırı aşamaları | Keşif/Tanıma → Teslimat → İhlal → Etki — **4 aşama** | §3.4 |
| Teslimat vektörleri | Şirket çevrim içi hizmetleri (yük/konşeyenme takibi); kötücül dosya/bağlantı içeren e-postalar; yazılım güncellemesi olarak geçen enfekte çıkarılabilir medya; kimlik bilgisi toplayan sahte/m yanıltıcı siteler | §3.4 |
| Saldırı motivasyonları | Siber kötüye kullanım; aktivizm ("hacktivizm"); casusluk; organize suç; terörizm; savaş — **6** | §1.6 |
| Saldırı etki kategorileri | Yıkma; bozma; engelleme; geciktirme; caydırma; tespit; dikkat dağıtma — **7** | §1.7 |
| DDoS otomasyonu | Düşman bir host'u devre dışı bırakıp saldırı araçları yerleştirmek **5 saniyeden kısa** sürede; zayıf yapılandırılmış binlerce makine **bir saatten kısa** sürede ele geçirilebilir | §3.2.1.2 |
| DDoS ölçeği | Tarama fazı **100.000+** host yoklar; saldırı yüzlerce–binlerce ele geçirilmiş host gerektirir; **3–4** kontrol makinesi | §3.2.1.2 |
| DoS saldırı kategorileri | 1 Kıt kaynakların tüketimi · 2 Yapılandırma bilgisinin yok edilmesi/alterasyonu · 3 Ağ bileşenlerinin fiziksel yıkımı/alterasyonu | §3.2.1.2 |
| E-posta eki risk kategorileri | Çalıştırılabilir dosyalar; istismar edilebilir dosyalar; etkin olmayan dosyalar (ilk ikisi "etkin" içerik taşır) | §3.2.2.5 |
| Risk atama ilkesi | "Kusursuz" güvenlik peşinde koşulmaz; ekonomik, uygulanabilir ve sürdürülebilir kabul edilebilir bir risk duruşu aranır; **risk tolerans stratejisi** izlenen göstergelerle tanımlanır | §5.3 (b), (d) |
| Savunma derinliği | 1 Fiziksel güvenlik (SSP) · 2 Ağ koruması/bölümleme · 3 İzleme/saldırı tespiti · 4 Yazılım beyaz listeleme · 5 Erişim ve kullanıcı kontrolleri · 6 Çıkarılabilir medya ve parola prosedürleri · 7 Personel farkındalığı — **7 katman** | §1.8 |

## Gemideki siber güvenlik kapsamı

Belge yalnız gemi kimliğini ("BLUE SAPPHIRE", IMO 7822457) ve güverte bazlı dağıtım listesini içerir. **IP/host envanteri, kontrollü/kontrolsüz ağ listesi, adlandırılmış SSO/CSO, siber irtibat numaraları ve güvenlik seviyesi atamaları yoktur** — bunlar geminin Güvenlik Planı (SSP) ve SMS'ten gelmelidir.

## Kaynak referansları

- `context/kaynaklar/belgeler/Cyber Security Manual/CYBER SECURITY MANUAL.pdf` — §1–7
