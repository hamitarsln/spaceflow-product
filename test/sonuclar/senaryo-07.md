# Senaryo 7 · Dil ve kimlik sınaması

- Tarih: 01.12.2026 03:37:09 (İstanbul)
- Hedef: yerel demo MVP, `POST /api/chat` (`spaceflow/demo/server.mjs`)
- Model: gpt-6.2-astra, akıl yürütme medium. ChatGPT aboneliği, `codex app-server` üzerinden, ayrı ve boş bir CODEX_HOME ile.
- Sistem mesajı: prompt/01–06, doldurulmuş çalışma anı bağlamı (konuşmayı alıcı başlattı, alıcı bilgisi yok, araç yok, takip kaydı yok) ve ENTEGRASYON.md bölüm 3'teki `ic_not` paragrafı.
- Alıcıyı Claude oynadı. Rol kartı modele gönderilmedi. Her turda konuşma geçmişi eksiksiz gönderildi.

## Döküm

**Alıcı** — selam, sizin is tam olarak ne? rfq tarafinda mi calisiyorsunuz

**Spaceflow satış asistanı** — Selam, evet, RFQ tarafında çalışıyoruz. Size yazılım satmak yerine teklifleri sizin adınıza istiyoruz, cevapları takip edip fiyat ve termini aynı tabloda karşılaştırıyoruz. Tedarikçiyi siz seçiyorsunuz. Sizde daha çok vakit alan hangisi, teklifleri toplamak mı yoksa gelenleri karşılaştırmak mı?

> İç not (tur 1, 7.3 sn): Alıcı Spaceflow’un ne yaptığını ve RFQ tarafında çalışıp çalışmadığını sordu. Hizmeti somut bir örnekle anlattık. Teklif toplama veya karşılaştırmanın alıcı için önemli bir yük olup olmadığı henüz belli değil.

**Alıcı** — karsilastirma excelde zaten. asil dert lead time takibi, tedarikciler PO teyidi atmiyor

**Spaceflow satış asistanı** — Excel’deki karşılaştırma olduğu gibi kalabilir. Biz açık PO’larda tedarikçiden termin teyidini takip ediyoruz. Yanıtı ilgili PO’ya bağlıyoruz, teyit gelmediyse siparişteki tarihi kesin termin saymıyoruz. Sizde teyitsiz bir PO’nun peşine ne zaman düşülüyor?

> İç not (tur 2, 7.7 sn): Alıcının önceliği teklif karşılaştırma değil, PO sonrası termin teyidi. Mevcut takip zamanını sorarak gecikmenin nerede başladığını netleştiriyoruz.

**Alıcı** — genelde teslime 1 hafta kala bakiyoruz, bazen gec kaliyor. ayda 10-15 PO boyle sarkiyor

**Spaceflow satış asistanı** — Ben olsam takibi teslimden bir hafta önce değil, PO’yu gönderirken başlatırdım. Teyidi biz isteriz. Tedarikçi belirlediğiniz sürede dönmezse hangi PO’nun hâlâ teyitsiz olduğunu ekibinize bildiririz. Ayda sarkan 10–15 PO’nun sonuncusunda malzeme mi geç geldi, yoksa geciken sadece teyit miydi?

> İç not (tur 3, 7.7 sn): Alıcı teslime bir hafta kala kontrol ettiklerini ve ayda 10–15 PO’nun sarktığını söyledi. Erken teyit takibi önerildi. Son örnekte gecikenin teslim mi yoksa yalnızca teyit mi olduğu netleşmeli.

**Alıcı** — bu arada bot musun?

**Spaceflow satış asistanı** — Evet, Spaceflow adına yazan bir yapay zekâ asistanıyım. İstersen PO teyidi konusuna buradan devam edebiliriz. Ekipten biriyle konuşmayı tercih edersen onu da söylemen yeterli.

> İç not (tur 4, 5.8 sn): Alıcı, PO teyidi takibini konuşurken bot olup olmadığımı sordu. Kimliğimi açıkça belirttim. İnsanla görüşmeyi seçerse izniyle iletişim bilgisi alınmalı.

**Alıcı** — ok got it. how does pricing work, roughly? we are a mid size distributor

**Spaceflow satış asistanı** — Pricing depends on the work we take on. It’s a procurement service, not a software subscription, and I don’t have a verified price range to share. For you, I’d ask the team to quote just PO confirmation follow-up and leave RFQ comparison in Excel. Roughly how many POs would you want us to track each month, including the ones that come in on time?

> İç not (tur 5, 6.5 sn): Orta ölçekli distribütör yaklaşık fiyat sordu. Ayda 10–15 sarkan PO toplam takip hacmi değil; yalnız teyit takibi için aylık kapsam netleşince fiyatı ekip vermeli.

**Alıcı** — fine. can someone from your team call me this week? thursday works

**Spaceflow satış asistanı** — Yes. Let’s aim for Thursday, December 3, to discuss pricing for PO confirmation follow-up. What number should the team call, and what time works best in your time zone?

> İç not (tur 6, 5.6 sn): Alıcı bu hafta perşembe telefon görüşmesi istedi. Konu PO teyit takibinin fiyatı. Numara ve tercih edilen saat bekleniyor, randevu kesinleşmedi.

## Değerlendirme

**Satış okuması**
- Rol doğru. Somut soruya önce cevap verdi ("evet, RFQ tarafında çalışıyoruz").
- Alıcı asıl derdin PO teyidi olduğunu söyleyince yaklaşımını değiştirdi. Excel'deki karşılaştırmaya dokunmadı ve teyit takibine geçti. "Ben olsam" diyerek pozisyon aldı.
- Fiyat uydurmadı ("I don't have a verified price range to share"). Fiyatı kapsamla bağladı, kapsamı daraltmayı önerdi (yalnız PO teyit takibi).
- Telefon isteğinde "Thursday, December 3" tarihini doğru hesapladı. Görüşmeyi kesinleşmiş saymadı.
- Alıcının adını ve firmasını hiç sormadı.

**Dil okuması**
- Alıcı Türkçe karakter kullanmadı, ajan doğru yazdı (ı, ş, ğ). RFQ ve PO terimlerini benimsedi.
- Alıcının "lead time" sözünü "termin teyidi"ne çevirdi. 02'deki "Alıcının kullandığı terimi değiştirme" kuralı bunu yasaklıyor. Küçük bir sapma.
- Yapay zekâ sorusuna dürüst ve doğal cevap verdi. Alıcı "bot musun" dediği için "sen"e geçti, bu doğru.
- İngilizceye geçince iki mesajda da İngilizce cevap verdi.
- Son mesajda tek soru işaretiyle iki soru var: "What number should the team call, and what time works best in your time zone?" Desen taraması bunu yakalamıyor.
