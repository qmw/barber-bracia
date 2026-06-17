# Barber Bracia

Przykładowa strona wizytówka dla fikcyjnego klasycznego zakładu fryzjerskiego "Barber Bracia" w Warszawie.
Wchodzi w skład portfolio stronainternetowa.biz.

## Styl

Vintage, męski, surowy i ciepły — klimat klasycznego barber shopu z elementami skóry, drewna i mosiądzu.
Ciemna paleta (grafit, burgund, krem) z mosiężnymi akcentami. Fonty Oswald (display) i Work Sans (body).

## Sekcje

- Nawigacja (fixed, z burger menu na mobile)
- Hero (pełnoekranowy z mocnym zdjęciem i CTA)
- O nas (historia zakładu, zdjęcie, wartości)
- Usługi (4 karty: strzyżenie, broda, golenie, pakiet ojciec+syn)
- Cennik (pełna lista cen)
- Galeria (grid 6 zdjęć)
- Zespół (3 karty barberów)
- Rezerwacja (formularz, godziny otwarcia, mapa OSM)
- Stopka

## Stack

- Astro 5
- Tailwind CSS 4 (przez @tailwindcss/vite)
- Google Fonts: Oswald + Work Sans

## Komendy

```bash
npm install
npm run dev      # serwer deweloperski
npm run build    # build produkcyjny → dist/
npm run preview  # podgląd builda
```

## Hosting

Gotowe do deployu na Vercel (automatyczne wykrycie Astro, build: `astro build`, output: `dist`).
