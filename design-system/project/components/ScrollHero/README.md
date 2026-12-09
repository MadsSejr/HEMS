# ScrollHero

En fuldskærms hero, hvor scroll driver fortællingen: produktet kommer tæt på, forvandler sig og afleverer brugeren i en lys indholdssektion.

**Fortællingen i HEMS-heroen (tre akter)**
1. 0 til 30 %: "Dit hus." Huset glider nærmere på den mørke `stage`.
2. 30 til 65 %: "I lommen." En telefon lukker sig om huset, og app-widgets i `h-glass--stage` toner frem.
3. 70 til 95 %: Scenen glider fra `stage` til `surface-50`, teksten skifter til `ink`, lead og primær CTA kommer op.

**Opbygning**
- En scroll-sporing der er 3 til 4 skærmhøjder lang med en `position: sticky` scene indeni.
- Fremdrift `p` fra 0 til 1 beregnes ud fra scroll; hver akt er et udsnit af `p` med `ease-out`-kurve. Animér kun `transform` og `opacity`.
- Overskrifter i `display-xl` (desktop) eller `display-l` (mobil), ét budskab ad gangen.

**Forbrugeren leverer** produktbilledet eller illustrationen, to til tre korte budskaber og en CTA.

**Gør / gør ikke**
- Gør: lad hver akt have én ting der bevæger sig og én sætning.
- Gør: vis et "Scroll"-hint, der forsvinder ved første bevægelse.
- Gør ikke: lås scroll eller kapr hjulet; brugeren skal altid kunne scrolle forbi.
- Ved `prefers-reduced-motion` springer heroen direkte mellem start og slut.
