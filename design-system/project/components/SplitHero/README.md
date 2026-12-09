# SplitHero

Heroen fra wireframen: løftet og den primære CTA til venstre, en mørk scene til højre der viser tre levende glimt af NRGi Smart på skift.

**Opbygning**
- Venstre: `eyebrow` i `brand` ("NRGi Smart"), overskrift i `display-l`, `lead` i `ink-muted`, primær CTA "Fortæl os om dine behov" og ghost "Se appen".
- Højre: `stage` med hjørne `radius-xl`. Tre glimt: dit hjem oppefra, indtjening og besparelse, appen. De skifter hvert 4,2 sekund med en progressbar under hvert faneblad, ligesom stories.
- Pause ved hover eller når brugeren selv vælger et glimt.

**Forbrugeren leverer** overskrift, underrubrik, CTA'er og tre glimt (luftfoto, tal, app-skærm).

**Gør / gør ikke**
- Gør: den primære CTA fører til HomeVisualizer.
- Gør: brug et rigtigt luftfoto i første glimt, så snart det findes.
- Gør ikke: flere end tre glimt.
- Ved `prefers-reduced-motion` skifter glimtene kun, når brugeren vælger dem.
