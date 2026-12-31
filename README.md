# Mein Alltag

Eine einfache lokale PWA für Arbeitsstunden, Spesen und Einkaufszettel.

## Funktionen
- Mehrere Arbeitgeber mit getrennten Kalendern und Daten
- Eigenes, automatisch gespeichertes Notizfeld pro Arbeitgeber (z. B. Kontakte, Telefonnummern oder Zugangshinweise)
- Monatskalender mit zwei Arbeitsblöcken pro Tag
- Beliebig viele Spesenpositionen pro Tag (Bezeichnung und CHF-Betrag)
- Monats- und Jahresübersicht für Stunden und Spesen
- Monats- und Jahresauswertung über Drucken / Als PDF speichern
- Einkaufszettel mit abhaken, später ergänzen und Teilen
- JSON-Sicherung und Wiederherstellung
- Lokale Speicherung, kein Konto und kein eigener Server

## Installation / Veröffentlichung
Die Dateien können als statische Website auf GitHub Pages veröffentlicht werden. Repository-Dateien enthalten nur Programmdateien; persönliche Daten bleiben im lokalen Browserspeicher.

- iPhone/iPad: URL in Safari öffnen → Teilen → Zum Home-Bildschirm
- Android: URL in Chrome öffnen → Installieren / Zum Startbildschirm
- PC: im Browser öffnen; je nach Browser als App installieren

Die erste Installation und Updates benötigen Internet. Nach dem Laden funktioniert die App offline (Service Worker auf HTTPS). Daten werden nicht zwischen Geräten synchronisiert. Bitte regelmässig über «Daten sichern / wiederherstellen» eine Sicherungsdatei herunterladen.

## PDF
Die Auswertungen öffnen eine druckoptimierte Seite. Im Druckdialog «Als PDF sichern» wählen oder direkt einen Drucker auswählen. Auf Mobilgeräten kann die Datei anschliessend über die Teilen-Funktion des Betriebssystems weitergegeben werden.
