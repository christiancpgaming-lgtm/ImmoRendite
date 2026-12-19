# ImmoRendite
Kostenloser, lokal ausführbarer Immobilienrendite-Rechner für deutsche Eigentumswohnungen. Keine Registrierung, keine externen Bibliotheken, keine Datenübertragung.

## Start
`index.html` im Browser öffnen. Für GitHub Pages die Dateien im öffentlichen Repository ablegen und unter Settings → Pages den Hauptbranch als Quelle auswählen.

## Berechnung
Bruttorendite = Jahreskaltmiete / Kaufpreis. Nettorendite = Jahresüberschuss vor Finanzierung und Steuern / Gesamtinvestition. Überschuss berücksichtigt Mietausfall, nicht umlagefähiges Hausgeld und private Rücklage. Kreditrate = Darlehen × (Sollzins + anfängliche Tilgung) / 12. Verglichen werden 0 und 10 % Eigenkapital auf den Kaufpreis, jeweils mit 1,5 und 2 % Tilgung. Nebenkosten werden separat aus Eigenmitteln bezahlt. Break-even hält Miete und laufende Kosten konstant.

## Grenzen
Keine Steuerberechnung, keine Anschlussfinanzierung, keine Marktwertschätzung. Vorgabewerte sind illustrative Annahmen, keine aktuellen Angebote. Keine Anlageberatung.

## Tests
`node test.js` (Node.js optional, nur für Tests).

Beiträge und Fehlerberichte sind willkommen. Lizenz: MIT.
