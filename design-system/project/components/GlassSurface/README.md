# GlassSurface

En flade af liquid glass, der lader det bagvedliggende skinne igennem og fanger lys, når markøren bevæger sig.

**Opbygning**
- `h-glass`: fyld `glass-fill`, backdrop blur `blur-glass` med mættet farve, kant `glass-stroke`, skygge `shadow-glass`, hjørne `radius-lg`.
- `h-glass--stage`: varianten til den mørke scene (`glass-stage`, `glass-stage-stroke`, ingen skygge).
- Spekulært lys: sæt `--mx` og `--my` på elementet fra pointer-events; `--spec` styrer styrken. En let 3D-tilt (maks 6 til 8 grader) giver dybde.

**Forbrugeren leverer** indholdet og noget bagved, der er værd at se igennem: foto, video, farvefelter eller et flowdiagram.

**Gør / gør ikke**
- Gør: brug glas til ting der svæver over indhold: navigation, nøgletal over et billede, app-widgets.
- Gør ikke: læg glas på en ensfarvet hvid flade; så er det bare et gråt kort.
- Gør ikke: stable glas på glas mere end ét niveau.
- Tilt og lys slås fra ved `prefers-reduced-motion`.
