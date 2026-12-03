[🇬🇧 English](README.md) | **🇮🇹 Italiano** | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Pronuncia

![Pronuncia: ascolta, ripeti, correggi le parole rosse](docs/screenshot-pronuncia-it.png)

![Demo Pronuncia: ascolta, ripeti, diff parole, stelle — passo passo](docs/demo-pronuncia-it.gif)

Web app, il tuo **correttore di pronuncia locale**: parole difficili e scioglilingua in inglese, spagnolo, francese e tedesco — ascolta il modello, ripeti nel microfono, le parole mancate si accendono in rosso, guadagna stelle. Aggiungi le tue parole in qualsiasi lingua. Tutti i dati restano sul tuo dispositivo. Gira su **Mac, PC, iOS e Android**. ★ BoduareLabs ©.

## Funzioni

- 👄 40 voci pronte (parole difficili + scioglilingua) + le tue parole personali
- 🔊 Modello TTS + ripetizione al microfono con evidenziazione parola per parola e punteggio %, 0–3 stelle
- 📄 Archivio CSV, ricerca full-text, 5 lingue interfaccia
- 🌐 Zero dipendenze, installabile, 100% offline

## Avvio rapido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Pronuncia.git
cd BoduareLabs-NEW-Pronuncia
```

1. Apri `index.html` (oppure `python3 server.py`).
2. Scegli un mazzo, premi Allenati: Ascolta, Ripeti, correggi le parole rosse.
3. Aggiungi le tue parole da + Parola.

## Privacy

Tutto resta sul tuo dispositivo (localStorage). Le parole esempio hanno il significato in italiano.

## Monterey su Mac Pro 2013 (Trashcan): TIPS e WORKAROUND

Pensato per questo Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6-core, 64 GB di RAM, doppia AMD FirePro D500 — con macOS Monterey (12.x)**, l'ultimo macOS ufficiale per questa macchina. Catalina resta supportata: sotto trovi note aggiuntive per Monterey.

- **Browser**: su Monterey usa Chrome o Firefox aggiornati (Safari 16 va bene per le funzioni base; microfono e dettatura funzionano meglio su Chrome). Tutto gira in locale: apri `index.html` oppure `python3 server.py 808X` e vai su http://localhost:808X.
- **Microfono**: concedilo al browser in Impostazioni di Sistema → Privacy e Sicurezza; la dettatura usa la voce integrata del browser.
- **Installabile e offline**: su iPhone/Android Condividi → Aggiungi a Home; su Mac/PC funziona come pagina offline. Nessun account, nessun cloud.
- **WORKAROUND porte**: se la porta è occupata cambiala (`python3 server.py 8085`) o chiudi l'altra app — il Trashcan Pack usa 8081–8098.

## Licenza

**MIT © 2026 BoduareLabs** — testo completo in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
