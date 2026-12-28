# Abschaltung von nak-sued.stream

## Ziel

Den Dienst zum 28.12.2026 kontrolliert beenden. Alte Links zeigen einen Hinweis, Daten und
Konten werden aufgeräumt. Die Ankündigung ist bereits erfolgt.

Nicht-Ziele: Nachfolgedienst, Weiterleitung einzelner Gemeinde-Links.

## Ansätze

- **Abschaltung in einem Schritt:** wenig Aufwand, aber alte Links brechen und installierte
  Apps zeigen weiter den alten Stand.
- **Statische Hinweisseite, Domain ein Jahr behalten (gewählt):** kaum laufender Aufwand,
  alte Links bleiben verständlich, niemand übernimmt die Domain, solange sie kursiert.

## Ablauf

| Wann | Was |
|---|---|
| bis 28.12.2026 | Hinweisseite bauen; bei Bedarf Daten aus Airtable exportieren |
| 28.12.2026 | Branch in `main` übernehmen (Veröffentlichung), danach den Airtable-Token widerrufen |
| bis Anfang Januar 2027 | Airtable-Daten, EmailJS, Google Analytics und eigene Statistik löschen |
| bis Anfang Januar 2027 | In Vercel Umgebungsvariablen und alte Deployments löschen |
| bis Anfang Januar 2027 | Offene Pull Requests und Dependabot-Branches schließen (`archive/live-2026-12` bleibt), Repository archivieren |
| 31.12.2027 | Vercel-Projekt, Mailadresse und Domain kündigen; Ko-fi-Verweis prüfen |

## Hinweisseite

- Eine `index.html` ohne Skripte, Tracking und externe Ressourcen, mit Impressum und Datenschutz.
- `vercel.json` leitet alle Pfade auf diese Seite.
- `public/sw.js` entfernt den Service Worker der früheren App. Er muss bis zur Kündigung
  der Domain bestehen bleiben.
