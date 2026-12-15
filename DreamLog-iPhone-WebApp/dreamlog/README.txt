DREAMLOG – Installation und Nutzung

DATEIEN
- index.html: App
- manifest.webmanifest: PWA-Metadaten
- sw.js: Offline-Cache
- icons/: App-Symbole

WICHTIG
Für eine echte „Zum Home-Bildschirm“-Web-App-Installation muss die App über HTTPS bereitgestellt werden (oder lokal über localhost getestet werden). Eine HTML-Datei direkt aus Dateien zu öffnen reicht für die vollständige PWA-Installation normalerweise nicht.

EINFACHE VERÖFFENTLICHUNG
1. Lade den kompletten Inhalt dieses Ordners zu einem statischen HTTPS-Host, z. B. GitHub Pages oder Netlify.
2. Öffne die HTTPS-Adresse auf dem iPhone in Safari.
3. Teilen -> Zum Home-Bildschirm -> „Als Web-App öffnen“ aktivieren -> Hinzufügen.

DATENSCHUTZ
Alle Traumdaten werden im localStorage dieses Browsers auf diesem Gerät gespeichert. Es gibt keine Konten, Analyse-Skripte oder Server-Speicherung. Die App synchronisiert nicht automatisch zwischen Geräten. Browserdaten löschen kann Einträge entfernen. Nutze unter Statistik regelmäßig „Exportieren“ und bewahre die JSON-Datei sicher auf.

Die App benötigt keine kostenpflichtige Apple-Developer-Mitgliedschaft und keinen App Store.
