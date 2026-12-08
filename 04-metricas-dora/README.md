# Práctica 4: Métricas DORA

## Qué hice

Publiqué un sitio de reservas con GitHub Actions y GitHub Pages, e hice dos publicaciones: la Versión 1 (D1) y la Versión 2 (D2). En ambas comprobé que el botón Reservar mostraba "Reserva confirmada".
El workflow registró, para cada publicación, la hora del commit y la de publicación. Con esos datos completé `despliegues.csv` y ejecuté el workflow *Informe DORA*.
Calculé a mano las cuatro métricas y coincidieron con el informe: 2 publicaciones por día, lead time de 0,5 minutos, tasa de fallo de 0 % y tiempo de recuperación *No calculable* (no hubo incidentes, lo que no equivale a 0 minutos).
La recuperación y la tasa de fallo con incidentes las analicé con el caso ficticio del kit (25 % y 10 minutos).
Un detalle que casi me hace equivocar la ventana: hice los commits el 7 de diciembre en Chile, pero en UTC ya era el 8, así que la ventana correcta es del 8 al 9.
El equipo queda en nivel **élite** en las métricas medibles, con la salvedad de que dos publicaciones son una muestra muy pequeña.

**Repositorio:** [mguaquiante-gif/AUY1102-DORA](https://github.com/mguaquiante-gif/AUY1102-DORA) · **Sitio:** https://mguaquiante-gif.github.io/AUY1102-DORA/ · [Historial de Actions](https://github.com/mguaquiante-gif/AUY1102-DORA/actions)

## Métricas

| Métrica | Resultado | Nivel DORA |
|---|---|---|
| Frecuencia de despliegue | 2 por día | Élite |
| Lead time de cambios | 0,5 min (30 s) | Élite |
| Tasa de fallo de cambios | 0 % | Élite |
| Tiempo de recuperación | No calculable (sin incidentes) | Sin datos |

Cálculo, interpretación, acción de mejora y respuestas: [`metricas-dora.md`](evidencias/metricas-dora.md)

## Cómic

**El marcador del equipo**: 7 viñetas en estilo manga. El error del cómic es real: la ventana del informe tenía que ir en UTC, porque los commits del 7 de diciembre en Chile ya eran del 8 en UTC.

![Cómic: El marcador del equipo](comic/comic-metricas-dora.png)

## Evidencias

| Archivo | Qué muestra |
|---|---|
| [`datos/despliegues.csv`](evidencias/datos/despliegues.csv) | El registro real de las dos publicaciones |
| [`codigo/deploy.yml`](evidencias/codigo/deploy.yml) · [`codigo/metricas.yml`](evidencias/codigo/metricas.yml) | El workflow que publica y registra, y el que calcula el informe |
| [`00-actions-historial.png`](evidencias/00-actions-historial.png) | Historial de Actions: D1, D2 y el informe |
| [`01a-sitio-version-1-reserva-confirmada.png`](evidencias/01a-sitio-version-1-reserva-confirmada.png) · [`01b`](evidencias/01b-d1-summary-registro.png) | D1: sitio funcionando y registro de publicación |
| [`02a-sitio-version-2-reserva-confirmada.png`](evidencias/02a-sitio-version-2-reserva-confirmada.png) · [`02b`](evidencias/02b-d2-summary-registro.png) | D2: sitio funcionando y registro de publicación |
| [`03a-informe-datos-reales.png`](evidencias/03a-informe-datos-reales.png) | Informe DORA con los datos reales y la ventana UTC |
| [`03b-informe-caso-ficticio.png`](evidencias/03b-informe-caso-ficticio.png) | Informe DORA del caso ficticio (25 % y 10 min) |
