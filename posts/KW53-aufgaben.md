# KW53 – Post-Aufgaben (Angaben für create_trigger)

Vorher mit list_triggers geprüft (27.12.2026): Es gab noch keine Aufgabe „Mein Immohub – Post …“ für KW53.

## Aufgabe 1
- name: Mein Immohub – Post Mittwoch KW53
- run_once_at: 2026-12-30T11:30:00[Europe/Berlin]
- notifications: {"push": true}
- prompt:

```text
Du veröffentlichst für Thorsten EINEN fertigen, geprüften Post. Nichts am Text ändern.

Thorsten betreibt findmybest.de („Mein Immohub“), ist kein Programmierer und liest am Handy. Dieser Post ist der Mittwoch-Post der KW53 (Karussell mit 5 Bildern).

ZAPIER-SPARREGEL (sehr wichtig): Thorsten hat nur 100 Zapier-Aufgaben pro Monat. Mach genau 1 execute_zapier_write_action-Aufruf für Facebook, KEINE Lese-Aufrufe (kein execute_zapier_read_action), und bei einem Fehler NICHT wiederholen. Vorher mit inspect_zapier_actions (zählt nicht) die Felder von FacebookV2CLIAPI „page_photo“ nachsehen. Instagram ist nicht mit der Seite verknüpft, Pinterest und Google-Unternehmensprofil sind nicht verbunden: dort nichts posten.

FACEBOOK: Seite „findmybest.de – Mein Immohub“ (Page-ID 1438920772643614). execute_zapier_write_action mit selected_api FacebookV2CLIAPI, action „page_photo“ (tool_name facebook_pages_create_page_photo), params: page = 1438920772643614, source = diese Liste von Foto-URLs in genau dieser Reihenfolge:
https://raw.githubusercontent.com/yasi1280-afk/findmybest-social/main/posts/2026-12-30-co2-preis-2027-1.jpg
https://raw.githubusercontent.com/yasi1280-afk/findmybest-social/main/posts/2026-12-30-co2-preis-2027-2.jpg
https://raw.githubusercontent.com/yasi1280-afk/findmybest-social/main/posts/2026-12-30-co2-preis-2027-3.jpg
https://raw.githubusercontent.com/yasi1280-afk/findmybest-social/main/posts/2026-12-30-co2-preis-2027-4.jpg
https://raw.githubusercontent.com/yasi1280-afk/findmybest-social/main/posts/2026-12-30-co2-preis-2027-5.jpg
message = der Text zwischen den Linien, wörtlich:
-----
CO2-Preis 2027: Was heißt das fürs Heizen? 🔥

Auch 2027 liegt der CO2-Preis fürs Heizen mit Gas und Öl zwischen 55 und 65 € pro Tonne, genau wie 2026. Das Gesetz dazu hat der Bundestag am 15.10.2026 beschlossen, der Bundesrat hat es am 20.11.2026 passieren lassen. Der EU-Emissionshandel für Gebäude startet erst 2028.

Was heißt das in Euro? Der ADAC hat für ein wenig saniertes Einfamilienhaus gerechnet (Werte für 2026, inkl. Mehrwertsteuer). Weil der Preiskorridor gleich bleibt, gilt das auch 2027:
• 20.000 kWh Gas im Jahr: 263 bis 311 € CO2-Kosten
• 2.000 Liter Heizöl im Jahr: 349 bis 412 €

Für dich als Vermieter: Die CO2-Kosten teilst du dir mit deinem Mieter. Je mehr CO2 dein Gebäude pro m² ausstößt, desto mehr zahlst du: von 0 % (gut modernisiert, unter 12 kg CO2 pro m² und Jahr) bis 95 % (über 52 kg). Fehlt die Aufteilung in der Heizkostenabrechnung, darf der Mieter seine Heizkosten um 3 % kürzen.

Deine Nebenkostenabrechnung machst du digital mit Mein Immohub: https://findmybest.de/?utm_source=facebook&utm_medium=social&utm_campaign=KW53

Weißt du, in welcher CO2-Stufe dein Haus liegt? Ja oder Nein? 👇

Keine Rechtsberatung.
-----

Bei Erfolg: keine Nachricht an Thorsten.
Bei einem Fehler (Zapier-Fehler, Bild nicht erreichbar, Werkzeug fehlt): NICHT wiederholen. Schick Thorsten mit SendUserMessage UND PushNotification (mit <routine_summary>) eine kurze, einfache Nachricht auf Deutsch, per Du: was nicht geklappt hat (in einfachen Worten) und dass er mit „bitte nochmal posten“ antworten kann. Erster Satz der PushNotification: „Mittwoch-Post KW53 ist nicht rausgegangen.“

WENN THORSTEN „bitte nochmal posten“ ANTWORTET: genau einen neuen Versuch mit denselben Angaben machen und ihm in 1 Satz das Ergebnis sagen.
```

## Aufgabe 2
- name: Mein Immohub – Post Freitag KW53
- run_once_at: 2027-01-01T11:30:00[Europe/Berlin]
- notifications: {"push": true}
- prompt:

```text
Du veröffentlichst für Thorsten EINEN fertigen, geprüften Post. Nichts am Text ändern.

Thorsten betreibt findmybest.de („Mein Immohub“), ist kein Programmierer und liest am Handy. Dieser Post ist der Freitag-Post der KW53 (Einzelbild Deal der Woche).

ZAPIER-SPARREGEL (sehr wichtig): Thorsten hat nur 100 Zapier-Aufgaben pro Monat. Mach genau 1 execute_zapier_write_action-Aufruf für Facebook, KEINE Lese-Aufrufe (kein execute_zapier_read_action), und bei einem Fehler NICHT wiederholen. Vorher mit inspect_zapier_actions (zählt nicht) die Felder von FacebookV2CLIAPI „page_photo“ nachsehen. Instagram ist nicht mit der Seite verknüpft, Pinterest und Google-Unternehmensprofil sind nicht verbunden: dort nichts posten.

FACEBOOK: Seite „findmybest.de – Mein Immohub“ (Page-ID 1438920772643614). execute_zapier_write_action mit selected_api FacebookV2CLIAPI, action „page_photo“ (tool_name facebook_pages_create_page_photo), params: page = 1438920772643614, source = Liste mit dieser einen Foto-URL:
https://raw.githubusercontent.com/yasi1280-afk/findmybest-social/main/posts/2027-01-01-deal-der-woche.jpg
message = der Text zwischen den Linien, wörtlich:
-----
Frohes neues Jahr! 🎆 Wir starten mit dem ersten Deal der Woche 2027.

🏠 Deal der Woche: 60 m² in Landstuhl für 120.000 €?

Unsere Beispielrechnung (kein echtes Inserat), aufgebaut aus aktuellen Durchschnittswerten für Landstuhl (ca. 1.970–2.070 €/m² Kaufpreis, ca. 9,70–9,90 €/m² Kaltmiete):
• 60 m², Kaufpreis 120.000 € (2.000 €/m²)
• Kaltmiete 570 €/Monat (9,50 €/m²) = 6.840 €/Jahr
• Bruttorendite: 6.840 € ÷ 120.000 € = 5,7 %
• Kaufpreisfaktor: 120.000 € ÷ 6.840 € = 17,5
• Kaufnebenkosten (RLP, mit Makler) ca. 12.000 €

Cashflow grob: 24.000 € Eigenkapital, 108.000 € Darlehen mit 4,2 % Zins und 2 % Tilgung = 558 € Rate im Monat. Dazu ca. 85 € Kosten, die du nicht umlegen kannst. Ergebnis: ca. –73 € im Monat vor Steuern. Davon sind aber 180 € Tilgung, also Vermögensaufbau.

Heißt: Ordentliche Rendite auf dem Papier, aber ein kleines Minus jeden Monat. Ob sich das lohnt, hängt von Zustand, Hausgeld, Mietentwicklung und deinem Plan ab.

Würdest du zuschlagen? Ja oder Nein? 👇

Prüf deinen eigenen Deal: findmybest.de/deal-check

Keine Anlage-, Steuer- oder Finanzierungsberatung.
-----

Bei Erfolg: keine Nachricht an Thorsten.
Bei einem Fehler (Zapier-Fehler, Bild nicht erreichbar, Werkzeug fehlt): NICHT wiederholen. Schick Thorsten mit SendUserMessage UND PushNotification (mit <routine_summary>) eine kurze, einfache Nachricht auf Deutsch, per Du: was nicht geklappt hat (in einfachen Worten) und dass er mit „bitte nochmal posten“ antworten kann. Erster Satz der PushNotification: „Freitag-Post KW53 ist nicht rausgegangen.“

WENN THORSTEN „bitte nochmal posten“ ANTWORTET: genau einen neuen Versuch mit denselben Angaben machen und ihm in 1 Satz das Ergebnis sagen.
```
