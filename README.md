# Professional AI Orchestra Studio — Web Edition

## Starten
1. Open de website via de gepubliceerde Render-link.
2. Er is een internetverbinding nodig om de MIDI-bibliotheek en FluidSynth WebAssembly te laden.
3. Importeer een `.mid`-bestand.
4. Kies **SoundFont kiezen** en laad een eigen `.sf2`-bestand. Zonder SoundFont start de preview bewust niet; er worden geen synthetische pieptonen als vervanging afgespeeld.
5. Kies een orkestratiemodus, klik op **Maak orkestarrangement**, beluister het resultaat en exporteer de MIDI.

## Audio-engine
De preview gebruikt **FluidSynth via WebAssembly** met SoundFont 2-samples. Dit is een echte sample-based synthesizer, in plaats van de eerdere eenvoudige oscillator-preview. De browser verwerkt MIDI en SoundFont lokaal. De audio start op een laag niveau met een limiter op de uitgang.

De uiteindelijke klank wordt bepaald door de SoundFont die je zelf laadt. Een algemene GM-SoundFont kan veel instrumenten afspelen, maar is niet hetzelfde als een gespecialiseerde professionele orkestbibliotheek met meerdere dynamische lagen, round robins, keyswitch-articulaties en uitgebreide expressie. Het project bevat geen betaalde of gelicentieerde orkestsamples.

## Huidige functies
- MIDI-import en MIDI-export.
- Trackoverzicht en General MIDI-instrumentkeuze.
- Eerste regelgebaseerde arrangementgenerator.
- Piano-roll-overzicht.
- Sample-based MIDI-preview via FluidSynth WASM en een geladen SF2.
- Lokale verwerking van de MIDI en SoundFont in de browser.

## Eerlijke beperkingen
Dit is nog geen volwaardige DAW en de arrangementgenerator is nog geen geavanceerde AI-componist. Hij maakt op dit moment instrumentale verdubbelingen en registertransposities; hij analyseert nog niet zelfstandig harmonie, frasering, speelbaarheid of orkestrale stemvoering. Voor het hoogste realisme zijn betere orkestsamples, articulatiebeheer, expressiecurves, een geavanceerde arrangement-engine en grondige browser-/audioapparaat-tests nodig.

## Online publiceren
Deze repository is bedoeld als Render Static Site. Gebruik als publish directory `.` en laat de build command leeg.
