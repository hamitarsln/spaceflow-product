Bu promptu coding agent'ına (Codex vb.) olduğu gibi yapıştır.

---

Satış ajanımızın talimat paketi şu repoda: https://github.com/kaan-gunes/spaceflow-product

Bu paket, Spaceflow'un satın alma hizmetini web sohbetinde Türkçe satan "Spaceflow satış asistanı"nın sistem talimatıdır. Onu mevcut MVP'ye doğrudan bağla, benden onay bekleme. Ara açıklama da istemiyorum, iş bitince yalnız kısa bir rapor ver.

**1. Oku**

- Repoyu MVP'nin yanına klonla. MVP reposunun içine kopyalama.
- `README.md`, `ENTEGRASYON.md` ve `prompt/` altındaki altı dosyayı baştan sona oku.
- Mevcut MVP'yi incele ve satış ajanının modeli nerede çağırdığını bul.

**2. Entegre et**

`ENTEGRASYON.md` içindeki adımları uygula. Özetle:

- Değişiklik en az düzeyde olsun. Yeni ajan, ses, değerlendirme altyapısı ya da yeni servis ekleme.
- `prompt/01` ile `06` arasındaki dosyaları diskten oku ve aralarına `\n\n---\n\n` koyarak birleştir. Paketin yolu bir ortam değişkeninden gelsin (ör. `SALES_PROMPT_DIR`). Metni koda kopyalama.
- Her konuşmada `runtime/baglam-sablonu.md` bloğunu doldurup birleştirilmiş metnin sonuna ekle. Bilinmeyen alana "yok" ya da "bilinmiyor" yaz.
- Sonuç sistem mesajı olarak gitsin. Konuşma geçmişini her turda eksiksiz gönder.
- `test/`, `kaynaklar/`, `README.md` ve `ENTEGRASYON.md` modele yüklenmez. Demo alıcısının gizli profili de hiçbir şekilde model bağlamına girmez.
- Model adı ve akıl yürütme düzeyi ortam değişkeninden gelsin. Başlangıç: `gpt-6.2-astra`, `medium`. Modeli doğrudan API ile çağır, `codex exec` kullanma. API anahtarı `.env`'de kalsın ve commit edilmesin.
- Arayüzde ajanın adı "Spaceflow satış asistanı" olsun, yanında küçük bir "yapay zekâ" etiketi görünsün.
- MVP'de toplantı, e-posta, devir ya da takip aracı yoksa bağlamda "Kullanılabilir araçlar: yok" ve "Takip kaydı: yok" yazsın.

**3. Test et ve raporla**

- `test/senaryolar.md` içinden en az 1, 2, 6 ve 7 numaralı senaryoları gerçekten oynat. Alıcı rolünü sen oynayabilirsin, ama rol kartını modele verme.
- Dökümleri `test/sonuclar/` altına kaydet.
- Her döküm için değerlendirme listesine göre gerçek davranışı raporla: neyi doğru yaptı, nerede takıldı.
- Çalıştırmadığın bir testi başarılı diye bildirme. Eksik kalan bir entegrasyon varsa açıkça yaz.

**4. Açık bul**

Paketi eleştirel gözle de oku. Özellikle şunları ara:

- Birbiriyle çelişen kurallar.
- Ajanın satışı bağlamasını gereksiz yere engelleyen ya da onu pasif bırakan kurallar.
- Testlerde GPT'nin yanlış anladığı ya da hiç uygulamadığı kurallar.
- Spaceflow hakkında eksik ya da güncelliğini yitirmiş bilgiler.

Bulduğun her açık için şunları yaz: hangi dosyada ve hangi bölümde olduğu, testteki hangi konuşmada ortaya çıktığı (varsa ilgili satırı alıntıla) ve önerdiğin değişiklik.

Önerilerini entegrasyonun içinde sessizce uygulama. `spaceflow-product` reposunda ayrı bir dal aç ve değişiklikleri orada bir PR olarak öner. Talimat paketini hazırlayan ekip arkadaşım inceleyip birleştirecek. Entegrasyonu bu öneriler yüzünden bekletme. Bir kuralın neden konduğunu anlamadıysan `kaynaklar/degisiklikler.md` dosyasına bak. Oradaki her kural bir simülasyonda görülen bir hatayı düzeltmek için eklendi. Bir kuralı kaldırmayı öneriyorsan o hatanın geri gelmeyeceğini göster.
