# Portal de Horarios y Estadísticas de Loterías Dominicanas

Herramienta de referencia, de código abierto, para saber **a qué hora sortea cada lotería de República Dominicana**. Es una sola página estática (`index.html`), sin dependencias, sin servidor y sin rastreadores.

## Qué hace

- **Próximo sorteo.** Calcula cuál es el siguiente sorteo y cuánto falta, con la hora de República Dominicana (UTC−4, sin horario de verano).
- **Guía de horarios.** Tabla de la Lotería Nacional, Leidsa, Loteka y Loto Real, con filtro por lotería.
- **Conversión de hora.** Muestra cada sorteo en hora de Nueva York/Florida, Puerto Rico o Madrid, con el cambio de invierno y verano ya aplicado.
- **Estadística básica.** Probabilidades de quiniela, palé y tripleta, con la cuenta que las explica.

## Qué no hace

No publica resultados, no vende jugadas y no da pronósticos. Para los números del día, el proyecto remite a un portal informativo independiente: **[https://loteriasdominiicanas.com](https://loteriasdominiicanas.com/)**.

## Horarios incluidos

| Lotería | Sorteos principales | Hora (RD) |
|---|---|---|
| Loto Real | Quiniela, Loto Pool, Nueva Yol Real | 12:55 p. m. |
| Loteka | Quiniela Loteka Día | 1:30 p. m. |
| Lotería Nacional | Gana Más, Juega Más Pega Más | 2:30 p. m. |
| Loteka | Mega Decenas, Mega Chances, Toca 3 | 7:55 p. m. |
| Loto Real | Lotería Real Noche, Loto Pool Noche | 8:00 p. m. |
| Leidsa | Quiniela Palé, Loto Pool, Super Kino TV | 8:55 p. m. (domingo 3:55 p. m.) |
| Lotería Nacional | Quiniela de la noche | 9:00 p. m. (domingo 6:00 p. m.) |

Los horarios pueden cambiar en feriados y sorteos especiales. La fuente oficial de cada resultado es siempre el operador: [Lotería Nacional](https://loterianacional.gob.do/), [Leidsa](https://www.leidsa.com/), [Loteka](https://loteka.com.do/) y [Loto Real](https://lotoreal.com.do/).

## Cómo usarlo

1. Descarga `index.html` y ábrelo en cualquier navegador. No necesita instalación.
2. Para publicarlo, activa GitHub Pages en este repositorio (Settings → Pages → rama `main`, carpeta raíz).

## Cómo corregir un horario

Todos los sorteos están en la lista `SORTEOS`, al inicio del `<script>` de `index.html`. Cada entrada tiene la lotería (`op`), el nombre (`n`), los días (`d`, donde 0 es domingo) y la hora dominicana (`h`, `m`). Cambia el valor, comprueba la tabla en el navegador y abre un *pull request* indicando la fuente del cambio.

## Aviso

Proyecto independiente, sin vínculo con ninguna lotería. La información es de referencia y no sustituye a la del operador. Los juegos de azar son para mayores de 18 años.

## Licencia

MIT. Puedes usar, copiar y modificar el código libremente, manteniendo este aviso.
