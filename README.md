# humans-and-machines.de

Website für **Freunde der Automatisierung & KI** (nicht eingetragener Verein, Nersingen-Straß).

Statisches HTML/CSS/JS, kein Build, keine Abhängigkeiten, keine Cookies, keine externen Dienste.
Läuft auf jedem Netcup-Webhosting.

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
├── .htaccess             HTTPS-Redirect, 404, Caching
└── README.md
```

## Lokal ansehen

```bash
cd humans-and-machines
python3 -m http.server 4173
# http://127.0.0.1:4173/
```

## Auf Netcup hochladen

1. Im Netcup WCP unter **Hosting → FTP/SFTP** die Zugangsdaten holen.
2. Den **Inhalt** dieses Ordners (nicht den Ordner selbst) ins Web-Root des Hostings
   legen, je nach Produkt `httpdocs/` oder `www/`.
3. SSL im WCP aktivieren (Let's Encrypt) für `humans-and-machines.de` und `www`.
4. Danach prüfen: `https://humans-and-machines.de` und `https://www.humans-and-machines.de`.
5. E-Mail-Postfach `hello@humans-and-machines.de` anlegen — die Seite verlinkt nur
   `mailto:`, es gibt kein Formular.

Mit rsync (Beispiel, Zugangsdaten aus dem WCP):

```bash
rsync -avz --delete \
  --exclude README.md --exclude '.git*' \
  ./ user@ssh.netcup.net:httpdocs/
```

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
- CSS/JS werden mit einer Versionsnummer geladen (`?v=14`). Nach Änderungen an
  `style.css` oder `main.js` die Zahl in allen Seiten erhöhen, sonst zeigen
  wiederkehrende Besucher noch die alte Datei aus dem Browser-Cache.
- Impressum und Datenschutz sind auf `noindex` gesetzt.
