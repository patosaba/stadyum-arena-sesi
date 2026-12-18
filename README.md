# 🏟️ Stadyum & Arena Sesi

Bir şarkıyı, futbol stadyumunda ya da basketbol salonunda tribünden canlı dinliyormuşsun gibi uzaktan, derinden ve yankılı duyulacak şekilde işleyen tarayıcı uygulaması.

Kurulum gerekmez: `index.html` dosyasını Chrome veya Edge'de açman yeterli. Tüm işlem tarayıcıda (Web Audio API) yapılır; dosyalar hiçbir yere gönderilmez.

## Özellikler

- **İki mekân**
  - ⚽ **Futbol Stadyumu:** uzun, koyu yankı; karşı tribünlerden geri sekmeler; tezahürat, tribün davulu, ritmik el çırpma ve ıslıklar.
  - 🏀 **Basketbol Salonu:** kapalı salonun yoğun, parlak yansımaları; alkış, ayakkabı gıcırtısı ve top sekmesi.
- **Hazır konumlar:** saha/parke kenarı, alt tribün, üst tribün, stadyum dışı/koridor.
- **Ayarlar:** sahneye uzaklık, mekân büyüklüğü, reverb miktarı, karşı tribün yankısı, seyirci ve saha sesleri, stereo genişlik.
- **Orijinal / Efektli** karşılaştırması.
- **WAV olarak indirme:** işlenmiş şarkıyı kaydeder.
- **Canlı giriş:** başka bir tarayıcı sekmesinde çalan sesi (ör. open.spotify.com) yakalayıp anlık olarak efektten geçirir. Bu modda kayıt yapılmaz. Kopya koruması bazı sitelerde yakalamayı engelleyebilir.

## Kullanım

1. `index.html` dosyasını Chrome veya Edge'de aç.
2. Bir ses dosyasını (MP3, WAV, OGG, M4A, FLAC) sürükleyip bırak.
3. Mekânı ve konumu seç, ▶ Çal ile dinle, ayarları yap.
4. ⬇ WAV olarak indir.
