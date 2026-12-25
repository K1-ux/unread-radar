# UNREAD/RADAR — Projekt-Dokumentation

> **Stand:** 25.12.2026 · Autor: K1 (Kurt Adelwöhrer) · Status: Demo online, stabil

## Live & Repo

| | |
|---|---|
| **Live-Demo** | https://k1-ux.github.io/unread-radar/ |
| **Repository** | https://github.com/K1-ux/unread-radar |
| **Datei** | `index.html` (eine einzige, self-contained Datei, ~26 KB) |
| **Publishing** | GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `(root)` |
| **Offline-Fähig** | Ja — die Datei funktioniert ohne Server, externe Links öffnen im Browser |

## Was die Demo ist

Interaktives Konzept-Kuratrium: **10 deutschsprachige Literaturplattformen**, gerankt nach 5 redaktionellen Kriterien (Relevanz, Kritikqualität, Aktualität, Zugänglichkeit, Nutzwert). Keine Nutzersterne, keine Sponsorings — die Scores sind als redaktionelle Einschätzung gekennzeichnet (siehe „THE FINE PRINT" auf der Seite).

**Funktionen:** Suche, Sortierung (Empfehlung / Score / A–Z), Filter (Kritik / Leseproben / Community / Kostenlos), Dossier-Modal pro Plattform, Head-to-Head-Vergleich bis 3 Anbieter, Kontakt-CTA im Footer.

## Eingebaute Inhalte (über das Original hinaus)

1. **„SO ENTSTEHT DER SCORE"** — 5 Kriterien als Karten am Ende der Shortlist (ohne erfundene Prozentgewichte)
2. **Beispiel-Literaturbrief** in der Vision-Sektion — an Saša Stanišić „Herkunft" (Buchpreis 2019), klar als koloriertes, nicht zitierfähiges Beispiel gelabelt
3. **„Was der Radar NICHT ist"** — kein Buchshop, keine KI-Zusammenfassungen, kein Stern-Ranking, keine Sponsoring
4. **Statistikzeile** — „10 Plattformen · 5 Kriterien · 0 gesponserte Plätze · 1 Ziel"
5. **Kontakt-CTA** — Footer-Button „PROJEKT ANFRAGEN" → `mailto:k1.onlinet@gmail.com`

## Technische Details (für Weiterarbeit)

**Header (fixiert):** `position:fixed` + inneres `.topwrap`-Raster (max. 1420px, 5% Rand). Bewusst `fixed` statt `sticky`, weil der Header-Parent `.wrap` beim Hero endet — Sticky würde dort abreißen. `z-index:10` (Modal liegt mit `z-index:20` darüber).

**Home-Button:** Logo ist `<a href="#top">`; `id="top"` hängt am `<body>` (fixierte Elemente sind als Anker unzuverlässig). JS-Handler scrollt smooth nach oben und räumt die URL auf:
```js
window.scrollTo({top:0, behavior:…}); history.replaceState(null,'',location.pathname+location.search)
```

**Persistenz (localStorage):** Filter und Vergleichs-Auswahl überleben Reloads. Keys: `unread-radar-filter`, `unread-radar-selected`. Unbekannte Werte werden verworfen, max. 3 im Vergleich.

**Sicherheit:** Alle Datenfelder durch `escape()` (XSS-Schutz); URLs nur bei `https://` via `safeUrl()` in `href`.

**Meta/Basis:** Meta-Description, Open-Graph-Tags, Inline-SVG-Favicon (Data-URI, kein Extra-File).

**Daten:** Plattform-Datensätze als JS-Array im `<script>`-Block (Rank 1–10, mit `rank, name, score, tag, desc, kritik, probe, price, rating, url, groups, pros, limits`). Recherchebasis: 25.12.2026.

## Verlauf / Fixes

| Datum | Schritt |
|---|---|
| 25.12. | Original-HTML analysiert, Meta-Tags + Favicon ergänzt |
| 25.12. | Robustheit: `safeUrl()`, Modal-Fokus-Falle + Fokus-Rückgabe, localStorage-Persist |
| 25.12. | Inhalte 1–4 eingebaut, GitHub Pages aktiviert, Demo live |
| 25.12. | Kontakt-CTA + Vergleichs-Text geschärft |
| 25.12. | Header fixiert + Logo-Home-Button (Fix: fehlendes `.wrap` im Hero wiederhergestellt, `id="top"` an `<body>` verlagert) |
| 25.12. | URL-Hash wird beim Home-Klick entfernt |

Alle Änderungen gespiegelt in der lokalen Kopie `~/workspace/unread-radar-demo.html` (Sandbox — nicht dauerhaft; die verbindliche Datei liegt im Repo).

## Offene Punkte

- [ ] **GitHub-Token widerrufen** (der Fine-grained-Token „UNREAD-RADAR Genspark" steht im Klartext im Chat-Verlauf): Settings → Developer settings → Fine-grained tokens → Revoke
- [ ] Browser-Test mobil (Header-Höhe 80px, Smooth-Scroll auf Touch)

## Nächste Ausbaustufen (bei Bedarf)

1. **L2-Daten-Workflow:** `data.js` auslagern + Update per CSV → Skript → Commit (~1 Tag Setup)
2. **Deep-Links:** Dossier per `?p=plattformname` direkt aufrufbar machen
3. **Custom Domain:** Subdomain per CNAME auf `k1-ux.github.io` — Free-Plan tauglich, Repo ist public
4. **L3-Pipeline** (Feeds → LLM-Klassifikation → wöchentlicher Auto-Commit): erst nach echtem Nutzer-Feedback
