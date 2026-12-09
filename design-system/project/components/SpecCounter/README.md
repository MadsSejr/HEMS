# SpecCounter

Store nøgletal der tæller op, når de kommer i syne, på samme måde som bilproducenter viser acceleration og rækkevidde. For HEMS: besparelse, antal kunder og aflastning af nettet.

**Opbygning**
- Ét hovedtal i `numeral-xl`, to til tre sekundære i `numeral`, adskilt af en `line`-streg.
- Tallet tæller fra 0 over ca. 1,4 sekunder med en kraftig ease-out, så det lander blødt. Dansk talformat (punktum som tusindtalsseparator, komma som decimal).
- Enhed i `headline` eller `title`, label i `body` og `ink-muted`.
- Udløses én gang ved 40 % synlighed.

**Forbrugeren leverer** værdi, antal decimaler, enhed og label for hvert tal, plus en kilde eller et forbehold i `caption`.

**Gør / gør ikke**
- Gør: brug rigtige, dokumenterede tal med kilde. Eksempeltal skal markeres.
- Gør: hold det på maks fire tal i en række.
- Gør ikke: tæl op igen, hver gang elementet kommer i syne.
- Ved `prefers-reduced-motion` vises sluttallet med det samme.
