# CineGo – Film ve Dizi Keşif PWA

Web Tabanlı Mobil Programlama dersi laboratuvar föyüne göre hazırlandı.

## Çalıştırma
1. Klasörü VS Code ile aç.
2. `index.html` dosyasını **Live Server** ile aç ya da terminalde:
   ```
   python -m http.server 8000
   ```
   sonra tarayıcıda `http://localhost:8000` adresine git.
3. Dosyaya çift tıklayarak (file://) açma; Service Worker çalışmaz.
4. İlk açılışı internete bağlıyken yap.

## Klasör yapısı
```
CineGo/
├── index.html
├── style.css
├── app.js
├── manifest.webmanifest
├── sw.js
├── vendor/bootstrap.min.css
└── icons/icon-192.png, icon-512.png
```

## Veri kaynakları
- Diziler: TVMaze API – `https://api.tvmaze.com/shows?page=0`
- Filmler: Studio Ghibli API – `https://ghibliapi.vercel.app/films`

İki API de anahtarsızdır. Film ve dizi afişleri API yanıtındaki görsel adreslerinden gelir.
`index.html`, `app.js`, `sw.js` ve `manifest.webmanifest` föydeki kodla aynıdır.
Sadece `style.css` daha sade bir tasarım için değiştirildi (keskin köşeler, düz renkler).

## Teslim paragrafı
Favori listesini **LocalStorage**'da sakladım, çünkü kullanıcıya ait küçük bir listedir ve tarayıcı
kapatılınca da kalması gerekir. LocalStorage yalnızca metin tuttuğu için diziyi `JSON.stringify` ile
yazıp `JSON.parse` ile okudum. Uygulama kabuğunu (HTML, CSS, JS, ikonlar), API yanıtlarını ve afişleri
ise **Cache API**'de sakladım, çünkü bunlar ağ yanıtlarıdır ve Service Worker internet yokken bunları
önbellekten döndürerek uygulamanın çevrimdışı açılmasını sağlar.

## Mini test cevapları
1. Uygulama adı, simge ve açılış ayarlarını tanımlar
2. Network-first
3. LocalStorage
4. textContent
