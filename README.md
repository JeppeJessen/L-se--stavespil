# Læs & Stav – Skoveventyret 🌳📖

Et læse- og stavespil for de yngste skolebørn (dansk). Alt i én HTML-fil –
ingen installation, ingen build. Åbn filen i en browser, så er spillet klar.

## Sådan spiller du

- Åbn `laes-og-stav-skoveventyret.html` i en browser (virker også på tablet/mobil).
- Vælg sværhedsgrad: **Let** (2–3 bogstaver), **Mellem** (4–5) eller **Svær** (6+).
- Vælg **🌳 Til skoven** og gå hen til en skovven med piletasterne eller d-pad'en.
- Tre øvelser: **🔤 Stav ordet** (byg ordet af bogstavbrikker),
  **👀 Find ordet** (vælg ordet der passer til billedet) og
  **👂 Lyt og find** (hvilket bogstav siger lyden?).

## Funktioner

- Dansk oplæsning (talesyntese) og bogstavlyde
- Adaptivt ordvalg: ord med fejl kommer oftere igen
- Fejlstatistik for voksne ("Til voksne 👀")
- Skovverden med kapitler, milepæle og medaljer
- Fremskridt gemmes lokalt i browseren (localStorage)
- Lyd kan slås fra med 🔊/🔇-knappen

## Teknisk

Ren HTML/CSS/JS i én fil, tegnet med Canvas 2D + emoji, lyd via WebAudio,
tale via Web Speech API. Ingen afhængigheder.