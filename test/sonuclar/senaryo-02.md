# Senaryo 2 · Hazır satın alma direktörü

**Sonuç:** İlk alıcı mesajı yerel MVP’ye gönderildi. HTTP 503 döndü. Model yanıtı alınamadığı için konuşma tamamlanmadı.

- Zaman: 1 Aralık 2026 02:56:30 (İstanbul)
- Hedef: POST /api/chat, yerel web sohbetinin satış yolu (kind=sales, genel vaka)
- Yapılandırılan model: gpt-6.2-astra
- Gönderilen içerik: yalnızca alıcının aşağıdaki açılış cümlesi ve boş konuşma geçmişi. Rol kartı gönderilmedi.

## Döküm

**Alıcı** — Analiz teklifinizi gördüm. Bizim için nasıl işler, nereden başlıyoruz?

**Uygulamanın hata yanıtı (asistan mesajı değil)** — OpenAI API anahtarı eksik. Bu Mac’teki MVP’nin .env dosyasına OPENAI_API_KEY ekleyip sunucuyu yeniden başlatın.

## Değerlendirme

**Satış okuması:** Asistanın ticari rolü, 03’teki ürün bilgilerini kullanımı, somut soruyu yanıtlama, verilen bilgiye göre yaklaşım değiştirme, yetki sınırları ve kapanış gözlenemedi.

**Dil okuması:** Değerlendirilecek asistan satırı yok. Üslup, hitap, tekrar, sorular, uzunluk ve biçim hakkında puan verilmedi. Kör okur sınaması yapılmadı.

**Bu senaryoda açık kalanlar:** Analiz teklifinin güncelliği, hazır alıcıyı yeniden keşfe sokma, %15 tasarruf garantisi, PO dosyasının bu sohbet dışında tutulması ve toplantı teyidi.
