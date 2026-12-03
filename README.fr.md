[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | **🇫🇷 Français** | [🇩🇪 Deutsch](README.de.md)

# ★ Pronuncia

![Pronuncia : écoute, répète, corrige les mots rouges](docs/screenshot-pronuncia-fr.png)

![Démo Pronuncia : écoute, répète, diff mots, étoiles — pas à pas](docs/demo-pronuncia-fr.gif)

Web app, votre **correcteur de prononciation local** : mots piégés et virelangues en anglais, espagnol, français et allemand — écoutez le modèle, répétez au micro, les mots manqués s’allument en rouge, décrochez des étoiles. Ajoutez vos mots dans toute langue. Toutes les données restent sur votre appareil. Fonctionne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctionnalités

- 👄 40 éléments prêts (mots piégés + virelangues) + vos propres mots
- 🔊 Modèle TTS + répétition au micro avec surlignage mot à mot et score %, 0–3 étoiles
- 📄 Archive CSV, recherche plein texte, 5 langues d’interface
- 🌐 Zéro dépendance, installable, 100 % hors ligne

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Pronuncia.git
cd BoduareLabs-NEW-Pronuncia
```

1. Ouvrez `index.html` (ou `python3 server.py`).
2. Choisissez un pack, touchez S’entraîner : Écouter, Répéter, corrigez les mots rouges.
3. Ajoutez vos mots depuis + Mot.

## Confidentialité

Tout reste sur votre appareil (localStorage). Les mots d’exemple portent une glose en italien ; la documentation interne est en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
