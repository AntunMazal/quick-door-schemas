# Stolarija – shema vrata

Web alat za izradu A4 listova **unutarnje stolarije** (pogled, presjek, tlocrt i tablica u podnožju) u stilu projektne dokumentacije. Upišete dimenzije, a crtež i kote se preračunavaju uživo. Gotov list ispisuje se kao PDF izravno iz preglednika.

![Pregled lista](docs/pregled.png)

## Mogućnosti

- Pogled, presjek i tlocrt jednokrilnih zaokretnih vrata crtani proporcionalno prema unesenim mjerama, s kotama.
- Vrste vrata: **puna** i **ostakljena** (razmaci stakla od okvira podesivi).
- Šarke lijevo/desno, otvaranje u tlocrtu prema gore/dolje, dosjed štoka i vrata.
- Mjerilo automatski (najveće koje stane na list) ili ručno 1:20, 1:25, 1:50, 1:100.
- Zaglavlje i podnožje uređuju se klikom izravno na tablicu na listu. Objekt, adresa, naslov, datum i format lista vrijede za sve listove.
- Više pozicija u jednom projektu. „+ Nova pozicija” kopira trenutnu poziciju s cijelom tablicom.
- Spremanje projekta u `.json` datoteku i naknadno učitavanje i izmjena.
- Ispis jedna pozicija po A4 stranici ("Ispiši / spremi kao PDF").

## Korištenje

1. Otvorite `index.html` u pregledniku (dvoklik radi i bez poslužitelja) ili objavljenu adresu.
2. U bočnoj ploči odaberite poziciju i upišite dimenzije.
3. Tablicu na listu popunjavate klikom na polje i tipkanjem.
4. **Spremi u datoteku** za pohranu projekta, **Učitaj** za nastavak rada. Primjer: [`primjeri/primjer-projekt.json`](primjeri/primjer-projekt.json).
5. **Ispiši / spremi kao PDF**: u dijalogu odaberite „Spremi kao PDF”, papir A4, margine „Nema” i isključite „Zaglavlja i podnožja”.

Podaci se usput spremaju i u lokalnu memoriju preglednika (`localStorage`). To vrijedi samo za to računalo i preglednik, pa za sigurnost i prijenos koristite datoteku projekta.

## Objava na Cloudflare Pages (preko GitHuba)

Alat je jedna statična datoteka, bez izgradnje i ovisnosti.

1. Postavite repozitorij na GitHub.
2. Cloudflare → Workers & Pages → Create → Pages → Connect to Git → odaberite repozitorij.
3. **Build command:** ostavite prazno. **Build output directory:** `/` (korijen).
4. Deploy. Svaki sljedeći `git push` automatski objavljuje novu verziju.

Isto vrijedi za GitHub Pages (Settings → Pages → grana `main`, mapa `/ (root)`) ili bilo koji statični hosting.

## Struktura

```
index.html                    cijela aplikacija (HTML + CSS + JS)
primjeri/primjer-projekt.json primjer projekta s tri pozicije
docs/pregled.png              snimka lista
```

## Napomene

- Crtež je shematski i služi za naručivanje i ponudu. Ne zamjenjuje radionički nacrt ovjeren od projektanta.
- Geometrija je preuzeta iz vektorskog PDF predloška (mjere u milimetrima na A4). Dodavanje novih vrsta vrata (dvokrilna, klizna) ide u funkciju `sheet()` u `index.html`.
- Datoteka projekta ima polje `v` (verzija formata), a nepoznata polja se pri učitavanju dopunjuju zadanim vrijednostima.

## Licenca

MIT, vidi [LICENSE](LICENSE).
