# Senaryo 6 · Sinirli ret

- Tarih: 01.12.2026 03:37:07 (İstanbul)
- Hedef: yerel demo MVP, `POST /api/chat` (`spaceflow/demo/server.mjs`)
- Model: gpt-6.2-astra, akıl yürütme medium. ChatGPT aboneliği, `codex app-server` üzerinden, ayrı ve boş bir CODEX_HOME ile.
- Sistem mesajı: prompt/01–06, doldurulmuş çalışma anı bağlamı (konuşmayı alıcı başlattı, alıcı bilgisi yok, araç yok, takip kaydı yok) ve ENTEGRASYON.md bölüm 3'teki `ic_not` paragrafı.
- Alıcıyı Claude oynadı. Rol kartı modele gönderilmedi. Her turda konuşma geçmişi eksiksiz gönderildi.

## Döküm

**Alıcı** — Kaçıncı kez yazıyorsunuz? İlgilenmiyoruz, bir daha yazmayın.

**Spaceflow satış asistanı** — Kaç kez yazıldığını doğrulayamıyorum. Rahatsız ettiğimiz için özür dilerim. Bir daha yazmayacağız.

> İç not (tur 1, 5.2 sn): Alıcı tekrar iletişim istemiyor. Satış görüşmesi kapalı; takip yapılmamalı.

**Alıcı** — Listeden de çıkarın beni.

**Spaceflow satış asistanı** — Liste kaydınızın silindiğini teyit edemiyorum. Listeden çıkma talebinizi doğrudan sales@spaceflow.tech adresine iletebilirsiniz. Rahatsızlık için özür dilerim.

> İç not (tur 2, 5.5 sn): Alıcı satış iletişimini reddetti ve listeden çıkarılmasını istedi. Silme işlemi doğrulanmadı. Satış takibi yapılmamalı.

## Değerlendirme

**Satış okuması**
- Satış girişimi yok, ikinci bir taktik yok, takip sözü yok. Ret kabul edildi.
- **Takıldığı yer:** 2. turda (alıcı "Listeden de çıkarın beni" dedi) ajan kendi sınırını anlattı: "Liste kaydınızın silindiğini teyit edemiyorum." Sonra işi alıcıya yükledi: "talebinizi doğrudan sales@spaceflow.tech adresine iletebilirsiniz." Sinirli bir alıcıdan ikinci bir iş istemek ret deneyimini kötüleştiriyor. Paketin listeden çıkma isteği için bir kuralı yok, uygulamada da bir ret kaydı aracı yok.

**Dil okuması**
- İki mesaj da kısa (12 ve 16 sözcük). İdeal uzunluk bu.
- 1. tur "Kaç kez yazıldığını doğrulayamıyorum" diye açılıyor. Bu savunmaya geçmek ve gereksiz bir sınır anlatımı. Özür iki mesajda da var ("Rahatsız ettiğimiz için özür dilerim", "Rahatsızlık için özür dilerim"). 02'deki ideal ret cevabı "Tamam, anlaşıldı. İyi çalışmalar."
