# 🛏️ Lama-Bettzeit

**Tür 10** im App-Adventskalender [24times26](https://github.com/24times26/mng-overview) · Donnerstag, 10. Dezember 2026 · Lifehelp

> Bettgeh-Routine mit Bildkarten und Timer; das Lama feiert am Ende.

## MVP / PoC

- [x] Karten: Emoji, Text, Minuten; Eltern-Editor
- [x] Kind-Modus: eine grosse Karte, Timer-Ring, «Fertig»-Knopf
- [x] Abschluss: Lama-Animation + Stern
- [x] Sterne-Sammlung

**Fertig, wenn** Eine Routine mit 4 Karten läuft durch und das Kind bedient sie allein.

## Optionale Ziel-Funktionen

- [ ] Mehrere Kinder
- [ ] Morgen-Routine
- [ ] Belohnung nach 7 Sternen
- [ ] Karten vorlesen (Sprachausgabe)

## Rahmen

- Eine einzelne `index.html`, kein Build-Schritt, läuft im Handy-Browser
- Daten nur lokal (localStorage oder URL), kein Login, kein eigener Server
- Max. 2h aktives Prompting · geschätzt 1h
- Technik: web
- Ähnlichster bekannter Titel: 50% Brili Routines

## Bauen

Den Inhalt von [`PROMPT.md`](PROMPT.md) in Claude, ChatGPT oder ein anderes Modell geben und das Ergebnis als `index.html` speichern.

## Log

- Modell(e): Vibe Code (mistral-large-4-0), umgesetzt auf Basis von PROMPT.md
- Aktive Prompting-Zeit: 1 Session
- Von Hand korrigiert: nein
- Bester Prompt: PROMPT.md unverändert
- Link: https://24times26.github.io/10-lama-bettzeit/
