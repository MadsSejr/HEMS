# ParallaxReveal

Lag der bevæger sig med forskellig hastighed, når brugeren scroller, og indhold der toner ind, når det kommer i syne. Det skaber dybde og en blød overgang fra ét modul til det næste.

**Parallax**
- Giv hvert lag `data-speed`: 0,1 til 0,5 for baggrund (langsommere end scroll), negative værdier for forgrund der glider imod.
- Maks tre lag pr. sektion. Animér kun `transform`.

**Reveal**
- Klassen `h-reveal` starter 32px nede, let nedskaleret og sløret; `is-in` lander den på `dur-medium` med `ease-out-expo`.
- Forskyd søskende med 80ms (`transition-delay`), så de kommer ind som en bølge.
- Udløses af en IntersectionObserver ved 30 % synlighed, kun én gang.

**Forbrugeren leverer** sektionens lag og de elementer der skal tone ind.

**Gør / gør ikke**
- Gør: brug overgangen fra mørk `stage` til lys `surface-0` som et kapitelskift.
- Gør ikke: lad tekst blive ulæselig under bevægelse; tekst får højst en lille forskydning.
- Ved `prefers-reduced-motion` står lag stille, og reveal-elementer er synlige fra start.
