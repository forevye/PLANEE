# PLANEE — Oyun Tasarım Belgesi

## Vizyon
PLANEE, kirli beyaz gökyüzü, siyah arazi silüetleri, analog göstergeler ve kırmızı uyarı vurgularıyla tasarlanmış, mobil uyumlu bir 2D arcade uçuş oyunudur. Uçaklar, hangar ve çevre çizimleri Canvas 2D ile üretilir.

## Ana oynanış döngüsü
1. Ana menüden uçuş başlatılır.
2. Oyuncu irtifayı, yatay konumu ve hızı kontrol eder.
3. Kurmaca hava hedefleri arcade pulse efektiyle puan hedeflerine dönüştürülür.
4. Uçuş rotasında beliren Sky Beacon halkaları toplanarak bonus puan ve kredi kazanılır.
5. Çok alçak uçuş veya çarpışma gövde dayanıklılığını azaltır.
6. Her beş hedefte sektör numarası ilerler; uçuş bitince rapor açılır.
7. Kazanılan krediler hangarda motor ve gövde yükseltmelerinde kullanılabilir.

## Uçak filosu
- RAVEN Mk.I — dengeli çok amaçlı uçak.
- WRAITH Mk.II — çevik, hafif ve hızlı model.
- IRONCLAD Mk.III — ağır, geniş kanatlı ve dayanıklı çift motorlu model.
- KESTREL Mk.IV — çift kanatlı klasik keşif uçağı.
- NOMAD Mk.V — çift pervaneli uzun menzil modeli.
- PHANTOM Mk.VI — pervanesiz, egzoz animasyonlu hızlı jet.

Her modelin kendine özgü 2D silüeti, renk paleti, hızı, manevra katsayısı ve gövde dayanıklılığı vardır. Altı modelin tamamı hangardan seçilebilir.

## Uçak animasyonları
- Tekli veya çiftli dönen pervaneler.
- Jet motorunda titreşen egzoz parıltısı.
- Kanat uçlarında yanıp sönen seyir ışıkları.
- Uçuşta hafif gövde salınımı ve yatış.
- Boost sırasında uzayan ışık izi.
- Hangarda iniş takımları, hareketli küçük önizlemeler ve arka planda park etmiş uçak.

## Uçuş kontrolleri
- Dikey kontrol: irtifa değişimi.
- Yatay kontrol: ekran içi konum ve yatış değişimi.
- Pulse: aralıklı arcade ışık izi üretir.
- Boost: kısa süreli hız artışı; enerji zamanla dolar.
- Pause: simülasyonu durdurur.

## Tasarım ilkeleri
- Mobil kullanılabilirlik, küçük ekranlarda okunabilir HUD.
- Büyük dokunma hedefleri ve güvenli alan payları.
- Harici servis veya CDN olmadan çalışabilme.
- Tek dosyalı dağıtım kolaylığı; okunabilir HTML/CSS/JavaScript.
- İlerleme aynı tarayıcı ve origin üzerinde yerel olarak saklanır.
- Aksiyon unsurları soyut, kurmaca arcade efektleri olarak sunulur.

## Sınırlamalar
Bu proje 2D Canvas arcade oyunudur; 3D kokpit, gerçekçi aerodinamik, tarihsel uçak performans verileri, çevrimiçi hesap veya çok oyunculu altyapı içermez.
