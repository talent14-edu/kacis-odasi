# Kaçış Odası — AI-LA oyun motoru

Genially tarzı 2D kaçış oyunu. 4 oda; her odada iki nesne, iki yol. Seçilen nesnenin sorusu çözülünce anahtar rakamı gelir. Yanlış cevap o yolu kilitler, diğer nesne denenir. Dört rakam çıkış kapısını açar.

- Tek başına (8 dk süre) ve **Sınıfla Oyna** (süresiz, projeksiyon için büyük yazı) modu
- Veri: `{baslik, dil?, hikaye?, odalar:[[soru,soru] x4]}`, `soru = {s, c[4], d, a}`
- Temalar (`"tema"` alanı):
  - `okul` (varsayılan): 1 kapı/dolap, 2 kitaplık/sandık, 3 bilgisayar/teleskop, 4 kasa/saat
  - `ciftlik`: 1 ahır kapısı/saman, 2 kuyu/kümes, 3 korkuluk/traktör, 4 ocak/kiler; gün batımından şafağa, odaya göre ambiyans ve parçacık (saman, ateşböceği, kıvılcım)
  - `uzay`: tam ekran (`tamEkran:true`, yanlarda boşluk yok); 1 kontrol paneli/robot, 2 sera/cryo dolabı, 3 giysi dolabı/keşif aracı, 4 reaktör/ana bilgisayar, kaçış kapsülü; yıldız, su damlası ve enerji parçacıkları. Görseller üst/alt %20 kırpılacak şekilde çizildi
  - `mutfak`: tam ekran; 1 buzdolabı/fırın, 2 baharat rafı/un çuvalları, 3 pasta/kurabiye kavanozu, 4 servis arabası/vitrinli dolap, arka kapı → bahçede kahvaltı; buhar ve un tozu parçacıkları
  - `fener` (Fırtınalı Fener): tam ekran + hava efektleri; 1 kayık/gemici sandığı, 2 şömine/harita masası, 3 dürbün/can simidi dolabı, 4 dev mercek/telsiz, fener lambası → gökkuşağı
  - `gece` (Okulda Bir Gece): tam ekran + yağmur/şimşek ve ışık efektleri; 1 sınıf (öğretmen masası/sınıf dolabı), 2 fen laboratuvarı (renkli şişeler/yanardağ maketi), 3 kütüphane (yüksek raf/okuma köşesi), 4 müzik odası (piyano/davul), ana kapı → gökkuşağı altında okul. Mevcut `okul` teması (varsayılan) değişmedi.
- Efekt sistemi: tema bloğunda `efekt:[{fx:["yagmur","ruzgar","simsek"], pencere:{x,y,w,h}, gok:{x,y,w,h}, isik:[{x,y,r,c,tip:"alev"|"parilti"|"huzme"}]}]` oda başına; `efektCikis`, `efektKurtulus`, `gok:[gök gürültüsü sesleri]`. Konumlar görselde % olarak
- Yeni tema: `assets/<tema>/` altına 6 görsel, `assets/ses/<tema>/` altına sesler, `TEMALAR` içine bir blok
- Tam ekran tema: görselleri önemli nesneler %22-78 yükseklik bandında kalacak şekilde üret; motor sahneyi "cover" olarak yerleştirir, yanlardan en çok ~%5 kırpar
- AI yalnızca ince HTML üretir: `<script type="application/json" id="oyun">{...}</script><script src="https://talent14-edu.github.io/kacis-odasi/boot.js"></script>`

Görseller: Codex ile üretildi. Sesler: [Mixkit](https://mixkit.co/free-sound-effects/) (Mixkit Sound Effects Free License).
