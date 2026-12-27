<div align="center">

# State-Space Control
### Arquitectura universal de espacio de estados MIMO/SISO y observador de Luenberger

[![Dossier](https://img.shields.io/badge/Dossier-24_paginas-005596?style=for-the-badge)](main.pdf)
[![LaTeX](https://img.shields.io/badge/LaTeX-TikZ-479A5F?style=for-the-badge&logo=latex)](figures/tikz/master_state_space_mimo.tex)
[![Python](https://img.shields.io/badge/Validacion-Python-3776AB?style=for-the-badge&logo=python)](simulations/python/)
[![MATLAB](https://img.shields.io/badge/Validacion-MATLAB-E1672A?style=for-the-badge)](simulations/matlab/)
[![Estado](https://img.shields.io/badge/Revision-final_pendiente-64748B?style=for-the-badge)](PLAN.md)

**Un marco simbólico y visual para representar plantas dinámicas, síntesis de control y estimación de estados.**

[Atlas de ingeniería](https://github.com/alonsoalvaradohr/engineering-visual-atlas) · [Objetivo](GOAL.md) · [Plan](PLAN.md) · [Dossier completo](main.pdf)

</div>

---

## Vista previa del esquema maestro

<div align="center">

[![Figura 3.1 original: control MIMO/SISO por realimentación de estados estimados y observador de Luenberger, caso D distinto de cero](docs/visual/main-p18-figure-3-1.png)](main.pdf#page=18)

*Figura 3.1, página 18 de 24: diagrama universal completo del dossier compilado original.*

[PDF vectorial](figures/tikz/master_state_space_mimo.pdf) · [Fuente TikZ](figures/tikz/master_state_space_mimo.tex) · [Capítulo de síntesis](chapters/03_control_observer_synthesis_body.tex)

</div>

---

## Propósito técnico

El espacio de estados integra la dinámica interna, las entradas y salidas de una planta lineal en un solo modelo. El dossier formaliza la arquitectura universal para sistemas SISO y MIMO, incluido el caso general de transmisión directa (D distinto de cero). Reúne la representación canónica, la evaluación de propiedades estructurales, la síntesis de control y observación y la validación computacional.

El diagrama original muestra el prefiltro, la realimentación de estados estimados, la planta física, el observador de Luenberger y las restricciones dimensionales; incluye la matriz aumentada, el principio de separación y los criterios de Kalman, PBH y gramianos.

## Arquitectura funcional

La siguiente navegación conceptual resume los subsistemas del esquema maestro; la especificación matemática exacta permanece en la Figura 3.1.

~~~mermaid
flowchart LR
    R["Referencia r"] --> N["Prefiltro N"]
    N --> CTRL["Ley de control: u = Nr − K x̂"]
    CTRL --> P["Planta física A, B, C, D"]
    P --> Y["Salida medida y"]
    CTRL --> O["Observador de Luenberger"]
    Y --> O
    O --> XH["Estado estimado x̂"]
    XH --> CTRL
    classDef c fill:#1e293b,stroke:#3b82f6,color:#f8fafc
    classDef p fill:#0f172a,stroke:#10b981,color:#f8fafc
    classDef o fill:#312e81,stroke:#a855f7,color:#f8fafc
    class CTRL,N c
    class P,Y p
    class O,XH o
~~~

| Capa | Evidencia documental |
| :--- | :--- |
| Formulación canónica | [Capítulo 1: representación y dimensiones](chapters/01_canonical_formulation_body.tex) |
| Propiedades estructurales | [Capítulo 2: controlabilidad, observabilidad y gramianos](chapters/02_structural_properties_body.tex) |
| Síntesis y observación | [Capítulo 3: control estimado y observador](chapters/03_control_observer_synthesis_body.tex) |
| Modelos computacionales | [Capítulo 4: validación MIMO/SISO](chapters/04_computational_validation_body.tex) |

---

## Validación computacional documentada

<div align="center">

[![Figura 4.1 original: seis paneles de validación agnóstica MIMO/SISO](figures/validation_mimo_plants.png)](main.pdf#page=21)

*Figura 4.1, página 21 de 24: seguimiento de las plantas, convergencia del observador, principio de separación y espectro del gramiano.*

</div>

| Motor | Fuente | Resultados publicados |
| :--- | :--- | :--- |
| Python (NumPy/SciPy) | [validate_state_space_mimo.py](simulations/python/validate_state_space_mimo.py) | [Métricas JSON](simulations/python/results_metrics.json) |
| MATLAB | [validate_state_space_mimo.m](simulations/matlab/validate_state_space_mimo.m) | [Métricas JSON](simulations/matlab/results_metrics_matlab.json) |

Se presenta la evidencia existente del dossier, incluido el caso degenerado de la Planta 4. Esta actualización de documentación no ejecuta simulaciones nuevas ni altera sus resultados.

## Estándares y reproducibilidad

| Área | Implementación descrita |
| :--- | :--- |
| Documento | LuaLaTeX modular, patrón wrapper + body, embebido ISO 32000-1 (embedfile) |
| Gráfica | TikZ monocromático, ruteo ortogonal y capas PGF; fuente vectorial autónoma |
| Modelos | Formulación simbólica; parámetros concretos confinados a los modelos de simulación |
| Verificación | Dos motores independientes documentados: Python/SciPy y MATLAB |

[Fuentes primarias y referencias](KnowledgeBase/CATALOG_PRIMARY_SOURCES.md) · [Teoría del modelo](KnowledgeBase/01_state_space_mimo_theory.md) · [Apéndice de gemelos digitales](appendices/A_digital_twins.tex)

## Estructura del proyecto

~~~text
state-space-control/
├── README.md
├── GOAL.md / PLAN.md                  # Alcance y criterios
├── KnowledgeBase/                     # Fuentes y teoría
├── preamble/                          # Macros y estilos
├── chapters/                          # Cuatro capítulos
├── appendices/                        # Modelos digitales
├── figures/tikz/                      # Fuentes y PDF vectorial
├── figures/validation_mimo_plants.png  # Figura de evidencia
├── docs/visual/                       # Vista del dossier
├── simulations/python/
├── simulations/matlab/
├── main.tex
└── main.pdf
~~~

## Inicio rápido

1. Compile el dossier desde la raíz con LuaLaTeX.

~~~bash
lualatex -interaction=nonstopmode -halt-on-error main.tex
lualatex -interaction=nonstopmode -halt-on-error main.tex
~~~

2. Compile o inspeccione la fuente vectorial original.

~~~bash
lualatex -interaction=nonstopmode -halt-on-error figures/tikz/master_state_space_mimo.tex
~~~

3. Consulte los scripts y requisitos de los dos motores de validación. Los resultados históricos están enlazados arriba; una corrida nueva requiere el entorno correspondiente.

## Estado y continuidad

- [x] Dossier original compilado y publicado: 24 páginas.
- [x] Diagrama maestro y evidencia de validación expuestos en la portada.
- [ ] Revisión final y aceptación integral del dossier conforme a [PLAN.md](PLAN.md).

<details>
<summary>Procedencia verificable de las figuras</summary>

La Figura 3.1 se rasterizó directamente de main.pdf, página física 18, a 260 dpi; únicamente se recortaron márgenes. Git blob del PDF original: 261979cd8e29421777b80bb46b62aa4d265ff180 (SHA-256: 830bac41a24844deccf3a097ba8759323963e5beba2c54fdab268520d1145a78). La Figura 4.1 usa sin cambios el PNG original del capítulo 4. No se alteraron ecuaciones, fuentes, simulaciones ni PDF.

</details>

---

## Contribuciones y comunidad

[Guía de contribución](CONTRIBUTING.md) · [Código de conducta](CODE_OF_CONDUCT.md) · [Citación del repositorio](CITATION.cff)

Las sugerencias y revisiones documentadas son bienvenidas mediante issues y pull requests. No se considera aceptado un cambio hasta satisfacer los criterios del proyecto.


**Referencias técnicas:** [catálogo de fuentes primarias](KnowledgeBase/CATALOG_PRIMARY_SOURCES.md) y [plan de validación](PLAN.md). Los estándares descritos son los documentados en el proyecto, no una certificación independiente.


## Licencia y citación

[Licencia CERN-OHL-S-2.0 del proyecto de referencia original](https://github.com/alonsoalvaradohr/linear-regulated-power-supply/blob/v1.0.0/LICENSE). Este repositorio no incorpora actualmente un archivo LICENSE propio; ese enlace no amplía los permisos de reutilización. Cite este repositorio y la revisión concreta del dossier al utilizar sus resultados.

<div align="center">
<sub>Alonso Alvarado Hernández · Ingeniería, documentación y reproducibilidad.</sub>
</div>
