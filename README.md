# Hilfsfrist-Tool

Webbasiertes Werkzeug für die Feuerwehrbedarfsplanung: Feuerwehrhäuser auf der Karte setzen, Fahrzeit-Isochronen berechnen und den Erreichungsgrad von Standorten einer Freiwilligen Feuerwehr analysieren, getrennt nach Tag und Nacht und unter Berücksichtigung der Funktionsstärke.

**Online nutzen:** https://dezzel13.github.io/hilfsfrist-tool/ (nach Aktivierung von GitHub Pages)

## Funktionen
- Untersuchungsgebiet aus OpenStreetMap (z. B. Samtgemeinde), als GeoJSON oder als Kartenausschnitt
- Standorte mit Ausrückezeit und verfügbaren Funktionen je Tag/Nacht
- Isochronen über Valhalla/FOSSGIS mit OSM-Geschwindigkeiten (Standard, ohne Key), eigenes Routing mit MI-Geschwindigkeiten (40/60 km/h), OpenRouteService (API-Key) oder Kreismethode
- Erreichungsgrad über OSM-Gebäude: Stufe 1, Stufe 2, gesamt, je Standort und je Ortsteil
- Gebäude ohne befahrbare Straße (oder Feldweg, wenn im Routing erlaubt) im Umkreis von 200 m werden grau ausgewiesen und nicht in die Quote eingerechnet (abschaltbar)
- Rot nur auf Siedlungsflächen (OSM-landuse) und als Punkt für nicht erreichte Einzelgebäude, alternativ im ganzen Gebiet
- Schutzziel-Bewertung (Standard): grün = Stufe 1 und 2 inkl. Funktionsstärke erfüllt, gelb = nur Stufe 1, orange = Stufe 1 verfehlt, rot = keine Kräfte in 13 min; daneben Ampel nur nach Zeit; alternativ Isochronen als farbige Zeitstufen (z. B. 4/6/8/10/13/15 min), wahlweise als Eintreffzeit ab Alarmierung oder reine Fahrzeit; Tippen in die Karte zeigt, welcher Standort wann ankommt
- Vorgaben Niedersachsen (MI-Hinweise 2010: 9 Fkt./8 min, 15 Fkt./13 min) und AGBF (10/16), alle Werte änderbar
- Export als HTML-Bericht und PDF (Druckdialog), Szenario speichern/laden als JSON
- Keine Datenbank, kein Server: alles läuft im Browser

- Test-Button: übernimmt die Feuerwehrhäuser der Samtgemeinde Ahlden und deren Grenze

## Quellen
- MI Niedersachsen: Hinweise zur Durchführung der Brandschutzbedarfsplanung in Niedersachsen (2010)
- AGBF-Bund: Qualitätskriterien für die Bedarfsplanung von Feuerwehren in Städten (Fortschreibung 2015)
- Begriffe angelehnt an DIN 14011
- Kartendaten © OpenStreetMap-Mitwirkende

Der räumliche Erreichungsgrad ist eine Planungsabschätzung und ersetzt nicht die Auswertung realer Einsatzdaten.
