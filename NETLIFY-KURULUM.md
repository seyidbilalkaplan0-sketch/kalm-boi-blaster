# KALM BOI BLASTER — Netlify PWA Kurulum

## 1. Dosya yapısı (Netlify'e yükleyeceğin klasör)

```
/
├── index.html          ← senin "kalm boi blaster v3.html" dosyanı bununla yeniden adlandır
├── manifest.json
├── sw.js
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

## 2. Adımlar

1. `kalm boi blaster v3.html` dosyasını **index.html** olarak yeniden adlandır.
2. Bu klasördeki `manifest.json` ve `sw.js` dosyalarını aynı yere kopyala.
3. `icons/` klasörünü oluştur ve içine 192x192 + 512x512 PNG ikon koy.
4. `index.html` dosyasını bir editörde aç:
   - `HEAD-EKLE.txt` içindeki `<link>` ve `<meta>` satırlarını `<head>` içine ekle.
   - Service Worker kayıt scriptini `</body>` öncesine ekle.
5. Tüm klasörü Netlify'e sürükle-bırak veya Git ile bağla.

## 3. Netlify ayarları (gerekirse)

- **Publish directory**: kök klasör (boş bırak veya `/`)
- HTTPS otomatik gelir (PWA için zorunlu).
- Ekstra `_headers` veya `_redirects` gerekmez.

## 4. Test

- Telefonda siteyi Chrome/Safari ile aç → "Ana ekrana ekle" / "Install app" çıkar.
- Offline denemek için: Developer Tools → Application → Service Workers → Offline işaretle.

## 5. İkon yoksa geçici çözüm

İkonları henüz koymadıysan `manifest.json` içindeki icons dizisini şimdilik silebilir veya basit bir PNG koyabilirsin. PWA yine çalışır, sadece "Ana ekrana ekle" ikonu varsayılan olur.

## 6. İsteğe bağlı: Netlify Headers (cache)

Kök klasöre `_headers` dosyası ekleyebilirsin:

```
/sw.js
  Cache-Control: no-cache

/manifest.json
  Cache-Control: no-cache
```

Bu sayede service worker güncellemeleri daha hızlı alınır.
