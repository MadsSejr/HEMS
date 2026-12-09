# EnergyFlow

Det centrale HEMS-modul: hjemmet i midten og solceller, husbatteri, varmepumpe, ladeboks og elnet omkring, med strøm der flyder synligt i den rigtige retning.

**Hvorfor**: Det er her produktet bliver forståeligt. Brugeren ser på få sekunder, at HEMS flytter energi rundt, sparer penge og aflaster elnettet. Det er vores svar på Polestars og Porsches teknik-visualiseringer.

**Opbygning**
- Scene: `h-stage`. Noder i `stage-raised` med ring i enhedens flowfarve: `flow-solar`, `flow-battery`, `flow-heat`, `flow-ev`, `flow-grid`.
- Hjemmet er en `glass-stage` flade i midten.
- Strøm vises som stiplede, glødende linjer; hastigheden følger kW, retningen følger fortegnet.
- Tidspunktsvælger (`h-seg` på scenen): Middag, Aften, Nat. Hvert skift opdaterer budskab, værdier og retninger.

**Forbrugeren leverer** de enheder hjemmet har (skjul dem der mangler), værdier pr. scenarie og en sætning pr. scenarie der siger fordelen.

**Gør / gør ikke**
- Gør: hver flowfarve har altid en tekstlabel; farven alene bærer ikke betydning.
- Gør: skriv fordelen i overskriften ("Batteriet tager spidslasten"), ikke tallet.
- Gør ikke: flere end seks enheder i én visning.
- Markér eksempeltal som eksempeltal.
- Ved `prefers-reduced-motion` står linjerne stille; tal og tekst skifter stadig.
