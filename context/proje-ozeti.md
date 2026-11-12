# Proje Özeti

Bu dosya projenin ne olduğunu, neden var olduğunu, kapsamını ve mevcut durumunu açıklar.

## Projenin adı

**Shipman**

## Kısa tanım

Shipman, cruise gemisi yönetimi için Ajan ve Skill sistemi oluşturan bir projedir. Gemi yönetimine dair sorular, sistemin sahip olduğu yetenekler ve `context/kaynaklar/belgeler/` altındaki gemi yönetimi dokümanları kullanılarak öğrenilir ve kullanıcıya cevaplanır. Yapay zekâlara (Claude Code, Codex vb.) entegre çalışacak şekilde tasarlanır.

## Ana amaç

Cruise gemisi yönetimi konusunda, doğrulanmış gemi dokümanlarına dayanan bir bilgi ve beceri tabanı kurmak. Bu taban üzerinden geliştirilen Skill dosyaları GitHub'da bir proje olarak yayımlanacaktır.

## Kapsama dahil olanlar

- Cruise gemi yönetimiyle ilgili soruların kaynaklara dayalı olarak yanıtlanması.
- `context/kaynaklar/belgeler/` altındaki gemi yönetimi dokümanlarından çıkarılan kalıcı bilginin `context/` altında yönetilmesi.
- Ajan ve Skill dosyalarının oluşturulması, sürdürülmesi ve GitHub'a yayımlanması.
- Proje ve bağlam dosyalarının `CLAUDE.md` → `context/README.md` haritası üzerinden yönetilmesi.

## Kapsam dışında kalanlar

- Kullanıcı onayı olmadan yapılacak yayım, silme, ödeme veya dışarıya mesaj gönderme işlemleri.
- Gemideki fiziksel operasyonların yürütülmesi; burada yalnızca bilgi ve belge üretimi yapılır.
- `context/kaynaklar/` altındaki orijinal kaynak belgelerin içeriğinin değiştirilmesi.

## Mevcut durum

- Proje yeni kuruldu; `CLAUDE.md` ve `AGENTS.md` hazır.
- `context/` altındaki dört ana bağlam dosyası (`proje-ozeti.md`, `kurallar-ve-sinirlar.md`, `hedefler.md`, `kararlar.md`) dolduruldu.
- `context/gemi-ozeti.md` ve `context/gemi-bilgisi/` altındaki konu dosyaları, kaynak belgelerden çıkarılan doğrulanmış bilgiyle dolduruldu.
- `context/calisma-kumeleri/` altındaki 8 dosya, "Son Çalışmalar" klasöründeki 171 dosyanın okunmasıyla üretildi; **görev dağılımı** `gorev-dagilimi.md` içinde Genel Müdür / Teknik Müdür / DPA için atandı.
- `context/kaynaklar/kaynak-indeksi.md` gerçek kaynakların envanteriyle dolduruldu.
- `.agents/skills/proje-hafizasi/` (mevcut) ve `.agents/skills/shipman-skill-yonetimi/` (bu görevde eklendi) becerileri mevcut.
- Aktif hedef ve öncelik sırası henüz belirlenmemiş; kesinleşmiş proje kararı henüz yok.

## Önemli konumlar

| Konum | İçeriği |
|---|---|
| `CLAUDE.md` | Ana ve kalıcı çalışma talimatları. Codex `AGENTS.md` üzerinden buraya yönlendirilir. |
| `AGENTS.md` | Codex uyumluluk katmanı. Detaylı proje bilgisi içermez. |
| `context/README.md` | Bağlam ana haritası. |
| `context/gemi-ozeti.md` | Gemi ve şirket kimliği, anahtar veriler, roller, tespit edilen tutarsızlıklar. |
| `context/gemi-bilgisi/` | Konu bazlı gemi yönetimi bilgi dosyaları (alt harita: `context/gemi-bilgisi/README.md`). |
| `context/calisma-kumeleri/` | Yürütülen çalışma kümeleri: bütçe/finans, kadro/maaş, stok/yakıt, teknik bakım/alarm, yatırım projeleri + **görev dağılımı** (alt harita: `context/calisma-kumeleri/README.md`). |
| `context/kaynaklar/belgeler/` | Ham kaynak belgeler (30 dosya, 21 konu klasörü). Orijinaldir; değiştirilmez. |
| `context/kaynaklar/kaynak-indeksi.md` | Gerçek kaynakların envanteri. |
| `.agents/skills/` | Beceri dosyaları. |
