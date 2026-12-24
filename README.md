# Zoon Inredningar – hemsida

Statisk hemsida. Kräver Node.js för utveckling.

```bash
npm install
npm run dev
```

`npm run build` skapar mappen `dist/`, som laddas upp till webbhotellet.

- `index.html` – allt innehåll (texter, öppettider, kontakt, illustrationer)
- `style.css` – färger och layout
- `fonts/` – typsnittet Familjen Grotesk (SIL Open Font License)

Telefon, e-post, adress och öppettider står både i avsnittet `#besok` och i JSON-LD-blocket i `<head>`. Ändra på båda ställena.
