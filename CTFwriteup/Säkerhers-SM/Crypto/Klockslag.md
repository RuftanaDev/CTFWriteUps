# Säkerhet-SM CTF Writeup

## Challenge Information
- Challenge: Klockslag
- Platform: Säkerhet-SM
- Konto: ZeroCool
- Date: 2026-03-12
- Time solved: 16:27
- Category: Crypto

---

## Challenge Description

"Två skurkar har över en vecka skickat tider fram och tillbaka mellan sig.  
Du har nyligen lyckats avkryptera ett meddelande och har listat ut att summan av tiderna är då de ska träffas.

Flaggan är tiden för deras möte på formatet:

SSM{TTMM}

Exempel:  
Om de möts 14:30 → SSM{1430}"

---

## Provided File

Textfilen innehöll följande tider:

14:56
13:23
12:39
10:12
18:47
22:08
04:21

---

## Analysis

Jag antog att uppgiften bokstavligen menade att **addera alla tider**.

Jag konverterade tiderna till timmar och minuter och summerade dem.

Resultatet blev:

- **4 dagar**
- **0 timmar**
- **26 minuter**

Eftersom flaggformatet bara kräver **TTMM**, ignoreras dagarna.

Det betyder att mötestiden är:

00:26

---

## Tools Used

- https://calculator.net/

---

## Flag

SSM{0026}