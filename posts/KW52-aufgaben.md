# KW52 – Post-Aufgaben (Angaben für create_trigger)

Vorher mit list_triggers geprüft (20.12.2026): Es gab noch keine Aufgabe „Mein Immohub – Post …“ für KW52.

## Aufgabe 1
- name: Mein Immohub – Post Mittwoch KW52
- run_once_at: 2026-12-23T11:30:00[Europe/Berlin]
- notifications: {"push": true}
- prompt:

```text
Du veröffentlichst für Thorsten EINEN fertigen, geprüften Post. Nichts am Text ändern.

Thorsten betreibt findmybest.de („Mein Immohub“), ist kein Programmierer und liest am Handy. Dieser Post ist der Mittwoch-Post der KW52 (Karussell mit 5 Bildern).

ZAPIER-SPARREGEL (sehr wichtig): Thorsten hat nur 100 Zapier-Aufgaben pro Monat. Mach genau 1 execute_zapier_write_action-Aufruf für Facebook, KEINE Lese-Aufrufe (kein execute_zapier_read_action), und bei einem Fehler NICHT wiederholen. Vorher mit inspect_zapier_actions (zählt nicht) die Felder von FacebookV2CLIAPI „page_photo“ nachsehen. Instagram ist nicht mit der Seite verknüpft, Pinterest und Google-Unternehmensprofil sind nicht verbunden: dort nichts posten.

FACEBOOK: Seite „findmybest.de – Mein Immohub“ (Page-ID 1438920772643614). execute_zapier_write_action mit selected_api FacebookV2CLIAPI, action „page_photo“ (tool_name facebook_pages_create_page_photo), params: page = 1438920772643614, source = diese Liste von Foto-URLs in genau dieser Reihenfolge:
https://raw.githubusercontent.com/yasi1280-afk/findmybest-social/main/posts/2026-12-23-mietrechtsreform-1.jpg
https://raw.githubusercontent.com/yasi1280-afk/findmybest-social/main/posts/2026-12-23-mietrechtsreform-2.jpg
https://raw.githubusercontent.com/yasi1280-afk/findmybest-social/main/posts/2026-12-23-mietrechtsreform-3.jpg
https://raw.githubusercontent.com/yasi1280-afk/findmybest-social/main/posts/2026-12-23-mietrechtsreform-4.jpg
https://raw.githubusercontent.com/yasi1280-afk/findmybest-social/main/posts/2026-12-23-mietrechtsreform-5.jpg
message = der Text zwischen den Linien, wörtlich:
-----
Neues Mietrecht: Was Vermieter wissen müssen 🏠

Der Bundestag hat am 17.12.2026 eine Mietrechtsreform beschlossen. Der Bundesrat muss sich noch damit befassen, in Kraft ist sie also noch nicht (Stand: 20.12.2026). Die wichtigsten Punkte:

• Indexmiete: Steigt der Preisindex innerhalb eines Jahres um mehr als 3 %, zählt der Teil darüber künftig nur zur Hälfte. Das gilt in Gebieten mit abgesenkter Kappungsgrenze (angespannter Wohnungsmarkt). Beispiel: 763 € Kaltmiete, Index +5 %: statt +38,15 € künftig nur +30,52 €.
• Möbliert: Künftig musst du dem Mieter den Möbel-Zuschlag vor Vertragsschluss nennen. Sonst gilt die Wohnung bis zur Nachholung und noch ein Jahr danach als unmöbliert.
• Kurzzeitmiete: Die Ausnahmen vom Mieterschutz (u. a. Mietpreisbremse) gelten künftig nur bis 6 Monate, bei später entstehendem Bedarf bis 10 Monate insgesamt.
• Mietrückstand: Eine ordentliche Kündigung wegen Mietrückständen kann der Mieter künftig einmal pro Mietverhältnis durch fristgerechte, vollständige Nachzahlung abwenden. Ausnahme: Vermieter mit höchstens 3 Wohnungen, wenn die Wohnung nicht in einem Gebiet mit abgesenkter Kappungsgrenze liegt.

Was heißt das für dich? Prüf, ob deine Wohnung betroffen ist, und rechne deine Rendite mit vorsichtigeren Mieterhöhungen durch: https://findmybest.de/?utm_source=facebook&utm_medium=social&utm_campaign=KW52

Hast du eine Indexmiete im Vertrag? Ja oder Nein? 👇

Keine Rechtsberatung.
-----

Bei Erfolg: keine Nachricht an Thorsten.
Bei einem Fehler (Zapier-Fehler, Bild nicht erreichbar, Werkzeug fehlt): NICHT wiederholen. Schick Thorsten mit SendUserMessage UND PushNotification (mit <routine_summary>) eine kurze, einfache Nachricht auf Deutsch, per Du: was nicht geklappt hat (in einfachen Worten) und dass er mit „bitte nochmal posten“ antworten kann. Erster Satz der PushNotification: „Mittwoch-Post KW52 ist nicht rausgegangen.“

WENN THORSTEN „bitte nochmal posten“ ANTWORTET: genau einen neuen Versuch mit denselben Angaben machen und ihm in 1 Satz das Ergebnis sagen.
```

## Aufgabe 2
- name: Mein Immohub – Post Freitag KW52
- run_once_at: 2026-12-25T11:30:00[Europe/Berlin]
- notifications: {"push": true}
- prompt:

```text
Du veröffentlichst für Thorsten EINEN fertigen, geprüften Post. Nichts am Text ändern.

Thorsten betreibt findmybest.de („Mein Immohub“), ist kein Programmierer und liest am Handy. Dieser Post ist der Freitag-Post der KW52 (Karussell mit 5 Bildern).

ZAPIER-SPARREGEL (sehr wichtig): Thorsten hat nur 100 Zapier-Aufgaben pro Monat. Mach genau 1 execute_zapier_write_action-Aufruf für Facebook, KEINE Lese-Aufrufe (kein execute_zapier_read_action), und bei einem Fehler NICHT wiederholen. Vorher mit inspect_zapier_actions (zählt nicht) die Felder von FacebookV2CLIAPI „page_photo“ nachsehen. Instagram ist nicht mit der Seite verknüpft, Pinterest und Google-Unternehmensprofil sind nicht verbunden: dort nichts posten.

FACEBOOK: Seite „findmybest.de – Mein Immohub“ (Page-ID 1438920772643614). execute_zapier_write_action mit selected_api FacebookV2CLIAPI, action „page_photo“ (tool_name facebook_pages_create_page_photo), params: page = 1438920772643614, source = diese Liste von Foto-URLs in genau dieser Reihenfolge:
https://raw.githubusercontent.com/yasi1280-afk/findmybest-social/main/posts/2026-12-25-besichtigungs-checkliste-1.jpg
https://raw.githubusercontent.com/yasi1280-afk/findmybest-social/main/posts/2026-12-25-besichtigungs-checkliste-2.jpg
https://raw.githubusercontent.com/yasi1280-afk/findmybest-social/main/posts/2026-12-25-besichtigungs-checkliste-3.jpg
https://raw.githubusercontent.com/yasi1280-afk/findmybest-social/main/posts/2026-12-25-besichtigungs-checkliste-4.jpg
https://raw.githubusercontent.com/yasi1280-afk/findmybest-social/main/posts/2026-12-25-besichtigungs-checkliste-5.jpg
message = der Text zwischen den Linien, wörtlich:
-----
Frohe Weihnachten! 🎄 Falls du zwischen den Jahren schon Wohnungen anschaust, hier unsere Checkliste für die Besichtigung:

• Gebäude & Gemeinschaft: Dach, Fassade und Keller auf Risse und Feuchtigkeit prüfen, Treppenhaus anschauen, Protokolle der Eigentümerversammlungen lesen, Hausgeld und Rücklage checken.
• In der Wohnung: Feuchtigkeit und Schimmel (auch hinter Schränken), Fenster, Heizung, Bad und Leitungen, Elektrik.
• Unterlagen: Grundbuchauszug, Teilungserklärung, Energieausweis, Grundriss mit Wohnflächenberechnung, Wirtschaftsplan und letzte Hausgeldabrechnung, bei Vermietung den Mietvertrag.

Kommentiere CHECKLISTE und ich schick dir die kostenlose Checkliste zum Wohnungskauf.

Ob der Preis passt, prüfst du hier: findmybest.de/deal-check
Alle Tools von Mein Immohub: https://findmybest.de/?utm_source=facebook&utm_medium=social&utm_campaign=KW52

Und du: Worauf achtest du bei einer Besichtigung als Erstes? 👇
-----

Bei Erfolg: keine Nachricht an Thorsten.
Bei einem Fehler (Zapier-Fehler, Bild nicht erreichbar, Werkzeug fehlt): NICHT wiederholen. Schick Thorsten mit SendUserMessage UND PushNotification (mit <routine_summary>) eine kurze, einfache Nachricht auf Deutsch, per Du: was nicht geklappt hat (in einfachen Worten) und dass er mit „bitte nochmal posten“ antworten kann. Erster Satz der PushNotification: „Freitag-Post KW52 ist nicht rausgegangen.“

WENN THORSTEN „bitte nochmal posten“ ANTWORTET: genau einen neuen Versuch mit denselben Angaben machen und ihm in 1 Satz das Ergebnis sagen.
```
