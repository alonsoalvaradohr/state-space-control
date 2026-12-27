# State-Space Control

**Espacio de estados MIMO/SISO · arquitectura universal**

**Estado:** Dossier completo publicado (24 páginas); revisión final pendiente · `TATTO-04`

[Atlas de ingeniería visual](https://github.com/alonsoalvaradohr/engineering-visual-atlas) · [Objetivo](GOAL.md) · [Plan](PLAN.md)

## Diagrama completo del dossier

[![Figura 3.1 del main.pdf: control MIMO/SISO con realimentación de estados estimados, planta física y observador de Luenberger (caso D distinto de cero)](docs/visual/main-p18-figure-3-1.png)](main.pdf#page=18)

**Figura 3.1 · Página 18 de 24.** Ley de control, planta física LTI, observador de Luenberger, dimensiones, matriz aumentada, principio de separación, controlabilidad, observabilidad y gramianos. Es el diagrama del dossier compilado, no la lámina simplificada SS-01.

[Documento completo (PDF)](main.pdf) · [Figura vectorial original](figures/tikz/master_state_space_mimo.pdf) · [Fuente LaTeX](figures/tikz/master_state_space_mimo.tex)

## Validación computacional del dossier

[![Figura 4.1: validación agnóstica MIMO/SISO en seis paneles, incluida planta degenerada](figures/validation_mimo_plants.png)](main.pdf#page=21)

**Figura 4.1 · Página 21 de 24.** Archivo gráfico original incluido por el capítulo 4: tres plantas de seguimiento, convergencia del observador, principio de separación y espectro del gramiano, incluyendo el caso degenerado de la Planta 4. Se reproduce la evidencia publicada, sin ejecutar o alterar las simulaciones.

[Fuente capítulo 4](chapters/04_computational_validation_body.tex) · [Abrir evidencia en el PDF](main.pdf#page=21)

<details>
<summary>Procedencia de la vista previa</summary>

Figura 3.1 rasterizada directamente de `main.pdf`, página física 18, con recorte exclusivo de márgenes (260 dpi). PDF original: Git blob `261979cd8e29421777b80bb46b62aa4d265ff180` (SHA-256 `830bac41a24844deccf3a097ba8759323963e5beba2c54fdab268520d1145a78`). La Figura 4.1 utiliza el PNG ya publicado. No se cambiaron diagramas, ecuaciones ni PDF.

</details>

## 1. Alcance Consolidado

Dossier técnico autocontenido en LuaLaTeX (`main.pdf`) que formaliza la arquitectura universal de espacio de estados (matrices $\mathbf{A}, \mathbf{B}, \mathbf{C}, \mathbf{D}$ con caso general $\mathbf{D}\neq\mathbf{0}$), realimentación de estados estimados con prefiltro exacto $\mathbf{N}$, observador de Luenberger con cancelación exacta de $\mathbf{D}\mathbf{u}$, criterios estructurales (Kalman, PBH, Gramianos de horizonte finito e infinito vía Lyapunov y dualidad), principio de separación y validación cruzada Python + MATLAB R2026b.

## 2. Estándares Implementados

- **Motor documental:** LuaLaTeX modular (`main.tex` $\to$ `main.pdf`) con patrón *wrapper + body* y embebido ISO 32000-1 (`embedfile`).
- **Síntesis gráfica:** TikZ monocromático 100% ortogonal Manhattan con 4 capas PGF (`chassis`, `background`, `main`, `foreground`) compilable en modo `standalone`.
- **Validación computacional:** Scripts independientes en Python (`NumPy`/`SciPy`, `DOP853`) y MATLAB R2026b núcleo (`ode45`, `expm`, `eig`, `rank`, `kron`, sin toolboxes opcionales) verificados 1:1 contra las tablas del dossier.
- **Rigor paramétrico:** Formulación 100% simbólica/agnóstica en teoría y figura maestra; valores concretos confinados exclusivamente a `simulations/`.

## 3. Estructura del Proyecto

```text
04_diagrama_espacio_de_estados/
├── README.md          # Esta ficha del proyecto
├── GOAL.md            # Meta, criterios verificables y restricciones
├── PLAN.md            # Plan táctico de capítulos y Phase Gates
├── KnowledgeBase/     # 18 fuentes primarias verificadas y nota técnica
├── preamble/          # Preámbulos modulares LaTeX/TikZ/macros
├── chapters/          # Capítulos 1..4 (wrapper + body)
├── appendices/        # Apéndice A: gemelos digitales embebidos ISO 32000-1
├── figures/           # Diagrama maestro TikZ (figures/tikz/) y gráfica de validación
├── simulations/       # Motores ejecutables y métricas JSON (python, matlab)
└── attachments/       # Directorio reservado para consolidados adicionales
```

## Reproducción del dossier y figura maestra

```bash
lualatex -interaction=nonstopmode -halt-on-error main.tex
lualatex -interaction=nonstopmode -halt-on-error main.tex
```

La fuente vectorial original se encuentra en [master_state_space_mimo.tex](figures/tikz/master_state_space_mimo.tex); seguir [PLAN.md](PLAN.md) para validaciones y modelos.

---

**Licencia:** [licencia publicada del Atlas (CERN-OHL-S-2.0)](https://github.com/alonsoalvaradohr/engineering-visual-atlas/blob/main/LICENSE). Este repositorio independiente no incorpora actualmente un archivo `LICENSE` propio; el enlace no amplía por sí mismo los permisos de reutilización.
