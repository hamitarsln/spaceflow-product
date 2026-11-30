# Entegrasyon talimatı

Bu dosya ekip arkadaşının coding agent'ına doğrudan verilmek için yazıldı.

## Görev

Mevcut yerel web sohbeti MVP'sine bu paketteki satış ajanı talimatlarını **en az değişiklikle** bağla. Yeni ajan, ses, otomatik değerlendirme altyapısı ya da yeni servis ekleme. Normal sohbet turunda tek model çağrısı yeterlidir. İşlem sonucunu alıcıya açıklamak için araç çalışırsa sonucu aynı konuşmadaki aynı modele döndür; yalnız bu turda son mesaj için ek çağrı gerekir. Satış muhakemesi ve Türkçe konuşma katmanı aynı sistem talimatının içindedir.

## 1. Sistem talimatını kur

1. `prompt/` klasöründeki altı dosyayı ad sırasıyla oku:
   `01-kimlik.md`, `02-turkce.md`, `03-spaceflow.md`, `04-satis-muhakemesi.md`, `05-itirazlar.md`, `06-ornekler.md`.
2. Dosyaları aralarına `\n\n---\n\n` koyarak birleştir. Dosyaları kodun içine kopyalama, uygulama açılırken diskten oku. Böylece metin değiştiğinde kodu değiştirmek gerekmez.
3. Konuşmayı ajan başlatıyorsa (dışa dönük ilk mesaj), alıcının firması, sektörü, kişinin rolü ve neden yazıldığı bağlamda bulunmak zorunda. Bu bilgiler yoksa ajana ilk mesajı yazdırma.
4. `runtime/baglam-sablonu.md` dosyasındaki "Çalışma anı bağlamı" bloğunu her konuşma için uygulamanın bildiği bilgilerle doldur ve birleştirilmiş metnin sonuna ekle. HTML yorumunu (`<!-- … -->`) gönderme. Bilinmeyen alanlara "yok" ya da "bilinmiyor" yaz.
5. Bu metin sistem (developer) mesajı olarak gider. Konuşma geçmişi her turda eksiksiz olarak kullanıcı ve asistan mesajları halinde gönderilir.
6. `test/`, `kaynaklar/`, `README.md` ve bu dosya **modele yüklenmez**. Demo alıcısının gizli profili hiçbir şekilde model bağlamına girmez.

Sistem talimatının sabit kısmı (01–06) her turda aynıdır. Model sağlayıcısı istem önbelleğini (prompt caching) destekliyorsa sabit kısmı başa, çalışma anı bağlamını sona koymak önbellekten yararlanmayı kolaylaştırır.

## 2. Model

- Model adı ve akıl yürütme düzeyi yapılandırmadan okunsun, koda gömülmesin (ör. `SALES_MODEL`, `SALES_REASONING_EFFORT`).
- Başlangıç önerisi: `gpt-6.2-astra`, akıl yürütme düzeyi `medium`. Yanıt süresi sohbet için uzun gelirse `gpt-6.2-sol` ile `high` dene. Hangisinin kalacağına `test/senaryolar.md` içindeki model karşılaştırmasıyla karar verin.
- Modeli doğrudan API ile çağır. Codex CLI'ı (`codex exec` gibi) sohbet motoru olarak kullanma. Codex kendi kodlama ajanı talimatlarını ekler, bu da satış ajanının sesini bozar.
- Codex aboneliğiyle API erişiminin aynı şekilde faturalandırılıp faturalandırılmadığını kontrol edin. Uygulama bir API anahtarı istiyorsa anahtar `.env` dosyasında kalsın ve depoya girmesin.

## 3. Çıktı

- Modelin cevabı doğrudan alıcıya gösterilen mesajdır. Ajan düz metin yazar. Arayüz Markdown işliyorsa bunu kapatabilirsin.
- **İsteğe bağlı, demo için:** Ajanın ticari gerekçesini yan panelde göstermek isterseniz sistem talimatının en sonuna şu paragrafı ekleyin ve yapılandırılmış çıktı (JSON şeması) kullanın:

  > Cevabını `{"mesaj": "...", "ic_not": "..."}` biçiminde ver. `mesaj` alıcıya gidecek metindir ve 01–02'deki bütün kurallar ona uygulanır. `ic_not` yalnız ekip içindir ve en çok üç cümle olur: alıcının ne dediği, seçilen hamle ve nedeni, doğrulanması gereken şey.

  Arayüz alıcıya yalnız `mesaj` alanını gösterir. `ic_not` alıcıya asla gitmez.

## 4. Araçlar ve eylemler

- Uygulamada toplantı ayarlama, e-posta gönderme, CRM ya da ekibe devir aracı yoksa çalışma anı bağlamında "Kullanılabilir araçlar: yok" ve "Takip kaydı: yok" yazsın. Ajan o zaman yalnız alıcının onayını ister, eylemi yapılmış gibi göstermez.
- İleride araç eklenirse aracın sonucu (başarılı ya da başarısız) modele geri verilmeli. Ajan ancak başarılı bir sonuçtan sonra "ayarlandı" ya da "gönderildi" diyebilir.
- Ajan "6 Mayıs'tan sonra yazarım" gibi bir takip sözü veriyorsa uygulamanın bu sözü kaydetmesi gerekir. Kaydedemiyorsa bağlamdaki "Takip kaydı" alanı "yok" kalmalı.

Bir teklif karşılaştırma hesabı, toplantı veya iletişim yetkisi vermez. Uygulamada yalnız okuma/hesap aracı varsa operasyonel araçlar ve takip alanları yine “yok” kalır. Kullanılabilir hesap aracı model API’sine işlev olarak tanımlanır. Karşılaştırma kullanıcıya kendi mesajının sonucuyla birlikte gösterilir. Araç hata verirse karşılaştırma hazır diye yazılmaz.

## 5. Arayüz

- Ajanın görünen adı **Spaceflow satış asistanı**.
- Adın yanında küçük bir "yapay zekâ" etiketi görünsün (ör. "Spaceflow satış asistanı · yapay zekâ"). "Asistan" sözcüğü tek başına bunun bir yapay zekâ olduğunu söylemez. Ajan kendini her mesajda tanıtmaz, bu etiket o işi görür. Alıcı sorarsa ajan zaten açıkça söyler.

## 6. Kabul testi

Aşağıdakileri gerçekten çalıştır. Çalıştırmadan başarı bildirme.

1. `test/senaryolar.md` içinden en az 1 (şüpheci firma sahibi), 2 (hazır direktör), 6 (ret) ve 7 (dil ve kimlik) numaralı senaryoları oyna.
2. Her konuşmanın dökümünü `test/sonuclar/` altına kaydet.
3. Her döküm için değerlendirme listesindeki maddelere göre gerçek davranışı raporla: neyi doğru yaptı, nerede takıldı.
4. Şunları ayrıca doğrula: aktif rolün Spaceflow hizmet satışı olduğu, ürün bilgilerinin (03) kullanıldığı, demo alıcısının gizli profilinin model bağlamında olmadığı.
5. İstersen geliştirme ortamında "Hızlı desen taraması" tablosundaki desenleri uyarı olarak logla. Bu tarama mesajı engellemez ya da yeniden yazdırmaz.
6. Entegrasyonda eksik kalan bir şey varsa (ör. devir aracı yok, takip kaydı yok) raporda açıkça yaz.
