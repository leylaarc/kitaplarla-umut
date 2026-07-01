# Kitaplarla Umut

Türkiye'deki dezavantajlı okullara ve çocuklara kitap ulaştıran okuryazarlık girişimi için web sitesi.

## Çalıştırma

Bilingual static site (English default, Turkish toggle) — no build step required.

```bash
# Python ile yerel sunucu
python3 -m http.server 8080

# veya Node.js ile
npx serve .
```

Ardından tarayıcıda [http://localhost:8080](http://localhost:8080) adresini açın.

## Yapı

- `index.html` — Ana sayfa (tüm bölümler)
- `styles.css` — Stil ve responsive tasarım
- `script.js` — Mobil menü, form ve animasyonlar

## Özelleştirme

- **İstatistikler** — Hero bölümündeki rakamları güncelleyin
- **İletişim** — E-posta ve sosyal medya linklerini değiştirin
- **Form** — Gerçek gönderim için Formspree, Netlify Forms veya benzeri bir servis ekleyin

## Dağıtım

GitHub Pages, Netlify veya Vercel ile ücretsiz yayınlanabilir.
