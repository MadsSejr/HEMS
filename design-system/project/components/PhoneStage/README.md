# PhoneStage

En svævende telefon med HEMS-appen, der vipper i 3D efter markøren og skifter skærm med en glidende overgang. Den bærer budskabet "Altid dit hus i lommen".

**Opbygning**
- Telefonkrop: `stage` som skærm, hjørne `radius-xl`, skygge `shadow-float`. Svæver op og ned 6px over 6 sekunder med `ease-in-out-soft`.
- App-widgets: `h-glass--stage` med `radius-md`. Enhedernes farver følger `flow-*` og står altid med en label.
- Skærmskift: vandret glid på `dur-short`, styret af en `h-seg` ved siden af telefonen.
- Tilt: maks 18 grader vandret og 10 lodret; slås fra ved `prefers-reduced-motion`.

**Forbrugeren leverer** to til fire app-skærme som HTML eller skærmbilleder, og en kort tekst ved siden af.

**Gør / gør ikke**
- Gør: placér telefonen på en lys sektion (`surface-50`), så den mørke skærm bliver blikfang.
- Gør: vis rigtige app-skærme, så snart de findes; de her er skitser.
- Gør ikke: tegn en kopi af en bestemt telefonmodel; rammen skal være neutral.
