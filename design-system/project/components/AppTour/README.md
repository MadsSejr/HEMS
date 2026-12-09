# AppTour

En scroll-drevet rundvisning i NRGi Smart-appen: telefonen zoomer ind, og videre scroll navigerer gennem appens skærme, mens teksten ved siden af forklarer, hvorfor det er smart.

**Forløbet**
1. 0 til 20 %: telefonen drejer frem og zoomer ind fra 62 % til 98 %.
2. 20 til 88 %: fire skærme (Hjem, Enheder, Indtjening, Besparelse). Fanebjælken i telefonen følger med, og det widget vi taler om, får en ring i `brand`.
3. 88 til 100 %: telefonen zoomer lidt ud igen og afleverer til næste sektion.

**Opbygning**
- Sticky scene på `surface-50` i et spor på ca. 5 skærmhøjder. Tekst i `display-l` og `body-l`, telefon som i PhoneStage.
- Skærmene er HTML, så tal og grafer kan leve. Når der findes rigtige app-skærme, kan de sættes ind som billeder i hver skærm.
- Faner i telefonen kan klikkes og scroller til det rigtige trin.

**Forbrugeren leverer** 3 til 5 skærme med en overskrift og én sætning til hver.

**Gør / gør ikke**
- Gør: én pointe pr. skærm, og fremhæv det widget pointen handler om.
- Gør: forklar "foran måleren" (indtjening) og "bag måleren" (besparelse) med hver sin skærm.
- Gør ikke: lås scroll. Ved `prefers-reduced-motion` står telefonen stille, og skærmene skifter.
