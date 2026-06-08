# Säkerhet-SM CTF Writeup

## Information
- Challenge: Tonrik Steganografi
- Platform: Säkerhet-SM
- Konto: ZeroCool
- Date: 2026-03-12
- Time started: 13:29

---

## Challenge Description
"Använd Spektrum Analys!"

---

## Steps

1. Jag laddade ner den givna **WAV-filen** från challengen.

2. Eftersom beskrivningen sa *"Använd Spektrum Analys!"* antog jag att flaggan var gömd i ljudets spektrum.

3. Jag sökte efter onlineverktyg för spektrumanalys.

4. Jag hittade ett verktyg:
https://academo.org/demos/spectrum-analyzer/

5. Jag laddade upp WAV-filen där.

6. I spektrumet syntes text som såg ut som radiolinjer.

7. Texten bildade flaggan.

---

## Flag

SSM{ljud_kan_gömma_vad_som}