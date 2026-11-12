# Kurallar ve Sınırlar

Bu dosya projede her zaman dikkate alınması gereken kalıcı kuralları, sınırları ve yasakları içerir.

## Zorunlu kurallar

- **Mevzuata uygunluk kontrolü zorunludur.** Her çalışmada, kullanıcıya karar sunulmadan önce ilgili mevzuat ve gemi prosedürlerinin uygunluğu kontrol edilir. Kaynak: `context/gemi-bilgisi/` altındaki ilgili konu dosyaları.
- **Tüm işlemler kullanıcı onayı ile yapılır.** Yayınlama, silme, dosya üzerine yazma, ödeme, dışarıya mesaj gönderme ve ödeme oluşturma gibi işlemler açık onay olmadan yapılmaz.
- **Kaynaklar değiştirilmez.** `context/kaynaklar/` altındaki orijinal belgeler açıkça istenmedikçe değiştirilmez, üzerine yazılmaz veya yeniden biçimlendirilmez.
- **Kaynaktan çıkarılan kalıcı sonuç doğrulanmadan bağlama yazılmaz.** Bir kaynaktan çıkarılan bilgi kalıcı bağlama işlenirken kaynak yolu ve bölüm referansı ile birlikte yazılır.
- **Ajan üretimi ham kaynak sayılmaz.** Analiz, özet ve yorumlar `context/kaynaklar/` altına yazılmaz; `context/` bağlam dosyalarına işlenir.
- **Tahmin yazılmaz.** Gemi verisi, mevzuat, sayısal sınır veya yetki sınırı kaynaklardan doğrulanamıyorsa dosyalara yazılmaz; kullanıcıya sorulur.
- **Kaynak çelişkileri sessizce çözülmez.** Belgeler arasında çelişki varsa (aynı bölümde iki farklı limit, eski bayrak/liman adı, farklı revizyon başlıkları) bağlamda "tespit edilen tutarsızlık" olarak kaydedilir ve kullanıcıya bildirilir.
- **Çalıştırma, denetleme veya test komutu uydurulmaz.** Proje dosyalarında doğrulanmayan bir komut yazılmaz veya çalıştırılmaz.
- **Hassas bilgiler bağlama yazılmaz.** Parola, erişim anahtarı ve gereksiz kişisel veri kaynak ya da bağlam dosyalarına eklenmez.

## Yapılmaması gerekenler

- Onay alınmadan GitHub'a yayım yapılmaz, kaynak silinmez veya depodaki dosya üzerine yazılmaz.
- Orijinal kaynak belgelere yorum, özet veya düzeltme eklenmez.
- Kaynaklardan doğrulanmayan sayısal limit, tarih, kural veya kişi bilgisi bağlama yazılmaz.
- `AGENTS.md` içeriği `CLAUDE.md` içine veya `context/` altına kopyalanmaz.
- Aynı bilgi iki yere yazılmaz: her kuralın tek kaynağı vardır (`CLAUDE.md` = proje talimatı, `context/` = bağlam, `context/kaynaklar/` = ham kaynak).
- Beceri dosyalarının iş akışı, `CLAUDE.md`'deki evrensel kuralların yerine geçmez.

## Bütçe, süre ve kaynak sınırları

Henüz belirlenmemiş. Kullanıcı tanımlarsa bu bölüme işlenir.

## Hukuki, güvenlik ve gizlilik sınırları

- Gemideki mevzuat ve prosedür bağlamı `context/gemi-bilgisi/` altındadır; özet değil kaynak esas alınır.
- Gemi çalışma dilinin İngilizce olması nedeniyle kaynakların büyük bölümü İngilizcedir; yanıtta teknik terimler kaynağın ifadesiyle korunur.
- Kişisel sağlık verisi (yolcu veya personel) bağlama işlenmez.
- Bilgi, gizlilik ve depolama sınırları konusunda kaynak `context/kaynaklar/README.md` içinde tanımlıdır.

## Kullanıcı onayı gerektiren işlemler

- GitHub'a proje yayımlama (push, repo oluşturma, release).
- Her türlü dosya silme ve mevcut içeriğin üzerine yazma.
- Dışarıya mesaj gönderme, e-posta, ödeme oluşturma.
- Kaynak belgelerin değiştirilmesi.
