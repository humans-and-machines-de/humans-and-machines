# humans-and-machines.de

Website für **Freunde der Automatisierung & KI** (nicht eingetragener Verein, Nersingen-Straß).

Statisches HTML/CSS/JS, kein Build, keine Abhängigkeiten, keine Cookies, keine externen Dienste.
Wird über GitHub Pages ausgeliefert.

## Struktur

```
.
├── index.html            Startseite (Deutsch)
├── impressum.html        Impressum (§ 5 DDG)
├── datenschutz.html      Datenschutzerklärung
├── 404.html              Fehlerseite
├── en/
│   ├── index.html        Startseite (Englisch)
│   ├── imprint.html      Imprint (Übersetzung)
│   └── privacy.html      Privacy (Übersetzung)
├── assets/
│   ├── css/style.css
│   ├── js/main.js
│   ├── fonts/            Space Grotesk + IBM Plex Mono (OFL, lokal gehostet)
│   └── img/              favicon.svg, og.png (1200×630)
├── robots.txt
├── sitemap.xml
├── CNAME                 Custom Domain für GitHub Pages
└── README.md
```

## Lokal ansehen

```bash
cd humans-and-machines
python3 -m http.server 4173
# http://127.0.0.1:4173/
```

## Deployment (GitHub Pages)

Die Seite wird über GitHub Pages ausgeliefert. Ein Push auf `main` genügt.

**Einmalige Einrichtung**

1. Repository öffentlich schalten (Pages ist bei privaten Repos kostenpflichtig).
2. Settings → Pages: Source `Deploy from a branch`, Branch `main`, Ordner `/ (root)`.
3. Bei Netcup diese DNS-Records setzen:

   ```
   A     @    185.199.108.153
   A     @    185.199.109.153
   A     @    185.199.110.153
   A     @    185.199.111.153
   AAAA  @    2606:50c0:8000::153
   AAAA  @    2606:50c0:8001::153
   AAAA  @    2606:50c0:8002::153
   AAAA  @    2606:50c0:8003::153
   CNAME www  <account>.github.io
   ```

4. In den Pages-Einstellungen `humans-and-machines.de` als Custom Domain eintragen
   (die Datei `CNAME` im Root hält sie fest) und „Enforce HTTPS" aktivieren.

**Wichtig:** `.htaccess` wird von GitHub Pages nicht ausgewertet. HTTPS-Redirect,
404-Seite und TLS übernimmt Pages selbst; ein `Referrer-Policy`-Header ist deshalb
als Meta-Tag in jeder Seite gesetzt. Eigene Cache- oder Security-Header sind nicht
möglich — dafür bräuchte es einen anderen Hoster.

Die E-Mail (MX) bleibt bei Netcup und ist vom Hosting unabhängig.

## Wie Inhalte gepflegt werden

Jede Seite ist reines HTML. Texte stehen direkt im Markup, es gibt keine Templates
und keine Datenbank. Für neue Experimente einen `<li>`-Block in `index.html`
(und `en/index.html`) kopieren.

Farben, Typografie und Abstände liegen als Tokens oben in `assets/css/style.css`.

## Technische Hinweise

- Schriften sind selbst gehostet (ca. 68 KB gesamt), damit keine Daten an Google gehen.
- Der Punkt im Diagramm läuft dauerhaft von Mensch zu Maschine und zurück
  (CSS-Animation über `transform`, damit es flüssig bleibt). Bei
  `prefers-reduced-motion` bleibt er aus.
- `robots.txt` und `sitemap.xml` gehen von der Domain `humans-and-machines.de` aus.
- `CNAME` im Root ist die Custom Domain für GitHub Pages — nicht löschen.
- CSS/JS werden mit einer Versionsnummer geladen (`?v=14`). Nach Änderungen an
  `style.css` oder `main.js` die Zahl in allen Seiten erhöhen, sonst zeigen
  wiederkehrende Besucher noch die alte Datei aus dem Browser-Cache.
- Impressum und Datenschutz sind auf `noindex` gesetzt.
