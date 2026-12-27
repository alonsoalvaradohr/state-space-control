# State-Space Control

**Espacio de estados MIMO/SISO · arquitectura universal**

**Estado:** Dossier y lámina SS-01 publicados; revisión final pendiente. · `TATTO-04`

[Atlas de ingeniería visual](https://github.com/alonsoalvaradohr/engineering-visual-atlas) · [Objetivo](GOAL.md) · [Plan](PLAN.md)

[![Lámina autónoma SS-01: diagrama universal de espacio de estados](figures/tikz/SS-01/ss01_state_space.png)](figures/tikz/SS-01/ss01_state_space.pdf)

[Dossier PDF](main.pdf) · [Lámina SS-01](figures/tikz/SS-01/ss01_state_space.pdf) · [Fuente LaTeX de la lámina](figures/tikz/SS-01/ss01_state_space.tex)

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

## Reproducir la lámina SS-01

```bash
cd figures/tikz/SS-01
lualatex -interaction=nonstopmode -halt-on-error ss01_state_space.tex
```

Para el dossier, compilar `main.tex` desde la raíz y seguir las instrucciones de [PLAN.md](PLAN.md) y de los modelos.

---

**Licencia:** [licencia publicada del Atlas (CERN-OHL-S-2.0)](https://github.com/alonsoalvaradohr/engineering-visual-atlas/blob/main/LICENSE). Este repositorio independiente no incorpora actualmente un archivo `LICENSE` propio; el enlace no amplía por sí mismo los permisos de reutilización.
