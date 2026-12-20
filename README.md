# Note Map

Harita üzerinde tıklanan noktaya not bırakma uygulaması. Harita için **Leaflet** ve OpenStreetMap kullanılır (ücretsiz, anahtar gerektirmez).

![Uygulama ekrani](docs/ekran.png)

## Özellikler

- Tarayıcıdan kullanıcının konumunu alma (Geolocation API)
- Haritaya tıklayıp o noktaya not ekleme
- Not türüne göre özel ikonlu marker'lar (ev, iş, park, uçak...)
- Notlar localStorage'da (`mapNotes` anahtarıyla) saklanır, sayfa yenilenince haritada geri gelir

## Kullanılan teknolojiler

- HTML5
- CSS3
- JavaScript (ES Modules)
- Leaflet.js
- OpenStreetMap

## Çalıştırma

Kod `fetch` ve ES Modules kullandığı için dosyayı çift tıklayıp açmak yerine yerel bir sunucuyla açın:

```bash
npx http-server . -p 5500
```

ya da VS Code'da **Live Server** eklentisiyle `index.html`'i açın.

---

Udemig Full Stack & Mobil Uygulama Geliştirme programı kapsamında geliştirilmiştir.
