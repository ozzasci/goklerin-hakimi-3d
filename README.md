# River Raid: Göklerin Hakimi 3D (PWA)

Mobil uyumlu, telefona kurulabilir (PWA) ve çevrimdışı çalışabilen 3D retro hava harekatı oyunu.

## Dosya Yapısı (Tümü Ana Dizinde)
- `index.html` — Ana oyun dosyası
- `manifest.json` — PWA kurulum manifesti
- `sw.js` — Çevrimdışı önbellekleme (Service Worker)
- `icon-192.png` — Android / PWA 192x192 ikon
- `icon-512.png` — Android / PWA 512x512 ikon
- `apple-touch-icon.png` — iOS Ana Ekran 180x180 ikon
- `favicon.svg` — Tarayıcı simgesi

## GitHub Pages ile Yayınlama
1. GitHub'da yeni bir public repository oluşturun.
2. ZIP içindeki tüm dosyaları doğrudan ana dizine (root) yükleyin.
3. **Settings > Pages > Build and deployment** kısmından **Branch: main / (root)** seçip kaydedin.
4. Oluşan `https://kullanici.github.io/repo-adi/` adresini telefonunuzdan açın.

## Telefona Kurulum
- **Android (Chrome/Edge):** Üst çubuktaki **📲 KUR** butonuna veya tarayıcı menüsünden **Uygulamayı Yükle** seçeneğine dokunun.
- **iPhone / iPad (Safari):** Alt menüdeki **Paylaş** butonuna basıp **Ana Ekrana Ekle** seçeneğini seçin.
