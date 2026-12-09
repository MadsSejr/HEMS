HEMS designsystem er byggesættet til HEMS-universet: en digital oplevelse, der forklarer hvad HEMS er, hvad du får ud af det, og hvilke produkter og ydelser NRGi tilbyder gennem det. Over for kunden hedder produktet **NRGi Smart**; HEMS er kun vores interne ord. Udtrykket låner fra de bedste præsentationer af dyre, teknologiske produkter: én stor idé pr. skærm, et produkt der fylder og reagerer, liquid glass, bløde hjørner og overgange, der bærer brugeren fra det ene modul til det næste.

> Brandfarven `brand` er en **pladsholder**. NRGi's egne farver, skrifttype og logo indsættes, når de er hentet. Gul og orange bruges ikke.

## Principper

1. **Følelse før funktion.** Åbn med det emotionelle løfte ("Dit hus. I lommen.") på den mørke scene, og forklar teknikken bagefter.
2. **Én ting ad gangen.** Hver skærmhøjde har ét budskab, én ting der bevæger sig og højst én primær handling.
3. **Produktet er helten.** Hjemmet, enhederne og appen fylder. Tekst understøtter, den konkurrerer ikke.
4. **Bevægelse forklarer.** Animation viser noget, der er sandt: strømmen løber i den retning den faktisk løber, tal tæller til deres værdi, huset bliver til en app. Pynt-animation bruges ikke.
5. **Mørk scene, lyst indhold.** Heroes og produktmomenter ligger på `stage`. Forklaring, fordele og priser ligger på `surface-0` og `surface-50`. Skiftet mellem dem er et kapitelskift og animeres.

## Formål og handlinger

Universets formål er, at kunden forstår NRGi Smart og fortæller os om sit hjem: hvad det har i dag, og hvad kunden er interesseret i. Derfra udforsker kunden produkterne.

- **Primær handling: "Fortæl os om dine behov"** fører til HomeVisualizer. Inde i værktøjet hedder den "Udforsk dine muligheder". Fyld `brand` (`h-btn--primary`). Én pr. skærm.
- **Sekundær handling: "Gem i Mit Energi"** åbner SaveSheet. Glas (`h-btn--glass`) på scenen, ghost på lys flade.
- **Videre: "Læs mere om …"** er links (`h-btn--link`) til produktsiderne, ét pr. produkt kunden har valgt.
- **"Bliv ringet op"** er aldrig en knap; højst et lille `caption`-link om den samlede løsning.

## Løfter

Disse står som rigtige løfter og må bruges overalt: **510 kr.** sparede den gennemsnitlige kunde hos NRGi i 2026. **7 års garanti** er standarden hos os. **Support døgnet rundt**, uanset dag og tidspunkt. Andre tal er eksempler og markeres.

## Indholdsprincipper

- Skriv til "du", aldrig "man" eller "kunden". Vi er "vi" eller "NRGi".
- Overskrifter er korte påstande, gerne med punktum: "Dit hus. I lommen.", "Batteriet tager spidslasten."
- Sig fordelen, ikke funktionen: "Elbilen lader, når strømmen er billigst" frem for "Smart charging-funktion".
- Forklar fagord første gang: "fleksibilitet foran og bag måleren" følges af en sætning på hverdagsdansk.
- Tal skrives på dansk: `3,4 kW`, `11.600 kr.`, `82 %`. Eksempeltal markeres altid i en `caption`.
- Ingen emoji. Ingen udråbstegn i overskrifter.
- Undgå tankestreger i brødtekst; brug punktum eller komma.

## Farver

- Sider veksler mellem `surface-0` og `surface-50`, så moduler adskilles uden streger.
- Kort på lys flade: `surface-100` eller `h-glass`. Kort på scenen: `glass-stage` eller `stage-raised`.
- Tekst: `ink` og `ink-muted` på lyse flader, `stage-ink` og `stage-muted` på scenen.
- `brand` bruges sparsomt: primær CTA, aktiv tilstand, eyebrows og links. Aldrig som stor flade.
- Energiens farver `flow-solar`, `flow-battery`, `flow-heat`, `flow-ev` og `flow-grid` betyder altid den samme enhed i hele universet. De bruges på scenen og står altid sammen med en label.
- `success` er besparelse og indtjening. `danger` er fejl og dyr strøm. Begge altid med tekst.
- Gul og orange indgår ikke, heller ikke for solceller.

## Typografi

- Skrift: Hanken Grotesk (pladsholder indtil NRGi's skrift er bekræftet) med systemets sans-serif som fallback.
- `display-xxl` og `display-xl` kun i heroes og kapitelstarter, én linje eller to. Stram spatiering, tæt linjeafstand.
- `display-l` til sektionsoverskrifter, `headline` til moduler, `title` til kort.
- `lead` lige under en display-overskrift, maks to linjer. `body-l` i fortællende afsnit, `body` alle andre steder.
- `eyebrow` (versaler, `ink-muted` eller `brand`) over en overskrift for at sige hvilket kapitel vi er i.
- Nøgletal i `numeral-xl` og `numeral` med tabulære cifre.
- På mobil rykker display-stilene ét trin ned: `display-xxl` bliver `display-xl` og så videre.

## Rum og layout

- Sektionsluft: `space-40` på desktop, `space-24` på mobil. Moduler skal ånde.
- Sidekant: `space-16` på desktop, `space-6` på mobil. Indhold maks 1200px bredt; heroes går fuld bredde.
- Kort: padding `space-6` til `space-8`, gab `space-8`.
- Heroes er en fuld skærmhøjde (`100svh`). Scroll-fortællinger er 3 til 4 skærmhøjder med en sticky scene.

## Hjørner, glas og dybde

- Alt er afrundet: knapper og navigation `radius-pill`, kort `radius-md` eller `radius-lg`, telefonskærm og scenekort `radius-xl`.
- Liquid glass (`h-glass`): `glass-fill`, backdrop blur `blur-glass`, kant `glass-stroke`, skygge `shadow-glass` og et spekulært lys der følger markøren. På scenen: `h-glass--stage`.
- Glas kræver noget bagved: billede, video, farvefelter eller diagram. Glas på glas højst ét niveau.
- Svævende elementer (telefon, navigation) får `shadow-float`. Hover på kort: `shadow-lift`.

## Bevægelse

- Ind-bevægelser bruger `ease-out-expo`. Tilstandsskift bruger `ease-in-out-soft`. Kun små kontroller bruger `ease-spring`.
- Varigheder: `dur-micro` til hover og tryk, `dur-short` til skift i kontroller, `dur-medium` til reveal, `dur-long` til tælletal, `dur-cinematic` til heroens første indtoning.
- Scroll-drevet: heroens fremdrift følger scroll direkte (ScrollHero). Parallax maks tre lag (ParallaxReveal). Indhold toner ind én gang med 80ms forskydning mellem søskende.
- Animér kun `transform`, `opacity` og `filter`. Lås aldrig scroll.
- Respektér altid `prefers-reduced-motion`: scroll-fortællinger springer mellem start og slut, parallax står stille, tal vises færdige.

## Tilstande og tilgængelighed

- Fokus: `focus`, 2px solid ring med 2px afstand. Holder 3:1 på alle flader og på scenen.
- Tekstpar holder 4,5:1 i begge temaer (tjekket for alle par i token-noterne).
- Tryk: knapper skalerer til 97 % på `dur-micro`.
- Flowfarver skelnes også på label, aldrig kun på farve.

## Billeder: rigtige hjem, ikke 3D-figurer

Det, der adskiller universet fra en typisk AI-prototype, er rigtigt materiale. Reglerne:

- **Kundens hjem oppefra.** Det vigtigste billede er et luftfoto lige oppefra af et rigtigt dansk hus med have, indkørsel og vej. Tag og enheder skal kunne ses. HomeVisualizer lægger enheder, glaskort og strøm ovenpå.
- **Produkter i brug.** Ladeboks på en husmur med bil, varmepumpe ved væggen, solceller på et dansk tag. Rigtige fotos, ikke fritlagte renderinger.
- **Rigtige app-skærme**, når de findes. Indtil da bygges skærmene i HTML, så de kan leve og bevæge sig.
- **Billedpladser frem for tegninger.** Mangler vi et billede, står en `h-slot` med en label, der beskriver præcis hvilket billede der skal stå der. Streg-huse og abstrakte figurer er kun pladsholdere og må ikke gå videre til en færdig side.
- **Gør ikke:** gul og orange flowlinjer, gennemskårne 3D-huse, stockfotos af glade familier foran en skærm, tredjepartsbrands' billeder.
- Lys: aften og blå time, så lys i vinduer og glødende flowlinjer står klart. Ligger på `stage` med glas ovenpå.
- Rettigheder: billeder fundet på nettet er kun til intern prototype og skiftes ud, før noget vises udadtil.

## Ikoner og logo

- Ingen ikonsæt er valgt endnu. Indtil da tegnes enheder som enkle cirkler i deres flowfarve med label, og hjemmet som en linjetegnet husform.
- Logo: NRGi's logo er ikke hentet endnu og må ikke tegnes efter hukommelsen. Indtil da sættes "NRGi Smart" i ren type.

## Komponenter

| Komponent | Bruges til |
| --- | --- |
| SplitHero | Heroen fra wireframen: løfte og CTA, tre levende glimt. |
| USPBar | Løfterne: 510 kr., 7 års garanti, support døgnet rundt. |
| HomeVisualizer | Hjemmet oppefra: har i dag og interesseret i, enheder på faste pladser. |
| ProductOptions | Se dine muligheder hos os: behov fremhæver produktkort. |
| ServicePlans | Hvad serviceaftalen giver på hvert produkt. |
| MeterExplainer | Bag måleren (spar) og foran måleren (tjen). |
| AppTour | Scroll ind i appen og naviger rundt. |
| SaveSheet | Gem i Mit Energi med dummy-login. |
| Button | Primær, glas, ghost og link. |
| GlassSurface | Liquid glass med spekulært lys. |
| FloatingNav | Svævende glasnavigation der folder sig sammen. |
| ScrollHero | Scroll-drevet hero: huset bliver til en telefon, mørk bliver lys. |
| ParallaxReveal | Dybde mellem lag og indhold der toner ind. |
| EnergyFlow | Hjemmets energi i realtid, scenarier for middag, aften og nat. |
| PhoneStage | Svævende telefon med HEMS-appen. |
| VariantSwitcher | Pakkevælger med enheder og tal der skifter. |
| SpecCounter | Nøgletal der tæller op. |

Komponenterne er HTML, CSS og vanilla JavaScript. Fælles stil ligger i `components/bundle.css` og bygger på `tokens.css`.
