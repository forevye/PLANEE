# GitHub'a yükleme ve yayınlama

## Depo köküne yükleme
1. ZIP dosyasını cihazında aç.
2. Açılan paketin içindeki `index.html`, `README.md`, `LICENSE`, `CHANGELOG.md`, `VERSION`, `docs/` ve `assets/` dosyalarını birlikte seç.
3. GitHub deposunu açıp **Add file → Upload files** seç.
4. Bu dosyaları deponun ana dizinine yükle (ek bir proje klasörünün içine koyma).
5. **Commit changes** ile kaydet.

Beklenen yapı:
```text
repository/
  index.html
  README.md
  LICENSE
  CHANGELOG.md
  VERSION
  docs/
  assets/
```

## GitHub Pages
1. Depoda **Settings → Pages** sayfasını aç.
2. Build and deployment bölümünde **Deploy from a branch** seç.
3. Branch olarak `main`, klasör olarak `/ (root)` seç.
4. Save'e bas. Yayınlama tamamlandığında oyunu GitHub Pages adresinden aç.

Bu proje statik HTML'dir; Actions workflow, Node.js veya build komutu gerektirmez.
