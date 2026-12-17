# Bayazit Signal-Kompass

Läuft unter **signal.kompassapps.de**.

Signal-Ring (Funding, Open Interest, Liquidationen, Orderbuch, Momentum), SK-Setups, Papier-Depot und Rechner.
Nur Anzeige und Spielgeld – die Seite hat keinen Zugang zu einer Börse und führt keine Orders aus.

- `index.html` – die Seite (Kompass Dark, alle Texte deutsch)
- `kern.js` – Rechenkern: SK-Struktur (wie gz-core.js / Wellen Indikator), Ring, Papier-Depot, Rechner
- `sw.js`, `manifest.webmanifest`, `icons/` – damit sich die Seite als App installieren lässt

Daten kommen direkt im Browser von OKX und Binance (öffentliche Schnittstellen, kein Schlüssel nötig).
