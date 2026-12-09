# FloatingNav

En svævende navigation i liquid glass, der trækker sig sammen til en pille, når brugeren scroller, og skifter mellem mørkt og lyst glas efter sektionen bagved.

**Tilstande**
- Top: logo, 3 til 5 links og primær CTA.
- Kompakt (efter ca. 40px scroll): links folder ind, logo og CTA bliver. Overgang `dur-short` med `ease-out-expo`.
- Over `stage`: `h-glass--stage`. Over lyse sektioner: `h-glass`.

**Forbrugeren leverer** links, én CTA og den scroll-container der skal lyttes på. Markér lyse sektioner, så navigationen ved hvornår den skifter.

**Gør / gør ikke**
- Gør: hold CTA'en synlig i alle tilstande; det er vores svar på en fast købsbar.
- Gør ikke: skjul navigationen helt ved nedscroll på desktop.
- På mobil bliver links til en menuknap; pillen forbliver.
