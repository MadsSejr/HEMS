# VariantSwitcher

En pakkevælger på den mørke scene, hvor enheder tænder og slukker omkring hjemmet, og nøgletallene tæller til de nye værdier. Den svarer til bilproducenternes modelvælger.

**Opbygning**
- Segmenteret glasvælger (`h-seg` på `stage`) med en indikator der glider med `ease-spring`.
- Visual: hjemmet i midten (`glass-stage`), enhederne i en ring i deres `flow-*` farver. Inaktive enheder falder til 12 % og skaleres ned; aktive popper ind.
- Navn i `display-l`, beskrivelse i `lead`, to nøgletal i `numeral` der tæller fra forrige værdi til den nye.
- Primær CTA plus en glas-CTA til sammenligning.

**Forbrugeren leverer** pakker med navn, en sætning, hvilke enheder der indgår og to nøgletal.

**Gør / gør ikke**
- Gør: maks fire pakker; flere hører hjemme i en sammenligningstabel.
- Gør: lad tallene tælle fra den forrige pakke, ikke fra nul; så føles skiftet som en opgradering.
- Gør ikke: skift side eller genindlæs; alt sker på stedet.
- Pakkenavne og tal er eksempler, indtil produktet er defineret.
