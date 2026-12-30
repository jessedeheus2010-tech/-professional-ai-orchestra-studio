# Professional AI Orchestra Studio — Web Edition

## Starten
1. Open de website via de gepubliceerde Render-link.
2. Een internetverbinding is nodig om Tone.js en de MIDI-bibliotheek via esm.sh te laden.
3. Sleep een `.mid`-bestand naar het importvak of kies MIDI openen.
4. Kies een orkestratiemodus en klik op **Maak orkestarrangement**.
5. Speel de preview af en exporteer het resultaat als MIDI.

## Wat deze eerste versie kan
- MIDI-bestanden importeren.
- Tracks en instrumentprogramma's tonen en aanpassen.
- Een eerste regelgebaseerd orkestarrangement genereren.
- MIDI-preview afspelen met synthetische klanken.
- MIDI exporteren.

## Belangrijke beperkingen
Dit is een functioneel prototype, geen volwaardige professionele sample-player. De arrangementgenerator maakt instrumentale verdubbelingen en registertransposities; hij doet nog geen diepgaande harmonische analyse of AI-compositie. De preview gebruikt eenvoudige synthesizers, geen professionele orkestopnames. Voor realistische orkestklanken zijn gelicentieerde samplebibliotheken/SoundFonts en een sample-player-engine nodig.

## Online publiceren
Deze repository is bedoeld als Render Static Site. Gebruik als publish directory `.` en laat de build command leeg.