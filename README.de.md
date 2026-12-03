[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | **🇩🇪 Deutsch**

# ★ Pronuncia

![Pronuncia: anhören, nachsprechen, rote Wörter fixen](docs/screenshot-pronuncia-de.png)

![Pronuncia-Demo: anhören, nachsprechen, Wort-Diff, Sterne — Schritt für Schritt](docs/demo-pronuncia-de.gif)

Web-App, dein **lokaler Aussprache-Trainer**: schwere Wörter und Zungenbrecher in Englisch, Spanisch, Französisch und Deutsch — Vorbild anhören, ins Mikro nachsprechen, verfehlte Wörter leuchten rot, Sterne verdienen. Füge eigene Wörter in jeder Sprache hinzu. Alle Daten bleiben auf deinem Gerät. Läuft auf **Mac, PC, iOS und Android**. ★ BoduareLabs ©.

## Funktionen

- 👄 40 fertige Einträge (schwere Wörter + Zungenbrecher) + eigene Wörter
- 🔊 TTS-Vorbild + Nachsprechen mit Wort-für-Wort-Markierung und %-Punkten, 0–3 Sterne
- 📄 CSV-Archiv, Volltextsuche, 5 UI-Sprachen
- 🌐 Keine Abhängigkeiten, installierbar, 100 % offline

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Pronuncia.git
cd BoduareLabs-NEW-Pronuncia
```

1. Öffne `index.html` (oder `python3 server.py`).
2. Wähle einen Stapel, tippe auf Üben: Anhören, Nachsprechen, rote Wörter fixen.
3. Füge eigene Wörter über + Wort hinzu.

## Datenschutz

Alles bleibt auf deinem Gerät (localStorage). Beispielwörter tragen eine italienische Glosse; die interne Dokumentation ist auf Italienisch.

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Gedacht für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern-Xeon, 64 GB RAM, doppelte AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für dieses Gerät. Catalina wird weiterhin unterstützt: unten zusätzliche Hinweise für Monterey.

- **Browser**: Auf Monterey aktuelles Chrome oder Firefox (Safari 16 reicht für Basics; Mikro und Diktat laufen auf Chrome am besten). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: Im Browser in Systemeinstellungen → Datenschutz & Sicherheit erlauben; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: Auf iPhone/Android Teilen → Zum Home-Bildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: Falls der Port belegt ist, ändern (`python3 server.py 8085`) oder die andere App schließen — der Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — vollständiger Text in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
