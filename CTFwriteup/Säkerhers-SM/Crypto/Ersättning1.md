# Säkerhet-SM CTF Writeup

## Challenge Information
- Challenge: Ersättning1
- Platform: Säkerhet-SM
- Konto: ZeroCool
- Date: 2026-03-12
- Time solved: 17:12
- Category: Crypto

---

## Challenge Description

"Innan jag gick och la mig igår råkade jag kryptera min text med ett substitution chiffer!  
Varje bokstav har blivit ersatt med en annan.

Det enda jag kommer ihåg är att längst ner skrev jag:

Flaggan: SSM{}

Kan du hjälpa mig lista ut resten?

Till exempel kan alla 'b' ha omvandlats till 'k'."

---

## Provided File

Textfilen innehöll följande krypterade text:

Öku keä öku keä ävjj ku umq ävsx
Iv öhd mdqh gmdihs ökuuh vx kww
...
Ljhqqhd: WWU{u1d4_q04xw_a4d3xkb_äv113s_0u_u1q_ävs7}

---

## Analysis

1. Jag såg att challengen använde **substitution cipher**.

2. I slutet av texten stod:
Ljhqqhd: WWU{...}

3. Eftersom challengen säger att flaggan börjar med **SSM{}**  
antog jag att:
Ljhqqhd → Flaggan
WWU → SSM

4. Efter denna ersättning började vissa svenska ord bli delvis läsbara.

5. När jag läste mellan raderna såg jag att texten liknade **sångtexter**.

6. Jag tog en del av den dekrypterade texten:
Kom och kom och håll om mig hårt¨

och sökte efter den på internet.

7. Jag hittade låten:

Panetoz – Håll om mig hårt

8. Genom att jämföra låttexten kunde jag identifiera resten av substitutionen.

9. Efter att alla bokstäver ersatts korrekt fick jag fram flaggan.

---

## Tools Used

- https://www.boxentriq.com/ciphers/substitution-cipher

---

## Flag

SSM{m1n4_g04ts_p4n3toz_hå113r_0m_m1g_hår7}