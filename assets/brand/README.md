# jcapps Brand-Assets für GitHub

Quelldateien für GitHub, werden nicht mit der Website ausgeliefert (`.assetsignore`).

Das Logo ist ein offenes C um ein j: beide Buchstaben und zugleich ein geöffnetes Copyright-Zeichen.
Farben: `#232b31` (Grund), `#e4e6e4` (Zeichen), `#8fbad2` (j-Punkt, auf hellem Grund `#3f7fa3`). Schrift: Newsreader 300.

| Datei | Größe | Wohin |
|---|---|---|
| `avatar-1024.png` | 1024×1024 | [Organisation, Settings, Profile](https://github.com/organizations/jcapps-dev/settings/profile) |
| `social-preview.png` | 1280×640 | je Repo: Settings, Social preview |
| `readme-banner-light.png`, `readme-banner-dark.png` | 1760×480 | je Repo als `.github/assets/banner-light.png` und `banner-dark.png` |

PNGs neu erzeugen: das jeweilige SVG mit Headless-Chrome rendern (Banner mit `--force-device-scale-factor=2`, Schrift kommt aus `../fonts/`).
