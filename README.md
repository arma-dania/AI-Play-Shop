# AI play shop

Opgavekatalog til AI-formiddagen for undervisere på Markedsføringsøkonom og Serviceøkonom, Dania.

18 opgaver på tre niveauer (Kom godt i gang, Øvet, Avanceret). Hver opgave har mål, trin, en startprompt, der kan kopieres, og forslag til, hvor man går videre. Øverst er der en guide til at arbejde med sin egen opgave i FERC's fire trin (Frame, Explore, Refine, Commit), og hvert opgavekort har en valgfri "Gå videre med FERC".

## Brug

Åbn `index.html` i en browser. Siden er én selvstændig fil uden byggetrin; den henter kun skrifttyper fra Google Fonts. Favicon og iPad-ikon ligger i `assets/`.

Facilitatorens tjekliste huskes kun i den enkeltes browser (localStorage).

## Indhold

Bygget på opgavebanken "AI-eftermiddag: Opgavebank i tre niveauer". Opgaverne ligger som data (`NIVEAUER`, `OPGAVER`, `FERC_FASER`, `FERC`, `SPILLEREGLER` m.fl.) i det første `<script>` i `index.html`, så de kan rettes uden at røre layoutet.
