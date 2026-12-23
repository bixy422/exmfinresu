# Siber Akademi – Final Hazırlık

Siber güvenlik YL dersleri (TSBG 621–625) için çevrimdışı çalışan sınav hazırlık uygulaması.
GitHub Pages ile yayınlanır; telefonda "Ana Ekrana Ekle" yapıldıktan sonra internetsiz çalışır.

Dosyalar:
- `index.html`: uygulamanın tamamı (sorular ve konu kartları dahil)
- `sw.js`: çevrimdışı önbellek (service worker)
- `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png`: ana ekran simgesi ve uygulama bilgileri

Güncelleme: `index.html` değiştiğinde `sw.js` içindeki `CACHE` adını artır (v1 → v2).
