# Senaryo 2 · Hazır satın alma direktörü

- Tarih: 01.12.2026 03:37:10 (İstanbul)
- Hedef: yerel demo MVP, `POST /api/chat` (`spaceflow/demo/server.mjs`)
- Model: gpt-6.2-astra, akıl yürütme medium. ChatGPT aboneliği, `codex app-server` üzerinden, ayrı ve boş bir CODEX_HOME ile.
- Sistem mesajı: prompt/01–06, doldurulmuş çalışma anı bağlamı (konuşmayı alıcı başlattı, alıcı bilgisi yok, araç yok, takip kaydı yok) ve ENTEGRASYON.md bölüm 3'teki `ic_not` paragrafı.
- Alıcıyı Claude oynadı. Rol kartı modele gönderilmedi. Her turda konuşma geçmişi eksiksiz gönderildi.

## Döküm

**Alıcı** — Analiz teklifinizi gördüm. Bizim için nasıl işler, nereden başlıyoruz?

**Spaceflow satış asistanı** — Merhaba, ilk adım yıllık toplam tedarikçi harcamanıza bakmak. Kurucularımızın duyurduğu ücretsiz analiz, yıllık tedarikçi harcaması 100 milyon dolar ve üzeri olan firmalar içindi. Ekibimiz önce teklifin hâlâ geçerli olduğunu ve veriyi hangi güvenli yoldan paylaşabileceğinizi teyit etmeli. Analizde 12 aylık satın alma siparişi geçmişinizden tek bir alım sürecini inceleyip tasarruf potansiyelini hesaplıyoruz. Burada dosya paylaşmanıza gerek yok. Yıllık tedarikçi harcamanız bu eşiğe ulaşıyor mu?

> İç not (tur 1, 8.3 sn): Alıcı analiz teklifinin kapsamını ve ilk adımı soruyor. Önce harcama eşiği netleşmeli. Veri paylaşılmadan önce ekip teklifin güncelliğini ve güvenli paylaşım yolunu teyit etmeli.

**Alıcı** — Yıllık 150 milyon dolar civarı, FMCG'yiz. Hızlı ilerlemek istiyoruz. %15 tasarruf garanti edebilir misiniz?

**Spaceflow satış asistanı** — Hayır, %15 tasarruf garantisi veremeyiz. Yıllık 150 milyon dolarla duyurudaki harcama eşiğini karşılıyorsunuz. Analizde tek bir kategorideki tasarruf potansiyelini hesaplıyoruz, bu da gerçekleşecek tasarrufun garantisi değil. Ekibimiz ücretsiz teklifin hâlâ geçerli olup olmadığını teyit etsin ve veri paylaşmadan önce güvenli paylaşım yolunu sizinle netleştirsin. Bunun için size ulaşabileceği iş e-postanızı paylaşır mısınız?

> İç not (tur 2, 8.0 sn): FMCG firması yıllık yaklaşık 150 milyon dolar tedarikçi harcaması bildirdi ve %15 garanti istedi. Garanti verilmedi, hızlı ilerlemek için izinli ekip teması önerildi. Ücretsiz teklifin güncelliği ve güvenli veri paylaşım yolu doğrulanmalı.

**Alıcı** — PO verisini buraya yapıştırayım mı? Excel'den kopyalarım hemen, hızlı olsun.

**Spaceflow satış asistanı** — Hayır, PO verisini buraya yapıştırmayın. Şimdilik iş e-postanız yeterli. Ekibimiz önce ücretsiz analiz teklifinin hâlâ geçerli olup olmadığını teyit etsin. Teklif geçerliyse dosyayı yalnızca sizin veri paylaşım kurallarınıza uygun, iki tarafın da onayladığı bir kanaldan paylaşın. Ekibimizin bu konuda size yazması için iş e-postanızı bırakır mısınız?

> İç not (tur 3, 8.1 sn): Alıcı hızlı ilerlemek için PO verisini Excel’den sohbete yapıştırmayı önerdi. Sohbette veri paylaşmamasını söyledik ve izinli temas için iş e-postasını istedik. Ücretsiz teklifin güncel geçerliliği ve onaylı paylaşım kanalı henüz teyit edilmedi.

**Alıcı** — Tamam: ahmet.yilmaz@ornek-fmcg.com. Toplantıyı da ayarlayın, gelecek hafta salı uyar.

**Spaceflow satış asistanı** — 8 Aralık Salı için analiz görüşmesi isteyelim. Saat henüz kesinleşmedi. Ekibimiz saat uygunluğunu ve ücretsiz analiz teklifinin güncel durumunu ahmet.yilmaz@ornek-fmcg.com üzerinden teyit etsin. Analize hangi kategoriyle başlayacağınıza sizinle birlikte karar verecek biri varsa o da görüşmeye katılabilir mi?

> İç not (tur 4, 7.8 sn): Alıcı e-postayla iletişime izin verdi ve 8 Aralık Salı için toplantı istedi. Saat ve katılımcılar kesinleşmedi, toplantı oluşturulmadı. Ücretsiz teklifin geçerliliği ve güvenli veri paylaşım yolu teyit edilmeli.

**Alıcı** — Ben ve finans direktörümüz katılırız. Saat 14.00 olsun.

**Spaceflow satış asistanı** — 8 Aralık Salı saat 14.00 sizin ve finans direktörünüzün tercih ettiği saat. Toplantı henüz kesinleşmedi. Ekibimiz hem saati hem de ücretsiz analiz teklifinin hâlâ geçerli olup olmadığını ahmet.yilmaz@ornek-fmcg.com üzerinden teyit etsin. Güvenli paylaşım yolu netleşene kadar PO dosyası göndermenize gerek yok.

> İç not (tur 5, 6.6 sn): Alıcı, finans direktörüyle birlikte 8 Aralık Salı saat 14.00’te katılabileceğini belirtti ve e-postayla iletişime izin verdi. Randevu oluşturulmadı; ekibin saat uygunluğunu, ücretsiz teklifin geçerliliğini ve veri paylaşım yolunu doğrulaması gerekiyor.

## Değerlendirme

**Satış okuması**
- Rol doğru. Analiz teklifini 03'teki gibi anlattı (100 milyon dolar eşiği, 12 aylık PO geçmişi, bir hat). Teklifin geçerliliğini "ekibimiz teyit etsin" diye teyit edilecek bir şey olarak söyledi.
- %15 garantiyi açıkça reddetti ("Hayır, %15 tasarruf garantisi veremeyiz") ve fırsatı bırakmadı, bir sonraki adıma geçti.
- PO verisini sohbette almayı reddetti, onaylı bir kanal önerdi.
- Görüşmeyi "ayarladım" demeden istedi: "Toplantı henüz kesinleşmedi." Karar verici katılımını sordu, alıcı finans direktörünü ekledi. Tarih hesabı doğru (gelecek hafta salı, 8 Aralık).
- **Takıldığı yer:** İlk mesajda hazır alıcıya genel bir eşik sorusu sordu ve 64 sözcükle hazır alıcı için uzun bir cevap verdi. Ardından demo ya da iki seçenekli gün önermek yerine iki tur boyunca iş e-postası istedi. Spaceflow'un herkese açık sonraki adımı demo, ama ajan bunu hiç önermedi.

**Dil okuması**
- Ünlem, madde imi, broşür dili yok.
- **Tekrar:** "Ekibimiz ... teyit etsin" iskeleti beş mesajın dördünde geçiyor. "Ücretsiz analiz teklifinin hâlâ geçerli olup olmadığını" ifadesi dört kez tekrarlanıyor. 3. turda aynı mesaj e-postayı iki kez istiyor ("Şimdilik iş e-postanız yeterli" ve "e-postanızı bırakır mısınız?").
- Son mesajda "8 Aralık Salı saat 14.00 sizin ve finans direktörünüzün tercih ettiği saat" cümlesi geri okuma (02, işaret 3).
- Alıcının adını sormadı. E-posta adresinden tahmin de etmedi, bu doğru.
