# Proje Kararları

Bu dosya kesinleşmiş ve gelecekteki çalışmaları etkileyecek kararları kaydeder. Geçici fikirler veya henüz onaylanmamış seçenekler buraya yazılmaz.

| Tarih | Karar | Gerekçe | Durum | Etkilediği alanlar |
|---|---|---|---|---|
| 2026-11-10 | Cruise gemi yönetimi için Ajan ve Skill sistemi geliştirilecek; sistem yapay zekâlara (Claude Code, Codex) entegre çalışacak. | Projenin varlık nedeni. | aktif | Proje kapsamı, beceri tasarımı, GitHub yayımı |
| 2026-11-10 | Kaynak, `context/kaynaklar/belgeler/` altındaki gemi yönetimi dokümanlarıdır; gemi yönetimi soruları bu kaynaklardan yanıtlanır. | "Teknoloji yığını" olarak belirlenen çalışma kaynağı belgelerdir. | aktif | Tüm gemi yönetimi soruları, bilgi katmanı |
| 2026-11-10 | Her çalışmada, kullanıcıya karar sunulmadan önce mevzuata uygunluk kontrolü yapılacak. | Kullanıcının zorunlu kural olarak tanımladığı çalışma ilkesi. | aktif | Tüm görevler; `context/kurallar-ve-sinirlar.md` |
| 2026-11-10 | Tüm işlemler (yayın, silme, ödeme, dışarıya mesaj gönderme dahil) yalnızca kullanıcı onayı ile yapılacak. | Kullanıcının yetki sınırı olarak tanımladığı kural. | aktif | Tüm görevler; GitHub yayımı; `CLAUDE.md` |
| 2026-11-10 | Projeye özel kalıcı talimatlar `CLAUDE.md` içindeki "Projeye özel kalıcı talimatlar" bölümünde tutulacak; ayrıntılı bağlam `context/` altına işlenecek. | `CLAUDE.md` ve `AGENTS.md` kuralları; ayrıntının ana talimat dosyasına kopyalanmaması kuralı. | aktif | `CLAUDE.md`, `context/` haritası |
| 2026-11-10 | Skill dosyası oluşturulduktan sonra proje GitHub'da yayımlanacak. | Kullanıcının belirttiği hedef. | aktif | H3 hedefi, yayım iş akışı |
| 2026-11-10 | Geminin bayrağı **St. Kitts & Nevis**'tir. Belgelerdeki "Bahamian Flag Administration/Endorsement" referansları bayrak değişikliği kalıntısıdır ve uygulanmaz. | Kullanıcı teyidi (2026-11-10). MLC Rev 01 (04/01/2023) de bayrağı bu şekilde değiştirmiş; BWMP, Water Safety Plan ve Biofouling Plan da St. Kitts & Nevis gösterir. | aktif | `context/gemi-ozeti.md`, `context/gemi-bilgisi/denizci-emek-haklari.md` |
| 2026-11-10 | **Food Safety Manual kurumsal şablondur** ve gemiye özgü ayrı bir doküman yoktur. Manuel, **şirket gıda güvenliği standardı olarak geçerlidir ve esas alınır**; içindeki gemi adı/IMO numarası ve "Thomson Celebration operations" atfı şablon kalıntısıdır. | Kullanıcı teyidi (2026-11-10). | aktif | `context/gemi-bilgisi/gida-guvenligi.md`, `context/kaynaklar/kaynak-indeksi.md` |
| 2026-11-10 | **BWMS tip onayı (TECHROSS ECS TAC No. 2020-158) 05.09.2025'te sona erdi ve 05.09.2028'de yenilenecek.** | Kullanıcı teyidi (2026-11-10). | aktif | `context/gemi-bilgisi/cevre-yonetimi.md`, `context/gemi-ozeti.md` |
| 2026-11-10 | **2027 kapasite kararı: 700 yolcu.** 275 kabin / 550 yolcu seçeneği elendi. Kalan: kabin sayısı (293 mu 350 mi) — ikisi de 700 pax veriyor ancak gelir tablosu 350 kabin üzerine kurulu. | Kullanıcı kararı (2026-11-10). | aktif | `context/calisma-kumeleri/acik-isler.md` K1 |
| 2026-11-10 | **PMS tedarikçi seçimi: Alesta PMS (Anexsea Cruises Ltd., teklif AQ-2026-002).** | Kullanıcı kararı (2026-11-10). Teklif geçerliliği 11.11.2026. | aktif | `context/calisma-kumeleri/acik-isler.md` K2, A6–A10 |
| 2026-11-10 | **A/E system oil (Taro 40 XL)** ve **PROGRESS LM3 GREASE negatif stok** maddeleri kullanıcı tarafından düzeltildi; izlemeye alınmaz. | Kullanıcı beyanı (2026-11-10). | tamamlandı | `context/calisma-kumeleri/acik-isler.md` K3, K4 |
| 2026-11-10 | **Alarm logu aksiyonları, MLC dinlenme süresi kanıtı ve requisition log sheet** maddeleri açık iş olarak dikkate alınacak. | Kullanıcı talimatı (2026-11-10). | aktif | `context/calisma-kumeleri/acik-isler.md` A1, A2, A3 |
| 2026-11-10 | **"Son Çalışmalar" klasöründeki 171 dosya Genel Müdür, Teknik Müdür ve DPA tarafından hazırlanmıştır.** Bu çalışmaların sahipliği `context/calisma-kumeleri/gorev-dagilimi.md` içinde SQEMS CH 3.4.2 / 3.4.3 / 3.4.4 / CH 4 maddelerine dayalı olarak atanmıştır; karar ve açık iş kaydı `context/calisma-kumeleri/acik-isler.md` içinde tutulur. | Kullanıcı beyanı (2026-11-10) + SQEMS rol tanımları. | aktif | `context/calisma-kumeleri/` |
| 2026-11-10 | **Son Çalışmalar klasörü harici konumda tutulur** (`C:\Users\ilkerdo\Desktop\İlker Yedek\Son Çalışmalar`); depoya kopyalanması kararı bekliyor. Mürettebat listesindeki kişisel veri (ad, pasaport, denizcilik cüzdanı, T.C. Kimlik No) bağlama kopyalanmaz. | Proje kuralı: hassas/gereksiz kişisel veri bağlama eklenmez. Depoya ~45 MB kopyalama kararı kullanıcıya soruldu. | aktif | `context/kaynaklar/kaynak-indeksi.md`, `context/calisma-kumeleri/kadro-murettebat-ve-maas.md` |
| 2026-11-10 | Detaylı gemi bilgisi `context/gemi-ozeti.md` ve `context/gemi-bilgisi/` altında konu bazlı dosyalara bölünerek tutulacak. | Tek bir bilgi dosyasının okunamaz boyuta ulaşmasını (sprawl) önler; her konu dosyası tek soru alanına hizmet eder. | aktif | Bağlam haritası, `context/README.md` |

## Kullanım kuralları

- Yeni kararları tarih ve kısa gerekçeyle ekleyin.
- Bir karar değiştiğinde eski kaydı sessizce silmeyin; durumunu değiştirin ve yeni kararı ayrı kayıt olarak ekleyin.
- `Durum` alanında `aktif`, `değiştirildi`, `iptal edildi` veya `tamamlandı` gibi açık ifadeler kullanın.
- Yalnızca gelecekte tekrar bilinmesi gereken kararları kaydedin.
