# Læs & Stav – Skoveventyret 🌳📖

Et læse- og stavespil for de yngste skolebørn (dansk). Alt i én HTML-fil –
ingen installation, ingen build. Åbn filen i en browser, så er spillet klar.

## Sådan spiller du

- Åbn `laes-og-stav-skoveventyret.html` i en browser (virker også på tablet/mobil).
- Opret en spiller – hver spiller har egne point, medaljer, skovsti og historik.
- Gå i skoven med piletaster, d-pad eller ved at trykke et sted i skoven.
- Hvert dyr har **præcis én spiltype med 10 opgaver**.
- Gå hen til dyret med ❗ og tryk på dets opgaveknap.
- Egernet staver, Uglen læser, Ræven lytter, Rådyret læser, Bjørnen staver,
  Pindsvinet lytter og Skovfesten staver.
- Efter 10 opgaver vises resultat-skærmen, og næste dyr låses op.

## Funktioner

- Spillerprofiler og forældre-dashboard med succesrate og sessionhistorik
- Kuraterede ordlister og stavelsesopdeling af lange ord
- Levende vector-animationshistorier for alle dyr
- Scenerne varer ca. 10 sekunder og starter spillet automatisk bagefter
- Spring-over-knap til at gå direkte til opgaven
- Progressiv hint og spring-over efter gentagne fejl
- Eksplicit gemt progression pr. dyr og stringent dyr-til-dyr-flow
- “Slet ALT historik” fjerner alle profiler og spil-data
- Dansk talesyntese, bogstavlyde, adaptivt ordvalg og konfetti
- Blød kameraføring, tryk-og-gå og mute-knap

## Teknisk

Ren HTML/CSS/JS i én fil. Canvas 2D bruges både til skoven og de animerede
vector-historier, så der ikke skal bruges eksterne videofiler.
Lyd via WebAudio og Web Speech API.