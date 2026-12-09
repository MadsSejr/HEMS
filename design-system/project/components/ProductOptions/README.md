# ProductOptions

"Se dine muligheder hos os": brugeren vælger det, der er vigtigt for hjemmet, og produktkortene der passer, glider frem forrest og bliver fremhævet.

**Opbygning**
- Overskrift i `headline`, centreret. Ved siden af chips står en kort instruktion i `label`.
- Chips (`h-chip`) for Ladeboks, VP og Solceller. Flere kan vælges.
- Kort på `surface-50` med `radius-lg`: billedplads (`h-slot`) øverst, navn i `title`, værdien i én sætning, hvad NRGi Smart gør med produktet, mærker for garanti og serviceaftale, og et link "Læs mere om …" til produktsiden.
- Valgte kort får en ring i `brand`, mærket "Passer til dig" og et højere billede, og de flytter forrest med en glidende FLIP-animation. Fravalgte kort dæmpes til 45 %.

**Forbrugeren leverer** produkter med billede, værdi, NRGi Smart-sætning og link. Valgene fra HomeVisualizer kan forudvælge chips.

**Gør / gør ikke**
- Gør: brug rigtige produktfotos i brug; billedpladsen beskriver hvilket.
- Gør: hver produktside er et "Læs mere"-link, ikke en primær knap.
- Gør ikke: skjul fravalgte produkter helt; de dæmpes.
