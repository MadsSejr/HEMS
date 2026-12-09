# HomeVisualizer

Kundens hjem set lige oppefra, hvor kunden fortæller, hvad hjemmet har i dag, og hvad kunden er interesseret i. Enhederne dukker op på faste pladser med glaskort og strøm, der flyder, og et panel samler løsningen.

**Formål**: Det er universets primære handling, "Fortæl os om dine behov". Værktøjet skal vise muligheder, hvordan energien flyder, og hvad NRGi Smart kan, ikke lave en præcis tegning af huset.

**Opbygning**
- To rækker chips: "Det har jeg i dag" (udfyldt) og "Det er jeg interesseret i" (stiplet). En enhed kan kun være i én af dem; et nyt klik fjerner den.
- Kortet: et luftfoto oppefra (aspect 16:10, `radius-lg`). Knappen "Upload foto" sætter brugerens eget billede ind med det samme. Uden foto står en tydelig pladsholder.
- Faste pladser i procent af billedet: solceller på taget, husbatteri ved muren, varmepumpe ved væggen, ladeboks i indkørslen, elnettet ved vejen. Pladserne står øverst i scriptet og justeres til det rigtige foto.
- Har i dag: fyldt prik med glød, kort med en live-værdi, fuld flowlinje. Interesseret i: stiplet prik og kort med "Forslag" og fordelen i én sætning, svagere linje.
- Panelet "Din løsning" (`h-glass--stage`) viser har og interesseret i, op til to forslag til hvad der passer sammen, og et "Læs mere om …"-link pr. valgt produkt.
- Handlinger: primær "Udforsk dine muligheder", sekundær "Gem i Mit Energi" (SaveSheet), og et lille link "Bliv ringet op om den samlede løsning".

**Forbrugeren leverer** luftfotoet, pladsernes koordinater, enhederne med navn, live-værdi, fordel og link, og reglerne for forslag.

**Gør / gør ikke**
- Gør: brug et rigtigt luftfoto af et dansk hus. Det er det, der gør oplevelsen troværdig.
- Gør: lad valgene følge med videre til ProductOptions og SaveSheet.
- Gør ikke: vip, zoom eller scroll-animér billedet; det står roligt, og interaktionen er oplevelsen.
- Gør ikke: lad brugeren trække enheder rundt; faste pladser er enklere og ser pænere ud.
- Flowlinjer står stille ved `prefers-reduced-motion`.
