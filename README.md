# Leonida Companion (inoffizieller GTA VI Begleiter) – PWA

Statische PWA, kein Build-Schritt nötig.

## Lokal testen
    npx serve gta6-companion
(Service Worker braucht http://localhost oder HTTPS.)

## Deployment Cloudflare Pages
    npx wrangler pages deploy gta6-companion --project-name leonida-companion

## Dateien
- index.html – App (UI + Logik)
- data.js – komplette Datenbank inkl. Quellen je Eintrag
- sw.js – Offline-Cache; bei Datenupdate VERSION erhöhen
- manifest.webmanifest, icon.svg, icon-192.png, icon-512.png

## Daten pflegen
Missables: `dl` = Missions-ID, `kind` = vor | waehrend | nach | frei.
`conf`: 2 = mehrere Quellen, 1 = eine Quelle, 0 = Quellen uneinig.
