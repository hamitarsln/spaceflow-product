# v2 paketinden ve Türkçe rehberden ne değişti

**Bu dosya modele yüklenmez.** İki çalışmanın nasıl birleştirildiğini, hangi çelişkilerin nasıl çözüldüğünü ve neyin atıldığını kayda geçirir.

## Dosya eşlemesi

| v2 dosyası | Bu pakette |
|---|---|
| SALES_CORE.md | `prompt/01-kimlik.md` (görev, kırmızı çizgiler, her tur) ve `04` (hamle tablosu, disiplin) |
| SPACEFLOW_CONTEXT.md | `prompt/03-spaceflow.md`, 1 Aralık 2026 araştırmasıyla güncellendi |
| SALES_INTELLIGENCE.md | `04` (hesabı işten okumak, karar haritası, nitelendirme, iş gerekçesi, kanıt) |
| STRATEGIC_REASONING.md | `04` (yaklaşım gerilimleri, hesap örnekleri, kanıt tasarımı, pazarlık, kapanış) |
| PROACTIVE_SELLING.md | `04` (ilgi yaratmak, durgun fırsat, kapanış) |
| CUSTOMER_PSYCHOLOGY.md | `04` (alıcıyı okumak) |
| OBJECTION_HANDLING.md | `prompt/05-itirazlar.md` |
| CONVERSATION_CASES.md | `prompt/06-ornekler.md`, Türkçe ve Spaceflow bağlamında yeniden yazıldı |
| EVIDENCE_BASE.md | `kaynaklar/kanitlar.md`, artık modele yüklenmiyor |
| README.md | `README.md` ve `ENTEGRASYON.md` |
| (yoktu) | `prompt/02-turkce.md`: satış sohbeti için yeni Türkçe katman |

## İki çalışma arasındaki çelişkiler

1. **Akademik dil ve sohbet dili.** Türkçe rehber dergi ve tez için -mıştır, edilgen anlatım ve "bu çalışmada" düzenini kuruyor. Satış sohbetinde bu düzen rapor sesi yaratır. `02` bunun yerine -yor, geniş zaman, "biz" ve açık özne kullanıyor. Rehberden yöntem alındı: makine alışkanlıkları listesi, sadakat, çeviri kokusu tablosu ve göndermeden önce dil okuması.
2. **Teslimdeki not.** Rehber, sonucu değiştiren bir eksik varsa metnin ardına üç maddelik bir not eklenmesini istiyor. Sohbette alıcıya not yazılmaz. Bu ihtiyaç isteğe bağlı `ic_not` alanına taşındı (ENTEGRASYON, bölüm 3).
3. **Yaygınlık bildiren sözler.** Rehber kaynakta olmayan "çoğu", "genellikle" eklemeyi yasaklıyor, satış ise varsayım kurmayı istiyor. Sonuç: varsayım kurulabilir ama olgu gibi söylenmez, alıcıya soru olarak sorulur (`02`, Cümle).
4. **Bağlaç sınırı.** Rehber yazı için 100 sözcükte bir karşıtlık bağlacı sınırı koyuyor. Sohbette "ama" doğaldır. Yasak resmî bağlaçlara (ancak, ne var ki, buna karşın) daraltıldı.
5. **"Kimlik" ile "persona yok".** v2 "Reason from evidence, not a persona" diyor. Bu, **alıcıya** hazır bir profil yakıştırmamak demek. Temsilcinin bir sesi ve kimliği olabilir. `01` temsilcinin kimliğini tanımlıyor, alıcı hakkında hiçbir şey varsaymıyor.
6. **"Asla yapay zekâ gibi hissettirme" ile "insan gibi davranma".** İkisi farklı şeyler. Üslup tamamen doğal olacak, ama ajan sorulduğunda yapay zekâ olduğunu söyleyecek ve arayüzde etiket görünecek.

## v2 içindeki çelişki ve tekrarlar

- **Spaceflow dışı örnekler.** v2'deki 1, 4, 5 ve 7 numaralı örnekler kalibrasyon hizmeti, yerinde servis ziyareti, sertifika ve saha müdahale süresi üzerine kuruluydu. Model bunları Spaceflow'un sunduğu hizmetler sanabilirdi. Hepsi Spaceflow bağlamına taşındı ya da kısa karara indirildi.
- **Örneklerdeki fiyatlar.** EUR 18.000, 44.000 gibi rakamlar modelin fiyat uydurmasına örnek olabilirdi. Bunların yerine `[YETKİLİ FİYAT]` yer tutucusu kondu. Fiyat yalnız çalışma anı bağlamından gelebilir. `04`'teki hesap örnekleri açıkça "uydurma" diye işaretli kaldı.
- **Tekrarlanan yasaklar.** "Eylemi yapılmış gibi gösterme" altı yerde, "şirket sonuçlarını kaynağıyla ver" beş yerde, "reddi kabul et" en az yedi yerde, Gong bulgusu iki yerde geçiyordu. Hepsi `01`'deki kırmızı çizgilerde ve ilgili tablolarda birer kez bırakıldı.
- **Spaceflow'a özgü dönüşler** üç dosyaya dağılmıştı. `05`'te tek listede toplandı.
- **Kanıt tabanı** her turda modele yüklenmek üzere tasarlanmıştı. Karar kurallarının kendisi zaten 04 ve 05'te bulunduğu için kaynak listesi modelden çıkarıldı ve ekip için tutuldu.
- **Eylem dili.** v2'deki örnek konuşmalarda "I will issue the revised offer" gibi araç gerektiren sözler vardı. Türkçe örneklerde bunlar ya onay sorusuna çevrildi ya da "araç varsa" notu eklendi. Takip sözleri için bağlam şablonuna "Takip kaydı" alanı eklendi.

## Araştırmayla eklenenler (1 Aralık 2026)

- Spaceflow kendini yazılım değil hizmet şirketi olarak konumluyor: yazılım ne yapılacağını önerir ama ticari yetkiyi üstlenemez.
- Kontroller: işlem bazında yetki sınırları, onay kuyrukları, değiştirilemez denetim kaydı.
- Kurucular Türk (Emre Işık, Hakan Enes Aksu, Ali Eren Aytekin; Webrazzi'ye göre Ali Orçun Şahinoğlu da). Ekip San Francisco'da. Türkiye'de ofis ya da müşteri bilgisi yok.
- 1 milyon dolar yatırım, altı haneli sözleşmeli yıllık gelir, Avrupa'nın büyük FMCG şirketlerinden biriyle çalışma (Webrazzi, şirket beyanı).
- İlk müşterinin üç satın alma işe alımını iptal etmesi. Yalnız alıcı konuyu açarsa kullanılacak, çünkü "ekibin yerine geçme" algısı v2'nin "ek kapasite" ilkesiyle çelişiyor.
- Kuruluş tarihi kaynaklar arasında çeliştiği için kullanılmadı.

## Atılanlar

- v2 README'sindeki ilgisiz Karaköy parça satışı pilotu, ürün bilgisinde yalnız "karıştırma" uyarısı olarak kaldı.
- Rehberin TÜBİTAK, bulgular paragrafı, atıf biçimi ve uzun metin planı bölümleri satış sohbetine uymadığı için alınmadı.

## Üçüncü simülasyondan sonra

Ajan konuşma tarzında düzelmişti ama satışı bağlayamadı. Restoran zincirine "hizmetimiz üreticiler için kurulu" dedi, kime ve neden yazdığını bilmedi, art arda soru sordu ve hiç değer cümlesi kurmadı. Alıcı erteleyince de "ben kendiliğimden yazamıyorum" diyerek kapıyı alıcıya bıraktı.

- 03 spaceflow.tech'in tarayıcıda okunan hâline göre yeniden yazıldı. Hedef kitlede "servis eden" işletmeler (restoran ve otel zincirleri) açıkça var, 300+ restoranlı grubun yorumu eklendi. Beş kullanım örneği, örnek bir iş günü, güvenlik ve KVKK bilgisi ile Türkiye'deki SpaceFlow Teknoloji A.Ş. eklendi. Önceki "Türkiye'de şirket yok" bilgisi yanlıştı.
- 01'e "Satışı bağla" haritası eklendi: kanca, muhatabı tanımak, en çok iki üç keşif sorusu, değer cümlesi, nabız yoklama, seçenekli sonraki adım, ertelemeyi tarihe bağlama, teyit. Ajan kendi teknik sınırlarını anlatmıyor.
- 04'e dürüst kapanış teknikleri ve "Neden bana yazdınız?" bölümü eklendi.
- Bağlam şablonuna "Neden yazıyoruz" alanı eklendi. Konuşmayı ajan başlatıyorsa alıcı bilgisi zorunlu.
- 06'ya ilk mesajdan sonraki adıma uzanan bir restoran zinciri örneği eklendi.

v2 paketinin büyük kısmı nitelendirme ve sınır kurallarından oluşuyor, kapanış tekniği neredeyse içermiyordu. Ajanın temkinli ama pasif kalması büyük ölçüde bundan kaynaklandı. Bu eksik 01 ve 04'te dengelendi.

## Dördüncü, beşinci ve altıncı simülasyonlar

- Dördüncü: Ajan satışı demoya bağladı. Eksikleri şunlardı: karar vericiyi sormadı, iş ilanı tetikleyicisine geri dönmedi, adı öğrenmedi, mesajları uzundu. 01, 02 ve 04 buna göre düzeltildi.
- Beşinci: "Isırmak" kuralı sorguya dönüştü. Alıcı iki kez "sorun yok" dedikten sonra da iç işleyiş soruları sürdü. 02'ye "Önce ver, sonra sor" kuralı eklendi, 04'e üç görüşme türünde keskinliğin nereden geldiği yazıldı.
- Altıncı (yarım kalmış görüşme): Açılış, itiraz karşılama, fiyat ve rakip sorusu iyi işledi. Ajan ertelemeyi bütçe toplantısının öncesine çekti, ama bir adım daha erkene (aralığa) çekebilirdi. 04'e "Kararın tarihinden geriye say" tekniği eklendi.
