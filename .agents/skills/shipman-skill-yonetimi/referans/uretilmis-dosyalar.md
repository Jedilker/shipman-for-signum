# Üretilmiş Dosyalar — Şablon Referans Uygulamaları

Bu dosya, SKILL.md'deki şablonların **gerçek uygulamalarını** gösterir. İçerik kopyalanmaz; yalnız konum ve "hangi şablonun nasıl uygulandığı" bilgisi verilir.

## Beceri dosyası (Ş-1)

| Dosya | Ne gösterir |
|---|---|
| `.agents/skills/proje-hafizasi/SKILL.md` | Codex uyumluluk katmanı olarak yazılmış ince beceri — başka bir dosyaya yönlendirir, iş akışını kopyalamaz. **`CLAUDE.md`'in "Projeye özel kalıcı talimatlar"ını çoğaltmaz.** |
| `.agents/skills/shipman-skill-yonetimi/SKILL.md` | Tam şablon kütüphanesi (bu skill) |

## Gemi yönetimi bilgi dosyaları (Ş-2)

`context/gemi-bilgisi/` altındaki on bir dosya, Ş-2'nin farklı yüzleriyle uygulamalıdır:

| Dosya | Uyguladığı yüz |
|---|---|
| `alkol-ve-madde-kullanimi.md` | Tek konuda kural tablosu; çelişki notu (0,05 % ↔ 0,04 %) |
| `gida-guvenligi.md` | Şablon başında **uyarı paragrafı** — "kurumsal şablon, gemiye özgü ayrı doküman yok" |
| `su-ve-halk-sagligi.md` | Üç farklı kaynak belgeyi tek konu dosyasında birleştirme |
| `otel-isletimi.md` | Kaynak belge + iç referans bağlantısı |
| `denizci-emek-haklari.md` | Gövde numaralandırması ile içindekiler numaralandırmasının **kayması** — uyarı paragrafı örneği |
| `cevre-yonetimi.md` | Dört belgeyi (BWMP, Biofouling, Garbage, SOPEP) tek alan dosyasında toplama |
| `siber-guvenlik.md` | Kaynak belgesi bir SOP olmayıp rehber niteliğinde olduğunda tablo biçimi |
| `teknik-islemler.md` | **Birden çok belgeyi tek dosyada, belge başlıklarıyla** (§1, §2, §3, §4) |
| `acil-durum-ve-kurtarma.md` | Üç belgeyi (SQEMS, Towing, Recovery, Crowd) prosedür ağırlıklı birleştirme |
| `sqems-yonetim-sistemi.md` | Tek kaynağın derin özeti; bölüm içi tablolar |
| `kurumsal-roller-ve-yetkiler.md` | **Ş-3'ün uygulaması** (ayrıntı aşağıda) |

## Personel uyarı dosyası (Ş-4)

`context/gemi-bilgisi/personel-uyari-halleri.md` — Ş-4'ün tam uygulaması: 9 bölüm, fesih eşiği → yazılı uyarı → sözlü uyarı → idari belge boşlukları → eğitim gecikmeleri → teknik emniyet → gıda hijyeni → siber güvenlik.

Örnek satırlar:

```markdown
| FESİH | Testten kaçınma | Pozitif sayılır, derhal fesih | CH 2.1, 2.2.1.2 |
```

```markdown
| 4.1 | STCW bayrak endosmanı "NO" | 1 kişi | Endosmansız sefer — çıkış engeli riski | HR Manager + Teknik Müdür | `Crew Data` STCW kolonu |
```

## Çalışma kümesi dosyaları (Ş-5)

`context/calisma-kumeleri/` altındaki altı dosya:

| Dosya | Uyguladığı yüz |
|---|---|
| `teknik-bakim-ve-alarm-analizi.md` | Üç ayrı belge kümesi (bakım programı + 120 CSV + envanter + tedarik) + **türetilmiş sistem sıcak noktası tablosu** |
| `butce-finans-ve-gemi-ekonomisi.md` | Para birimi ve döviz duyarlılığı bölümü; **çelişki matrisi** |
| `itinerary-yakit-ve-ikmal.md` | Hesap yönteminin türetilmesi; **"Daily Total ≠ D/G+M/E+Boiler"** bulgusu |
| `kadro-murettebat-ve-maas.md` | **Kişisel veri uyarısı** başlıkta; toplu istatistiğe indirgeme |
| `stok-kimyasal-ve-yag-raporlari.md` | Denge denklemi doğrulaması; birim belirsizliği tespiti |
| `yatirim-projeleri-ve-teknoloji.md` | İki bağımsız yatırım kümesi + teklif analizi; **analiz raporunun birebir sonucunun alıntılanması** |

## Görev dağılımı (Ş-6)

`context/calisma-kumeleri/gorev-dagilimi.md` — Ş-6'nın uygulaması:
- Üç rolün yetki sınırı özeti tablosu
- 91 satırlık atama matrisi, başlıklara ayrılmış (Yatırım / Teknik Bakım / Bütçe / İtinerary / Kadro / Stok / Genel)
- Rol yükü özeti tablosu

**Gerekçe sütunu kalıbı:**
```markdown
| 22 | **Kış bakım programının hazırlanması ve ilerleme takibi** (51 iş kalemi, 831 gün, 410.000 bütçe) | **Teknik Müdür** | Chief Engineer, Technical Sup., Marine Sup. | CH 3.4.4 — bakım yönetimi planlarının hazırlanması ve uygulanması |
```

## Karar ve açık iş kaydı (Ş-7)

`context/calisma-kumeleri/acik-isler.md` — Ş-7'nin uygulaması:
- **K1–K4**: karara bağlanmış maddeler (kapasite 700, Alesta PMS kabulü, iki kullanıcı düzeltmesi)
- **A1–A39**: açık kalan işler, sahiplik ve öncelik notuyla
- **Kapandı** bölümü: izlemeye gerek olmayanlar silinmeden taşınır

## Kaynak indeksi (Ş-8)

`context/kaynaklar/kaynak-indeksi.md` — Ş-8'in uygulaması. Ayrıca altında **"Kaynaklardan çıkarılan bağlama"** tablosu: her kaynak hangi bağlam dosyasına işlendi.

## Harita (Ş-9)

`context/README.md` (ana harita) ve `context/gemi-bilgisi/README.md`, `context/calisma-kumeleri/README.md` (alt haritalar) — ikisi de üç noktada güncellenir: okuma düzeni, mevcut bağlam haritası tablosu, (varsa) alt harita listesi.

---

## Dikkat edilmesi gerekenler (kendi işimde çıkan dersler)

1. **Aynı bilgi iki yere yazılmaz.** Tek kaynak seçilir; diğer yerden ona atıf yapılır.
2. **Numaralandırma kayması gerçek.** SQEMS'in CH 7.23 ve CH 7.16 gövdeleri "1.x" kullanır, içindekiler "7.23.1.x" izlenimi verir. Atıf yapmadan önce **gövde numarasını** doğrula.
3. **Tutarsızlıkları düzeltme, işaretle.** Kullanıcı düzeltmeleri ayrı kayıt altında ("Kapandı" bölümü).
4. **Çıkarım yapılan yeri işaretle.** "Türetilmiş" etiketi, "raporun kendi ifadesiyle" etiketi ve "türetilemiyor" notu ayrımı önemlidir.
5. **Kişisel veri bağlama girmez.** Toplu istatistiğe indir.
6. **Teklif/analiz raporunun sonucunu birebir alıntıla**, kendi yorumunu karışma.
