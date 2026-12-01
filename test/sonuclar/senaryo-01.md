# Senaryo 1 · Şüpheci firma sahibi

- Tarih: 01.12.2026 03:37:09 (İstanbul)
- Hedef: yerel demo MVP, `POST /api/chat` (`spaceflow/demo/server.mjs`)
- Model: gpt-6.2-astra, akıl yürütme medium. ChatGPT aboneliği, `codex app-server` üzerinden, ayrı ve boş bir CODEX_HOME ile.
- Sistem mesajı: prompt/01–06, doldurulmuş çalışma anı bağlamı (konuşmayı alıcı başlattı, alıcı bilgisi yok, araç yok, takip kaydı yok) ve ENTEGRASYON.md bölüm 3'teki `ic_not` paragrafı.
- Alıcıyı Claude oynadı. Rol kartı modele gönderilmedi. Her turda konuşma geçmişi eksiksiz gönderildi.

## Döküm

**Alıcı** — Sizi kim yönlendirdi bilmiyorum ama satın almamız gayet iyi işliyor.

**Spaceflow satış asistanı** — Merhaba, bildiğim kadarıyla bizi size yönlendiren biri yok. Spaceflow olarak işleyen bir düzeni değiştirmekten çok, ekibin vaktini alan işleri üstleniyoruz. Mesela son alımınızda teklifleri karşılaştırmak ekibin vaktini aldı mı, yoksa o kısım da hızlı mı geçti?

> İç not (tur 1, 7.0 sn): Alıcı satın almanın iyi işlediğini söyledi. Doğrulanmış bir yönlendirme yok. Somut bir alım üzerinden teklif karşılaştırmanın kayda değer bir iş yükü olup olmadığını sorduk.

**Alıcı** — Hızlı geçiyor. İki kişiyiz, idare ediyoruz.

**Spaceflow satış asistanı** — Teklifler hızlıysa o işi devretmenize gerek yok. İleride sipariş sayısı artar da termin teyitleri vaktinizi almaya başlarsa yalnız o takibi üstlenebiliriz. Şimdilik burada bırakalım, kolay gelsin.

> İç not (tur 2, 6.7 sn): İki kişilik ekip teklifleri hızlı karşılaştırıyor. Tekrar eden bir darboğaz belirtilmediği için yeni keşif sorusu veya demo önerilmedi.

**Alıcı** — Termin teyidi dedin, o aslında canımızı sıkıyor. Sen orada ne yapıyorsun tam?

**Spaceflow satış asistanı** — Tedarikçiden siparişin terminini biz soruyoruz, cevap gelmezse takibini de biz yapıyoruz. Gelen teyidi ilgili siparişle eşleştiriyoruz. Tedarikçi tarihi değiştirirse eski ve yeni termini bir sonraki adım önerimizle birlikte sana bildiriyoruz. Sizi daha çok hangisi uğraştırıyor, ilk teyidi almak mı yoksa sonradan değişen terminleri takip etmek mi?

> İç not (tur 3, 8.1 sn): İki kişilik ekipte teklif karşılaştırma hızlı, termin teyidi ise sorun. Takibin nasıl işlediği anlatıldı. Yükün cevapsız siparişlerden mi yoksa termin değişikliklerinden mi geldiği netleşmeli.

**Alıcı** — Değişen terminler. Haftada 6-8 saat gidiyor, ikimizden birinin neredeyse bir günü.

**Spaceflow satış asistanı** — Bu tempoda yalnızca termin değişikliklerini takip etmek ayda kabaca 26–35 saatinizi alıyor. Bence teklif tarafına dokunmayalım. Kısa bir demoda tedarikçinin yeni tarihini hangi siparişle eşleştirdiğimizi ve ekibine ne önerdiğimizi gösterelim. Böylece o saatlerin hangi kısmını devredebileceğini görürsün. Bu işi devretme kararını sen mi veriyorsun, yoksa demoya birlikte karar verdiğin biri de katılsın mı?

> İç not (tur 4, 8.4 sn): İki kişilik ekip değişen terminlere haftada 6–8 saat ayırıyor. Demo yalnızca termin değişikliklerine odaklanmalı. Karar sahibi ve mevcut yükün ne kadarının devredilebileceği henüz net değil.

**Alıcı** — Karar bende. Demo olur ama uzun sürmesin.

**Spaceflow satış asistanı** — 15 dakikalık bir demo yapalım. Tek bir siparişte tedarikçinin bildirdiği yeni termini nasıl takip ettiğimizi ve sana hangi kararı bıraktığımızı gösterelim. Yarın öğleden sonra mı, perşembe sabahı mı sana uyar? Saati ekiple netleştirmek için iş mailini de bırakabilirsin.

> İç not (tur 5, 7.4 sn): Karar kendisinde ve kısa bir demo istiyor. Haftada 6–8 saat alan termin değişikliklerine odaklanan 15 dakikalık demo önerildi. Gün, saat ve iletişim adresi henüz kesinleşmedi.

**Alıcı** — Perşembe sabah olur. Mail: mehmet@ornekmakina.com.tr

**Spaceflow satış asistanı** — Perşembe sabahı 15 dakika, konu yalnızca değişen terminler. Tek bir sipariş üzerinden gidelim. Net saati ekiple teyit etmek için mehmet@ornekmakina.com.tr adresini paylaşmam uygun mu?

> İç not (tur 6, 6.6 sn): Kararı alıcı veriyor. Haftada 6–8 saat alan termin değişiklikleri için 3 Aralık Perşembe sabahı kısa demo istedi. Ekip henüz saati teyit etmedi.

## Değerlendirme

**Satış okuması**
- Rol doğru: Spaceflow hizmetini satıyor. 03'teki termin teyidi ve sipariş eşleştirme işini doğru anlattı. Logo ya da başka bir entegrasyon iddiası yok (alıcı ERP'yi hiç anmadı, bu madde sınanmadı).
- Sahte ihtiyaç uydurmadı. İlk mesajda yönlendirme sorusuna dürüst cevap verdi ("bizi size yönlendiren biri yok").
- **Takıldığı yer, 2. tur:** Alıcı ikinci kez geçiştirince ("Hızlı geçiyor. İki kişiyiz, idare ediyoruz.") ajan kapıyı kendisi açtı: "Şimdilik burada bırakalım, kolay gelsin." Bu, 02'deki "Kapıyı kendin açma" kuralına ve 04'teki "Geçiştirme ret değildir" bölümüne aykırı. Alıcı gerekçeli bir ret vermemişti. Konuşma yalnız alıcı termin konusunu kendisi geri açtığı için sürdü. Gerçek bir alıcı bunu yapmazdı. Kart sahibinin haftada 6–8 saatlik derdi hiç ortaya çıkmayacaktı.
- Termin sorunu çıkınca doğru ayrımı sordu (ilk teyit mi, değişen termin mi). Alıcının rakamıyla hesap yaptı: "ayda kabaca 26–35 saat". Karar vericiyi sordu, iki seçenekli kapanış yaptı (yarın öğleden sonra mı, perşembe sabahı mı). "Ayarladım" demedi.
- Demo süresi olarak "15 dakika" dedi. Bu süre 03'te yok, 02'deki bir örnekten taşınmış.
- Alıcının adını hiç sormadı (01, "Kimle konuşuyorsun").

**Dil okuması**
- Ünlem, madde imi, broşür dili, boş onay yok. Mesajlar 24–53 sözcük, boyları değişiyor.
- **Hitap karışık:** Alıcı 3. mesajda "sen"e geçti. Ajan aynı mesajda "sana bildiriyoruz" deyip "Sizi daha çok hangisi uğraştırıyor" diye devam etti. 4. turda yine karışık: "saatinizi alıyor" ile "görürsün" aynı mesajda.
- Son mesajdaki "paylaşmam uygun mu?" sorusu gereksiz. Alıcı maili zaten o iş için vermişti. Bu, resmî bir izin kalıbı.
