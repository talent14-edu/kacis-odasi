# Kaçış Odası — AI-LA oyun motoru

Genially tarzı 2D kaçış oyunu. 4 oda; her odada iki nesne, iki yol. Seçilen nesnenin sorusu çözülünce anahtar rakamı gelir. Yanlış cevap o yolu kilitler, diğer nesne denenir. Dört rakam çıkış kapısını açar.

- Tek başına (8 dk süre) ve **Sınıfla Oyna** (süresiz, projeksiyon için büyük yazı) modu
- Veri: `{baslik, dil?, hikaye?, odalar:[[soru,soru] x4]}`, `soru = {s, c[4], d, a}`
- Temalar (`"tema"` alanı):
  - `okul` (varsayılan): 1 kapı/dolap, 2 kitaplık/sandık, 3 bilgisayar/teleskop, 4 kasa/saat
  - `ciftlik`: 1 ahır kapısı/saman, 2 kuyu/kümes, 3 korkuluk/traktör, 4 ocak/kiler; gün batımından şafağa, odaya göre ambiyans ve parçacık (saman, ateşböceği, kıvılcım)
- Yeni tema: `assets/<tema>/` altına 6 görsel, `assets/ses/<tema>/` altına sesler, `TEMALAR` içine bir blok
- AI yalnızca ince HTML üretir: `<script type="application/json" id="oyun">{...}</script><script src="https://talent14-edu.github.io/kacis-odasi/boot.js"></script>`

Görseller: Codex ile üretildi. Sesler: [Mixkit](https://mixkit.co/free-sound-effects/) (Mixkit Sound Effects Free License).
