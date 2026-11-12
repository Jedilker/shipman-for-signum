---
name: shipman-skill-yonetimi
disable-model-invocation: true
description: Shipman projesi için beceri dosyaları ve bağlam dosyaları oluşturma, güncelleme ve yönetme iş akışını yürütür; şablon kütüphanesini içerir. Sadece kullanıcı tarafından çağıdır.
---

# Shipman Skill ve Bağlam Dosyası Yönetimi

## Amacı

Bu skill, Shipman projesinde yeni bir **beceri dosyası** veya bir **bağlam dosyası** üretirken kullanılır. Projenin tüm üretilmiş belge tipleri için hazır şablonları taşır. `CLAUDE.md`'deki projeye özel kalıcı talimatlarını çoğaltmaz; onlarla birlikte çalışır.

## Ne zaman kullanılır

- Yeni bir gemi yönetimi becerisi (skill) yazılacaksa
- `context/gemi-bilgisi/` altına yeni bir konu bilgi dosyası eklenecekse
- Bir rolün görev ve yetkileri belgelenecekse
- Personele uyarı/disiplin halleri belgelenecekse
- Yeni bir çalışma kümesi işlenecek veya görev dağılımı çıkarılacaksa
- Karar ve açık iş kaydı tutulacaksa
- `context/kaynaklar/kaynak-indeksi.md` veya `context/README.md` güncellenecekse

## Zorunlu kurallar

- Üretilen her belge **cruise gemi yönetimiyle** ilgili olmalı.
- Kaynak, `context/kaynaklar/belgeler/` veya `context/kaynaklar/kaynak-indeksi.md` içinde kayıtlı gerçek bir kaynaktan gelmeli; kaynak bulunamazsa kullanıcıya bildir ve dur.
- **Mevzuata uygunluk kontrolü zorunludur:** konuyla ilgili yasal veya düzenleyici kısıt var mı? Varsa belgede belirtilir.
- **Her sayı, limit, tarih ve isim kaynağının kendi bölüm numarasıyla verilir.** Kaynakta olmayan sayı yazılmaz.
- **Çelişkiler sessizce düzeltilmez.** Kaynaklar arasında uyuşmazlık varsa dosyada "Tespitler" başlığı altında her iki değer ve kaynak dosyası belirtilir.
- **Kişisel veri kopyalanmaz.** Ad, pasaport no, denizcilik cüzdanı no, T.C. Kimlik No ve benzeri alanlar bağlam dosyalarına yazılmaz; yalnız toplu istatistik kullanılır.
- **Yayın, silme, dosya üzerine yazma veya dışarıya mesaj gönderme kesinlikle kullanıcı onayı ile olur.**
- Üretilen dosya `context/README.md` haritasına **aynı işlemde** eklenir; alt harita varsa (`context/gemi-bilgisi/README.md`, `context/calisma-kumeleri/README.md`) oraya da eklenir.

---

## Adımlar

1. **Hedef türünü belirle.** Aşağıdaki seçim tablosundan şablon seç. Emin değilsen kullanıcıya sor.
2. **`context/README.md` haritasını oku.** Aynı konuda zaten bir dosya var mı? Varsa yeni dosya açma, mevcut olanı güncelle.
3. **Kaynağı bul ve doğrula.** Kaynak PDF/DOCX/XLSX ise metin çıkar (bu model PDF okuyamaz; `pypdf`, `pdfplumber`, `PyMuPDF`, `python-docx` kullan). Ham veri klasörü dışındaysa önce kullanıcı onayı al.
4. **Mevzuata uygunluk kontrolü yap.** Konuyla ilgili yasal/düzenleyici kısıt var mı, hangi belgeye dayanıyor?
5. **Şablonu kopyala ve doldur.** Her bölümü kaynaktan doğrula; boş bırakılacak alan `<!-- ... -->` ile işaretle.
6. **Kaynak referanslarını ekle.** Her satırda belge adı + bölüm numarası.
7. **Çelişkileri "Tespitler" başlığına yaz.** Sessizce düzeltme, düzeltme önerisini de yaz.
8. **Haritayı güncelle.** `context/README.md` (+ varsa alt harita) ve gerekiyorsa `context/kaynaklar/kaynak-indeksi.md`.
9. **Karar ve açık iş kaydını güncelle.** Varsa `context/calisma-kumeleri/acik-isler.md`.
10. **Kalite kontrol listesini uygula** (aşağıda).
11. **Dosyayı kullanıcıya sun.** Onay alınmadan yayımlama, silme veya başka bir dosyayı değiştirme.

---

## Şablon seçim tablosu

| Ne üretilecek | Şablon | Hedef konum |
|---|---|---|
| Yeni bir gemi yönetimi becerisi | Ş-1 | `.agents/skills/<isim>/SKILL.md` |
| Konu bilgi dosyası (süreç, limit, prosedür) | Ş-2 | `context/gemi-bilgisi/<konu>.md` |
| Rol ve yetki tanımı | Ş-3 | `context/gemi-bilgisi/kurumsal-roller-ve-yetkiler.md` |
| Personel uyarı/disiplin halleri | Ş-4 | `context/gemi-bilgisi/personel-uyari-halleri.md` |
| Çalışma kümesi özeti | Ş-5 | `context/calisma-kumeleri/<konu>.md` |
| Görev dağılımı / atama matrisi | Ş-6 | `context/calisma-kumeleri/gorev-dagilimi.md` |
| Karar ve açık iş kaydı | Ş-7 | `context/calisma-kumeleri/acik-isler.md` |
| Kaynak envanteri kaydı | Ş-8 | `context/kaynaklar/kaynak-indeksi.md` |
| Harita satırı / okuma düzeni | Ş-9 | `context/README.md` (+ alt harita) |

---

## Ş-1 — Shipman beceri dosyası

```markdown
---
name: <kucuk-harf-tireli-isim>
disable-model-invocation: true
description: <tek cümle: ne yapar, ne zaman kullanılır, sadece kullanıcı tarafından çağrılır>
---

# <Başlık>

## Amacı

Bu skill, <tek cümle>. `CLAUDE.md`'deki projeye özel kalıcı talimatlarını çoğaltmaz; bunlarla birlikte çalışır.

## Ne zaman kullanılır

- <tetikleyici 1>
- <tetikleyici 2>

## Zorunlu kurallar

- <kural 1>
- <kural 2>

## Adımlar

1. <adım ve tamamlama kriteri>
2. <adım ve tamamlama kriteri>
3. <adım ve tamamlama kriteri>

## Referans

- `CLAUDE.md`: Projeye özel kalıcı talimatlar.
- `context/README.md`: Bağlam haritası.
- `context/kaynaklar/README.md`: Kaynak sistem kuralları.
- `context/kaynaklar/belgeler/`: Cruise gemi yönetimi dokümanları.
```

**Kurallar:** `name` küçük harf, tireyle ayrılmış, Türkçe. `description` tek cümle ve ne zaman kullanılacağını söyler. `disable-model-invocation: true` — bu skill model tarafından otomatik tetiklenmez, kullanıcı adıyla çağrılır. Her adım bir tamamlama kriteri taşır ("X yapıldı" cümlesi).

---

## Ş-2 — Gemi yönetimi bilgi dosyası

```markdown
# <Konu Başlığı>

Kaynak: `<belge adı>` (<belge adı>), `<başka belge>`.

> **Uyarı:** <şablon/şüpheli/çelişkili veri varsa buraya; yoksa bu satırı sil>

## <Bölüm başlığı — konu>

| Konu | Kural / Limit | Değer | Referans |
|---|---|---|---|
| <madde> | <kural> | <sayı/bir metin> | <belge + bölüm no> |

## <Prosedür / adımlar bölümü>

1. <adım>
2. <adım>

## Roller

- **<Rol>** — <görev>

## Tespitler

| Konu | Değer A (kaynak) | Değer B (kaynak) |
|---|---|---|
| <çelişki> | <değer> | <değer> |

- <şablon/yer tutucu/eksik alan tespiti>

## Karar gerektiren maddeler

1. <maddeler>

## Kaynak referansları

- `context/kaynaklar/belgeler/<yol>`
```

**Kurallar:** Tablolarda her satır bir kaynak referansı taşır. "Tespitler" bölümü çelişki yoksa yazılmaz. Karar gerektiren maddelerin sahibi belirtilir.

---

## Ş-3 — Kurumsal rol ve yetki dosyası

```markdown
# Kurumsal Roller ve Yetkiler — <rol kümesi>

**Dayanak:** SQEMS CH <bölümler> (<roller>). Atamalar bu maddelerin görev tanımlarına dayanır.

## Bağlı olma ve raporlama yapısı

| Rol | Bağlı olduğu üst | Karar yetkisi / rolü | Kaynak |
|---|---|---|---|
| **<Rol>** | <üst> | <yetki özeti> | CH <no> |

## Ana atama matrisi

| # | Çalışma / Alt iş | Birincil | Destekleyen | Gerekçe (SQEMS) |
|---|---|---|---|---|
| 1 | <alt iş> | **<rol>** | <roller> | CH <no> — <madde> |

## Rol yükü özeti

| Rol | Alt iş sayısı | Ana kümeler |
|---|---|---|
| **<rol>** | <n> | <kümeler> |

## Kaynak referansları

- `context/kaynaklar/belgeler/<yol>`
```

**Kurallar:** "Gerekçe" sütunu **mutlaka** SQEMS maddesini ve o maddenin rolün yetkisini nasıl verdiğini gösterir. Destekleyen roller açıkça adlandırılır.

---

## Ş-4 — Personel uyarı dosyası

```markdown
# Personele Uyarı Verilmesi Gereken Haller

Kaynak: <belgeler>

## Uyarı mekanizması

| Unsur | Kural | Referans |
|---|---|---|
| **Form** | <uyarı formu adı ve no> | <referans> |
| **Uyarı belgelerinin gemiye gönderimi** | <şirket politikası cümlesi> | <referans> |
| **Kayıt** | <kayıt unsuru> | <referans> |
| **Disiplin organı** | <hangi rol> | <referans> |

## 1. Doğrudan işten çıkarma eşiği — uyarı öncesi değil, doğrudan fesih

| # | Hal | Sonuç | Referans |
|---|---|---|---|
| 1.1 | <ihlal> | <sonuç> | <referans> |

## 2. Yazılı uyarı / disiplin

| # | Hal | Neden bu seviye | Referans |
|---|---|---|---|
| 2.1 | <ihlal> | <gerekçe> | <referans> |

## 3. Sözlü uyarı / hatırlatma

| # | Hal | Referans |
|---|---|---|
| 3.1 | <ihlal> | <referans> |

## 4. İdari düzeltme — uyarı değil, erken müdahale gerektiren belge/sertifika boşlukları

| # | Hal | Adet | Risk | Sahip | Referans |
|---|---|---|---|---|---|
| 4.1 | <boşluk> | <adet> | <risk> | <rol> | <referans> |

## 5. Eğitim ve tanışma yükümlülükleri — gecikmeye uyarı

| # | Yükümlülük | Süre | Referans |
|---|---|---|---|
| 5.1 | <yükümlülük> | <süre> | <referans> |

## 6. Teknik emniyet — uyarı gerektiren ihlaller

| # | İhlal | Referans |
|---|---|---|
| 6.1 | <ihlal> | <referans> |

## 7. Gıda güvenliği ve hijyen

| # | İhlal | Sonuç | Referans |
|---|---|---|---|
| 7.1 | <ihlal> | <sonuç> | <referans> |

## 8. Siber güvenlik

| # | İhlal | Referans |
|---|---|---|
| 8.1 | <ihlal> | <referans> |

## Kaynak referansları

- `context/kaynaklar/belgeler/<yol>`
```

**Kurallar:** Seviyeler **sonuca göre** ayrılır (fesih / yazılı / sözlü / idari), ihlal listesine göre değil. Belge boşlukları disiplin değil idari maddedir; "uyarı" başlığının altına konmaz.

---

## Ş-5 — Çalışma kümesi dosyası

```markdown
# <Çalışma Kümesi Başlığı>

Kaynak kümesi: `<dosya1>` · `<dosya2>` · `<klasör>/`

> **Yöntem notu:** <çıkarım kırpıldıysa veya parse yöntemi önemliyse>

## <Alt konu>

| Parametre | Değer |
|---|---|
| <parametre> | <değer> |

## Anahtar rakamlar

| Parametre | Değer | Birim/Para | Kaynak dosya |
|---|---|---|---|
| <parametre> | <değer> | <birim> | <dosya> |

## Zaman / takvim

| Olay | Tarih / süre |
|---|---|
| <olay> | <tarih> |

## Tespitler

| Konu | Değer A | Değer B |
|---|---|---|
| <çelişki> | <değer> | <değer> |

- <şablon/yer tutucu tespiti>

## Karar gerektiren maddeler

1. <maddeler>

## Kaynak referansları

`<klasör>` altındaki yukarıda listelenen dosyalar
```

---

## Ş-6 — Görev dağılımı / atama matrisi

```markdown
# Görev Dağılımı — <roller>

**Kapsam:** <kaynak kümeleri>. Kullanıcı beyanına göre bu çalışmaların hazırlayanları: <roller>.

**Dayanak:** SQEMS CH <no> (<rol>), CH <no> (<rol>). Atamalar bu maddelerin görev tanımlarına dayanır.

> **Karar ve açık iş durumu:** `acik-isler.md`

## <rol kümesi> yetki sınırı (özet)

| Rol | SQEMS dayanağı | Yetki özeti |
|---|---|---|
| **<rol>** | CH <no> | <yetki özeti> |

## Ana atama matrisi

| # | Çalışma / Alt iş | Birincil | Destekleyen | Gerekçe (SQEMS) |
|---|---|---|---|---|
| **<BAŞLIK>** | | | | |
| 1 | <alt iş> | **<rol>** | <roller> | CH <no> — <madde> |

## Rol yükü özeti (kaç alt iş)

| Rol | Alt iş sayısı | Ana kümeler |
|---|---|---|
| **<rol>** | <n> | <kümeler> |

## Kaynak referansları

- `<kaynak konumu>`
```

---

## Ş-7 — Karar ve açık iş kaydı

```markdown
# Karar ve Açık İş Kaydı — <kapsam>

**Kaynak:** `<konum>` · **Sahiplik matrisi:** `<gorev-dagilimi.md>`
**Son güncelleme:** <tarih>

## Karara bağlanmış maddeler

| # | Konu | Karar | Karar sahibi | Sonuç / kalan iş |
|---|---|---|---|---|
| K1 | <konu> | <karar> | <kişi> | <kalan> |

## Açık kalan işler

| # | Açık iş | Sahip | Kaynak | Öncelik notu |
|---|---|---|---|---|
| A1 | <iş> | <rol> | <dosya> | <not> |

## Kapandı — kaynak dosyada düzeltildi, izlemeye gerek yok

| Konu | Durum |
|---|---|
| <konu> | <kişi> tarafından düzeltildi (<tarih>) |
```

**Kurallar:** Karar maddeleri **K**, açık işler **A** numarası alır ve kaynak dosyalar bu numaralara atıf yapar. Kapanan madde "Kapandı" bölümüne taşınır, silinmez.

---

## Ş-8 — Kaynak indeksi kaydı

`context/kaynaklar/kaynak-indeksi.md` içindeki tabloya eklenen satır:

```markdown
| <Kaynak adı> | <Tür, sayfa/satır sayısı> | <Kaynak sahibi / çıkış noktası> | <Dönem veya tarih> | `<dosya yolu>` | <Kullanım amacı> | <Durum> |
```

**Kurallar:**
- Kaynak `context/kaynaklar/` altındaysa yol göreli (`belgeler/...`); hariciyse tam yol.
- **Durum** alanı: `aktif` · `eski` · `yerine yenisi geldi` · `erişilemiyor`.
- Aynı belgenin PDF/DOCX gibi birden çok sürümü varsa **her sürüm ayrı satır** olur.
- Kaynak okunamadıysa durum `erişilemiyor` ve nedeni yazılır.
- Aynı kaynağın işlendiği bağlam dosyaları tablonun altına "Kaynaklardan çıkarılan bağlama" başlığıyla listelenir.
- **`.gitkeep` dosyaları kaynak sayılmaz.**

---

## Ş-9 — Harita güncellemesi

`context/README.md` içinde üç yeri güncelle:

**1. Okuma düzeni — "Her görevde oku" veya "Göreve göre oku" listesine ekle:**
```markdown
- `<dosya yolu>`: <ne zaman okunacağı — tek cümle>.
```

**2. "Mevcut bağlam haritası" tablosuna satır ekle:**
```markdown
| `<dosya yolu>` | <İçeriği — 4–6 kelime> | <Ne zaman okunmalı?> |
```

**3. Alt harita varsa** (`context/gemi-bilgisi/README.md`, `context/calisma-kumeleri/README.md`) aynı iki yeri orada da güncelle.

**Kurallar:** Aynı bilgi iki haritada da görünürse **tek kaynak** bırakılır; alt harita okuma düzenine, ana harita tabloya yönlendirir.

---

## Kaynak belge → şablon eşleştirme tablosu

Hangi belge okununca hangi şablon kullanılır:

| Kaynak belge kümesi | Kullanılacak şablon | Tipik çıktı |
|---|---|---|
| SQEMS, Hotel Operation Manual, MLC Manual, Food Safety Manual, Water Safety Plan, Outbreak Control Plan, Garbage Plan, Biofouling Plan, BWMP, SOPEP, Cyber Security Manual, Asbestos, IPM, IHM, Fuel Changeover, Towing Booklet, Recovery Manual, Crowd Management Guidebook | **Ş-2** | `context/gemi-bilgisi/<konu>.md` |
| SQEMS CH 3 (kurumsal roller), CH 4 (DPA) | **Ş-3** | `context/gemi-bilgisi/kurumsal-roller-ve-yetkiler.md` |
| SQEMS CH 2, CH 3.7.1.3, MLC Form S-MLC 2-8, FSM §5.1/§9, Cyber §6.10/§6.13 | **Ş-4** | `context/gemi-bilgisi/personel-uyari-halleri.md` |
| Bütçe/P&L/maliyet modelleri, itinerary & yakıt hesapları, requisition log, kış bakım programı, alarm log analizi, crew list & maaş listeleri, aylık stok/kimyasal/yağ raporları, tender fizibilite, PMS teklif analizi | **Ş-5** | `context/calisma-kumeleri/<konu>.md` |
| Yukarıdaki tüm çalışma kümeleri | **Ş-6** | `context/calisma-kumeleri/gorev-dagilimi.md` |
| Karar alınan her çalışma | **Ş-7** | `context/calisma-kumeleri/acik-isler.md` |
| Her yeni ham kaynak | **Ş-8** | `context/kaynaklar/kaynak-indeksi.md` |
| Her yeni veya güncellenen bağlam dosyası | **Ş-9** | `context/README.md` + alt harita |

---

## Kalite kontrol listesi

Dosyayı kullanıcıya sunmadan önce doğrula:

- [ ] Her sayı, limit ve tarih kaynağın bölüm numarasıyla verilmiş
- [ ] Kaynakta olmayan hiçbir sayı yazılmamış
- [ ] Kaynaklar arası çelişkiler "Tespitler" başlığında, her iki değerle verilmiş
- [ ] Kişisel veri (ad, pasaport, denizcilik cüzdanı, T.C. Kimlik) kopyalanmamış
- [ ] Mevzuata uygunluk kontrolü yapılmış ve gerekiyorsa belgede belirtilmiş
- [ ] Her satırın sahibi veya sorumlusu yazılabiliyor
- [ ] `context/README.md` ve alt harita güncellenmiş
- [ ] `context/kaynaklar/kaynak-indeksi.md` yeni kaynak varsa güncellenmiş
- [ ] `acik-isler.md` varsa karar/açık iş durumu güncellenmiş
- [ ] Başlıklar, tablo sütunları ve terminoloji projenin geri kalanıyla tutarlı

---

## Referans

- `CLAUDE.md`: Projeye özel kalıcı talimatlar.
- `context/README.md`: Bağlam haritası.
- `context/gemi-ozeti.md`: Gemi ve şirket kimliği, anahtar veriler, tespit edilen tutarsızlıklar.
- `context/gemi-bilgisi/README.md`: Gemi yönetimi bilgi alt haritası.
- `context/calisma-kumeleri/README.md`: Çalışma kümeleri alt haritası.
- `context/calisma-kumeleri/acik-isler.md`: Karar ve açık iş kaydı.
- `context/kaynaklar/README.md`: Kaynak sistem kuralları.
- `context/kaynaklar/kaynak-indeksi.md`: Gerçek kaynakların envanteri.
- `context/kaynaklar/belgeler/`: Cruise gemi yönetimi dokümanları.
- `referans/uretilmis-dosyalar.md`: Şablonların gerçek uygulamaları.
