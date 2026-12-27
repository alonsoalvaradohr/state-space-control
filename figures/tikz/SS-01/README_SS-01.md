# SS-01 - Diagrama genérico de espacio de estados

## Convenciones de señales

- Las flechas muestran el sentido de cada señal; los trazos usan rutas ortogonales.
- La señal de entrada `u` se bifurca hacia `B` y `D`.
- El estado `x` se bifurca hacia `A` (realimentación interna de la dinámica) y `C` (rama de salida).
- Los sumadores muestran por separado las contribuciones `Ax` y `Bu`, y las contribuciones `Cx` y `Du`.
- El banco `1/s` representa `n` integradores ideales. La condición inicial se indica como `x(0)=x_0`.

## Dimensiones

| Elemento | Dimensión |
| --- | --- |
| `x`, `dot{x}`, `x_0` | `n x 1`, pertenecen a `R^n` |
| `u` | `m x 1`, pertenece a `R^m` |
| `y` | `p x 1`, pertenece a `R^p` |
| `A` | `n x n` |
| `B` | `n x m` |
| `C` | `p x n` |
| `D` | `p x m` |

## Supuestos y alcance

Se supone un sistema lineal, invariante en el tiempo y continuo, con matrices de dimensiones compatibles. No se asignan valores numéricos a las matrices. El criterio general de estabilidad continua mostrado es que todos los autovalores de `A` tengan parte real estrictamente negativa: `Re(lambda_i(A)) < 0`. Como no se proporciona una matriz `A`, el diagrama no clasifica un sistema particular ni afirma controlabilidad u observabilidad.
