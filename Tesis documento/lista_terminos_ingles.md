# Términos en inglés en la tesis (comentario 1 del Dr. Núñez)

Criterio: palabras en inglés dentro del texto corrido, subtítulos y
pies de figura/tabla. Excluidos: nombres de archivos, código, comandos
SCPI, nombres propios de productos o protocolos (Thorlabs, Python, Qt,
1-Wire, ESP32, DS18B20, Nd:YAG…) y bibliografía. Lo que ya va en
`\texttt` no se toca.

Todo lo de la tabla se marca con `\ingles{...}` (definida en `main.tex`,
equivale a `\textit{...}`).

## Términos en cursiva (82 apariciones nuevas)

| Término | Apariciones | Dónde |
|---|---:|---|
| hardware | 31 | resumen 1, cap. 1: 3, cap. 4: 19, cap. 5: 8 |
| software | 14 | resumen 2, cap. 3: 2, cap. 4: 8, cap. 5: 2 |
| bus / buses | 13 / 3 | resumen 1, cap. 3: 10, cap. 4: 4, pie de la fig. del módulo de temperatura 1 |
| firmware | 8 | cap. 3: 5, cap. 4: 3 |
| commit / commits | 2 / 4 | cap. 1: 1, cap. 4: 5 |
| worker | 3 | cap. 4 |
| trigger | 2 (+1 que ya estaba en cursiva, cap. 3) | cap. 4 |
| buffer | 1 | cap. 4 |
| stop | 1 | cap. 4 |

Etiquetas de la interfaz del láser y del osciloscopio que **ya iban en
cursiva** (21 apariciones) y ahora pasan por la misma macro (sin cambio visual):
`Sample` (5), `EO delay` (6), `Average` (3), `Adjustment` (1),
`E Adjust` (1), `Max` (1), `OFF` (1), `Output level` (1),
`Set cooling` (1).

## Dejados sin cursiva (decisión a confirmar)

| Término | Apariciones | Motivo |
|---|---:|---|
| bit / bits / byte(s) | 12 | unidades de información, aceptadas por la RAE; `\SI{12}{bits}` es una unidad |
| baud (`\SI{115200}{baud}`) | 1 | unidad |
| clic | 1 | aceptada por la RAE |
| 1-Wire | 6 | nombre del protocolo/bus de Maxim (nombre propio) |
| láser, sensor, monitoreo, serial | — | admitidas por la RAE |

Si el sinodal también quiere `bits` o `bytes` en cursiva, se aplica
la misma macro a esas 12 apariciones.

`suite` (2) se sustituyó por "conjunto de pruebas" (sin cursiva), a petición.
