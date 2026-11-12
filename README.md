# Shipman for Signum

**SIGNUM DESTEK HİZMETLERİ VE TİCARET A.Ş.** — cruise gemi yönetimi bilgi ve beceri paketi.
MV/P/S **BLUE SAPPHIRE** (IMO 7822457) · Bayrak: St. Kitts & Nevis

Bu depo, gemi yönetimi sorularını işletmenin **31 orijinal belgesine** dayalı olarak yanıtlamak için tasarlanmış bir yapay zekâ becerisidir (skill) ve bilgi tabanıdır. Claude Code, Codex ve benzeri araçlarla kullanılabilir.

---

## İçindekiler

- [Ne işe yarar](#ne-işe-yarar)
- [Kurulum](#kurulum)
- [Depo yapısı](#depo-yapısı)
- [Bilgi tabanı](#bilgi-tabani)
- [Örnek sorular](#örnek-sorular)
- [Kaynak belgeler](#kaynak-belgeler)
- [Veri ve gizlilik](#veri-ve-gizlilik)
- [Telif](#telif)
- [Bakım ve güncelleme](#bakım-ve-güncelleme)
- [Lisans](#lisans)

---

## Ne işe yarar

Bu beceri, gemi yönetiminin kurallarını, prosedürlerini ve sayısal limitlerini **doğrulanabilir kaynak referanslarıyla** sunar:

- **Alkol ve madde politikası** — personel ve yolcu için, test usulü, disiplin eşiği
- **Gıda güvenliği** — HACCP, sıcaklık limitleri, hijyen, çamaşırlık, kimyasal güvenlik
- **Su ve halk sağlığı** — içme suyu, rekreasyon suyu, Legionella, salgın kontrolü, COVID-19
- **Otel işletimi** — kalkış/karaya çıkış, misafir hizmetleri, bar, restoran, havuz
- **Denizci emek hakları (MLC 2006)** — yaş, ücret, dinlenme, izin, ikamet, şikâyet
- **Çevre yönetimi** — balast suyu, biyofoulaj, çöp, yağ kirliliği, MARPOL deşarj sınırları
- **Siber güvenlik** — parola ve erişim politikası, olay müdahalesi, farkındalık
- **Teknik bakım ve alarm analizi** — kış bakım programı, 120 günlük alarm log analizi, yedek parça darboğazları
- **Acil durum ve kurtarma** — tatbikat programı, çekme, denizden kurtarma, kalabalık yönetimi
- **Personel uyarı halleri** — fesih eşiği, yazılı uyarı, sözlü uyarı, belge boşlukları
- **Kurumsal roller ve görev dağılımı** — Genel Müdür, DPA, Operations/Tech Manager, Hotel Manager, Enspektörler
- **Bütçe ve işletme ekonomisi** — 2026/2027 bütçe, P&L, maliyet modelleri, fiyat çalışması

Her cevap, kaynak belgesi ve bölüm numarasıyla birlikte verilir. Kaynakta olmayan hiçbir bilgi tahmin edilmez.

---

## Kurulum

### 1. Claude Code — beceri olarak

```bash
git clone https://github.com/<hesap>/shipman-for-signum.git \
  ~/.claude/skills/shipman-for-signum
```

Beceri klasörü doğrudan `.claude/skills/` altına yerleştirilir; `SKILL.md` otomatik tanınır.

### 2. Codex

```bash
git clone https://github.com/<hesap>/shipman-for-signum.git
cd shipman-for-signum
```

`AGENTS.md` Codex için uyumluluk katmanıdır; `CLAUDE.md` ana talimat dosyasıdır.

### 3. Proje olarak

```bash
git clone https://github.com/<hesap>/shipman-for-signum.git
cd shipman-for-signum
```

`CLAUDE.md` → `context/README.md` haritası üzerinden bağlam yönetimi yapılır.

### Gereksinimler

- Claude Code, Codex veya SKILL.md destekleyen bir araç
- Belge okumak için: bu model PDF okuyamaz — `pypdf`, `pdfplumber`, `PyMuPDF` (`fitz`), `python-docx`
- Depo ~73 MB'dir; işletme belgeleri dahildir.

---

## Depo yapısı

```
shipman-for-signum/
├── SKILL.md                    ← beceri giriş noktası (yönlendirme + kurallar)
├── README.md                   ← bu dosya
├── NOTICE                      ← telif ve gizlilik bildirimi
├── LICENSE
├── CLAUDE.md                   ← proje çalışma talimatları
├── AGENTS.md                   ← Codex uyumluluk katmanı
├── .agents/skills/             ← bakım becerileri
│   ├── proje-hafizasi/
│   └── shipman-skill-yonetimi/ ← şablon kütüphanesi
└── context/                    ← bilgi tabanı
    ├── README.md               ← bağlam haritası
    ├── proje-ozeti.md
    ├── kurallar-ve-sinirlar.md
    ├── hedefler.md
    ├── kararlar.md
    ├── gemi-ozeti.md           ← gemi kimliği + tutarsızlıklar
    ├── gemi-bilgisi/           ← konu bazlı gemi yönetimi bilgisi (12 dosya)
    ├── calisma-kumeleri/        ← çalışma kümeleri + görev dağılımı + açık işler (9 dosya)
    └── kaynaklar/
        ├── README.md
        ├── kaynak-indeksi.md    ← kaynak envanteri ve kapsam haritası
        ├── baglantilar.md
        └── belgeler/           ← 31 orijinal işletme belgesi
```

---

## Bilgi tabanı

`context/` altındaki her dosya bir konuya hizmet eder ve kaynak referansları taşır.

| Klasör | İçerik | Okuma sıklığı |
|---|---|---|
| `gemi-ozeti.md` | Gemi kimliği, 100+ anahtar veri, güverte haritası, muster istasyonları, şirket kişileri, acil durum bildirim zinciri, tespit edilen tutarsızlıklar | Her görevde |
| `gemi-bilgisi/` | Konu bazlı 12 dosya — yukarıdaki "Ne işe yarar" listesi | Konuya göre |
| `calisma-kumeleri/` | Bütçe, kadro, stok, teknik bakım, itinerary, yatırım projeleri + görev dağılımı + karar/açık iş kaydı | Konuya göre |
| `kaynaklar/` | Ham işletme belgeleri ve envanteri | Kaynak doğrulama |

---

## Örnek sorular

> "Gemide alkol içilebiliyor mu? Personel ne kadar alkol alabilir?"
> → `context/gemi-bilgisi/alkol-ve-madde-kullanimi.md` — yolcu için belirli alanlarda ve 18 yaş üstü; personel için görev sırasında ve göreve başlamadan önceki 4 saat yasak, BAC %0,04 tavanı, kontrol merkezleri ve makine alanlarında kesin yasak.

> "Denizcilerin dinlenme süresi nasıl düzenleniyor?"
> → `context/gemi-bilgisi/denizci-emek-haklari.md` — 10 saat/24 saat, 77 saat/7 gün, bölünme ve istisna kuralları.

> "Bu işi kim yapmalı?"
> → `context/calisma-kumeleri/gorev-dagilimi.md` — 91 alt işin Genel Müdür / Teknik Müdür / DPA sahipliği.

> "Kış bakımında hangi yedek parçalar eksik?"
> → `context/calisma-kumeleri/teknik-bakim-ve-alarm-analizi.md` — jacuzzi kartı, SPA ısıtma elemanları, 25 kabin termostatı, AHU blower, LT kompresör.

> "Gemide sarhoş yolcuya alkol verilirse ne olur?"
> → `context/gemi-bilgisi/personel-uyari-halleri.md` ve `alkol-ve-madde-kullanimi.md` — reddetme görevi, yönetime bildirme, kesin suç.

---

## Kaynak belgeler

`context/kaynaklar/belgeler/` altında **31 belge**, 21 konu klasöründe. Her birinin kapsamı, tarihi ve bağlam dosyası eşlemesi `context/kaynaklar/kaynak-indeksi.md` içindedir.

| Klasör | Belge |
|---|---|
| `SQEMS/` | SQEMS Manual 09.01.2023 — ISM uyumlu ana yönetim sistemi |
| `Hotel Operation Manual/` | Otel işletim el kitabı |
| `Food Safety Manual/` | Gıda güvenliği el kitabı |
| `MLC Manual/` | MLC Procedures Manual (St. Kitts & Nevis) |
| `Water Safety Plan/` | Su güvenliği planı |
| `Outbreak Control Plan/` | Salgın kontrol planı ve Legionella |
| `COVID-19 Protocol/` | COVID-19 iş sürekliliği planı |
| `Ballast Water Management Plan/` · `Biofouling Management Plan/` · `Garbage Management Plan/` · `SOPEP/` | Çevre yönetimi planları |
| `Cyber Security Manual/` · `Asbestos Procedures/` · `Integrated Pest Management - IPM/` · `Inventory of Hazardous Materials Procedures - IHM/` · `Fuel Changeover Procedures Manual/` | Teknik prosedürler |
| `Emergency Towing Booklet/` · `Plans and Procedures for Recovery of Persons From The Water/` · `Basic Crowd Management Guidebook/` | Acil durum ve kurtarma |
| `General Arrangement Plan.pdf` | Genel yerleşim planı (görüntü tabanlı — metin çıkarılamıyor) |

---

## Veri ve gizlilik

- **Mürettebat kişisel verisi bu depoda yoktur.** Ad, pasaport no, denizcilik cüzdanı no, T.C. Kimlik No ve benzeri alanlar `context/` dosyalarına kopyalanmamış; yalnız toplu istatistik kullanılmıştır.
- `context/kaynaklar/belgeler/` içindeki belgeler **işletmenin kendi belgeleridir**; hiçbiri kişisel veri içermez.
- Saha çalışması dosyaları (bütçe çalışma kitapları, alarm log CSV'leri, mürettebat listesi) **bu depoya dahil değildir**; yalnız türetilmiş ve kişisel veriden arındırılmış özetleri `context/calisma-kumeleri/` altındadır.

---

## Telif

`NOTICE` dosyasına bakınız. Özet:

- Deponun kendi içeriği (beceri dosyaları, `context/` altındaki türetilmiş özetler) MIT lisanslıdır.
- `context/kaynaklar/belgeler/` içindeki işletme belgeleri **© Signum Destek Hizmetleri ve Ticaret A.Ş.**'ye aittir; SQEMS Manual açıkça *"© Signum Destek Hizmetleri ve Ticaret AS All Rights Reserved"* ibaresi taşır. Bu belgeler MIT lisansının kapsamı dışındadır.

---

## Bakım ve güncelleme

Bilgi tabanını güncellemek veya yeni beceri üretmek için:

```
/shipman-skill-yonetimi
```

Beceri, dokuz hazır şablon (beceri dosyası, bilgi dosyası, rol dosyası, personel uyarı dosyası, çalışma kümesi, görev dağılımı, karar/açık iş kaydı, kaynak indeksi, harita) ve bir kalite kontrol listesi içerir.

Bilgi eklendiğinde aynı işlemde `context/README.md` haritası ve varsa alt haritalar güncellenir.

---

## Lisans

MIT — bkz. [LICENSE](LICENSE). Kaynak belgeler için [NOTICE](NOTICE).
