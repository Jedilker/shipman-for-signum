# Hedefler

Bu dosya projenin aktif hedeflerini, önceliklerini ve başarı ölçütlerini içerir.

## Aktif hedefler

| Hedef | Açıklama | Durum |
|---|---|---|
| H1 — Ajan ve Skill sistemi | Cruise gemi yönetimi için yapay zekâlara (Claude Code, Codex) entegre çalışan Ajan ve Skill sistemi oluşturmak. | Yeni — sistem tasarımı başlangıç aşamasında |
| H2 — Kaynak tabanlı bilgi katmanı | `context/kaynaklar/belgeler/` altındaki gemi yönetimi dokümanlarından çıkarılan doğrulanmış bilgini `context/` altında tutmak ve gemi yönetimi sorularını bu kaynaklardan yanıtlayabilir hâle getirmek. | Tamamlandı (2026-11-10) — 30 belge okundu, `context/gemi-bilgisi/` altında 10 konu dosyasına işlendi |
| H3 — GitHub yayımı | Skill dosyası oluşturulduktan sonra projeyi GitHub'da bir proje olarak yayımlamak. | Beklemede — Skill dosyası oluşturulduğunda başlayacak; yayım için kullanıcı onayı gerekir |

## Öncelik sırası

Kullanıcı tarafından resmî bir öncelik sırası belirlenmedi. Uygulama sırası H1 → H3 olarak işaretlenmiştir; H2 tamamlanmış olduğu için artık engel oluşturmaz.

## Başarı ölçütleri

- **H1:** Shipman, gemi yönetimiyle ilgili bir soruyu kaynaklara dayalı olarak yanıtlayabiliyor; yanıtlarında kaynak belge ve bölüm referansı veriliyor.
- **H1:** Her yanıt öncesinde mevzuata uygunluk kontrolü yapılıyor (`context/kurallar-ve-sinirlar.md`).
- **H2:** `context/gemi-bilgisi/` altındaki her kural, `context/kaynaklar/kaynak-indeksi.md` içindeki bir kayda ve kaynağın kendi bölüm numarasına bağlı.
- **H3:** GitHub deposu, kullanıcının onayıyla oluşturulmuş ve Skill dosyaları yayımlanmış durumda.

## Zaman sınırları

Belirlenmemiş.

## Tamamlanan veya geçerliliğini yitiren hedefler

| Hedef | Tamamlanma | Durum |
|---|---|---|
| H2 — Kaynak tabanlı bilgi katmanı | 2026-11-10 | Tamamlandı |
| CLAUDE.md'nin projeye özel bölümünün yapılandırılması | 2026-11-10 | Tamamlandı |
| `shipman-skill-yonetimi` beceri dosyasının oluşturulması | 2026-11-10 | Tamamlandı |
