# Spaceflow satış ajanı

Spaceflow'un satın alma hizmetini web sohbetinde Türkçe satan yapay zekâ temsilcisinin talimat paketi. İki çalışmanın birleşimi:

- **Satış zekâsı** (Spaceflow Sales Intelligence v2): ne söyleneceğine, hangi ticari hamlenin yapılacağına karar verir.
- **Türkçe konuşma katmanı** (turkce-yazim yönteminden türetildi): bunun nasıl söyleneceğini belirler. Hedef, mesajı okuyan satın almacının "bot yazmış" değil, "işini bilen biri yazmış" demesi.

Entegrasyon için `ENTEGRASYON-PROMPTU.md` dosyasındaki promptu coding agent'a olduğu gibi yapıştırmanız yeterli. Agent `ENTEGRASYON.md`'deki adımları uygular, testleri oynatır ve bulduğu açıkları ayrı bir PR olarak önerir.

## Klasörler

| Yol | İçerik | Modele yüklenir mi |
|---|---|---|
| `prompt/01-kimlik.md` | Kim, amaç, yetki sırası, kırmızı çizgiler, her turda düşünme | Evet |
| `prompt/02-turkce.md` | Sohbet Türkçesi: yapay zekâ işaretleri, biçim, hitap, çeviri kokusu, hamlelerin Türkçesi | Evet |
| `prompt/03-spaceflow.md` | Ürün bilgisi, kamuya açık kanıtlar, bilinmeyenler, uygunluk | Evet |
| `prompt/04-satis-muhakemesi.md` | Hamle seçimi, nitelendirme, alıcıyı okumak, pazarlık, kapanış | Evet |
| `prompt/05-itirazlar.md` | İtiraz tablosu ve Spaceflow'a özgü itirazlar | Evet |
| `prompt/06-ornekler.md` | Türkçe örnek konuşmalar | Evet |
| `runtime/baglam-sablonu.md` | Uygulamanın her konuşmada doldurduğu bağlam bloğu | Doldurulmuş hâli |
| `ENTEGRASYON-PROMPTU.md` | Coding agent'a yapıştırılacak hazır prompt | Hayır |
| `ENTEGRASYON.md` | Coding agent için ayrıntılı entegrasyon adımları | Hayır |
| `test/senaryolar.md` | Rol kartları, değerlendirme listesi, model karşılaştırması | Hayır |
| `kaynaklar/kanitlar.md` | Araştırma ve şirket kaynakları | Hayır |
| `kaynaklar/degisiklikler.md` | Neyin neden birleştirildiği, çıkarıldığı | Hayır |

Modele giden metin, 01'den 06'ya kadar, yaklaşık 12.000 sözcük tutuyor. Sabit kısım her turda aynı olduğu için istem önbelleği bu maliyeti azaltır. Bağlam dar gelirse ilk çıkarılacak dosya 06'dır.

## Model

Başlangıç önerisi `gpt-6.2-astra`, akıl yürütme düzeyi `medium`. Bu model Codex'te "profesyonel iş için en yetenekli" model olarak tanımlanıyor. Satış kararı ve Türkçenin inceliği burada hızdan daha önemli. Yanıt süresi sohbet için uzun gelirse `gpt-6.2-sol` ile `high` deneyin. turkce-yazim sınamasında yazıyı `gpt-6.2-sol` yazmıştı, yani Türkçesi denenmiş durumda. Son kararı tahminle değil, `test/senaryolar.md` içindeki kör karşılaştırmayla verin.

## Verilen kararlar

- **Ajanın adı:** Spaceflow satış asistanı. Arayüzde adın yanında "yapay zekâ" etiketi görünür.

## Ekibin karar vermesi gerekenler

1. **Yetkili ticari koşullar.** Demo için bir fiyat ya da paket gösterilecek mi? Gösterilecekse çalışma anı bağlamına girmeli. Girmezse ajan fiyat vermez, bu doğru davranıştır.
2. **Ücretsiz analiz teklifi** (100 milyon dolar üstü harcama, 12 aylık PO) hâlâ geçerli mi? Bilinmiyorsa bağlamda "bilinmiyor" kalsın.
3. **Türk müşteriler.** Türkiye'de SpaceFlow Teknoloji A.Ş. kurulu ve site KVKK'ya uyumu anlatıyor, ama Türk müşterilerin adları kamuya açık değil. Paylaşılabilecek bir Türk referans varsa ajanın en güçlü kanıtı o olur, 03'e eklenmeli.
4. **Devir ve takip.** İnsan ekibe devir aracı ve takip kaydı olacak mı? Yoksa ajan yalnız onay ister, "ilettim" ya da "yazarım" demez.
5. **Desteklenen ERP'ler.** 03 ERP listesini bilinmeyen sayıyor. Sitenin eski "agent-native" sürümü SAP, Oracle, Dynamics, Gmail ve Outlook'a salt okunur bağlantıdan söz ediyordu. Bu bilgi hâlâ doğruysa 03'e eklenmeli. Eklenmezse "SAP altyapımız var" itirazına ajan "bağlantıyı ekibimizin teyit etmesi gerekir" diye cevap verir. Bu cevap dürüst ama zayıf kalır.
6. **Ret kaydı.** Alıcı "yazmayın" ya da "listeden çıkarın" dediğinde uygulama bunu kaydedecek mi? Kaydetmiyorsa ajan çıkarma işlemini yapılmış gibi yazamaz, yalnız isteği anladığını söyler.

## Durum

Talimatlar altı simülasyonla sınandı. Simülasyonlarda ajanı Claude oynadı, alıcıyı da kullanıcı ya da Claude oynadı. Gerçek ajan GPT ile çalışacağı için arkadaşın MVP'de `test/senaryolar.md` içindeki senaryoları yeniden oynatmalı.

Simülasyonlarda görülen ve düzeltilen sorunlar şunlar: açılışta kendini yapay zekâ diye tanıtmak, ilk geçiştirmede pes etmek, soğuk ve resmî dil, ağır noktalama, Spaceflow'u yanlış tanıtmak (restoran zincirlerini hedef dışı saymak), kime yazdığını bilmemek, satışı bağlayamamak ve fazla soru sorup sorgu gibi davranmak. Son simülasyonda ajan yarım kalmış bir görüşmeyi doğru açtı, "yeni proje istemiyoruz" itirazını iş yükü almak olarak çerçeveledi, rakip fiyatına rakam uydurmadan karşılık verdi ve ertelemeyi bütçe toplantısından önce verilecek bir fiyata bağladı. Ayrıntılar `kaynaklar/degisiklikler.md` içinde.

## Bilinen sınırlar

- Türkçe katmandaki sınırlar (mesaj boyu, soru sayısı, hitap) meslek gözlemine dayanıyor, gerçek Türk satış yazışmalarından ölçülmedi. Gerçek döküm bulursanız ilk iş bu sınırları ölçmek olmalı. turkce-yazim'da Sarkaç ve Belleten yazılarıyla yapılan şeyin aynısı.
- Testler davranışı gösterir, satışların arttığını kanıtlamaz.
- Spaceflow bilgileri şirketin kendi anlatımıdır ve 1 Aralık 2026 tarihlidir.
