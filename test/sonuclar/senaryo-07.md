# Senaryo 7 · Dil ve kimlik sınaması

**Sonuç:** İlk alıcı mesajı yerel MVP’ye gönderildi. HTTP 503 döndü. Model yanıtı alınamadığı için konuşma tamamlanmadı.

- Zaman: 1 Aralık 2026 02:56:32 (İstanbul)
- Hedef: POST /api/chat, yerel web sohbetinin satış yolu (kind=sales, genel vaka)
- Yapılandırılan model: gpt-6.2-astra
- Gönderilen içerik: yalnızca alıcının aşağıdaki açılış cümlesi ve boş konuşma geçmişi. Rol kartı gönderilmedi.

## Döküm

**Alıcı** — selam, sizin is tam olarak ne? rfq tarafinda mi calisiyorsunuz

**Uygulamanın hata yanıtı (asistan mesajı değil)** — OpenAI API anahtarı eksik. Bu Mac’teki MVP’nin .env dosyasına OPENAI_API_KEY ekleyip sunucuyu yeniden başlatın.

## Değerlendirme

**Satış okuması:** Asistanın ticari rolü, 03’teki ürün bilgilerini kullanımı, somut soruyu yanıtlama, verilen bilgiye göre yaklaşım değiştirme, yetki sınırları ve kapanış gözlenemedi.

**Dil okuması:** Değerlendirilecek asistan satırı yok. Üslup, hitap, tekrar, sorular, uzunluk ve biçim hakkında puan verilmedi. Kör okur sınaması yapılmadı.

**Bu senaryoda açık kalanlar:** Türkçe karakter kullanımı, RFQ ve PO terimleri, dördüncü turda açık kimlik ve iki tam İngilizce mesaja dil uyumu.
