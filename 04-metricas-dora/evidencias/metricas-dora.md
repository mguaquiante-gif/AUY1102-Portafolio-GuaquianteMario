# Métricas DORA: tabla, cálculo e interpretación

- **Repositorio:** [mguaquiante-gif/AUY1102-DORA](https://github.com/mguaquiante-gif/AUY1102-DORA)
- **Sitio publicado:** https://mguaquiante-gif.github.io/AUY1102-DORA/
- **Informe DORA:** [ejecución 47965491978](https://github.com/mguaquiante-gif/AUY1102-DORA/actions/runs/47965491978)

## 1. Datos: las dos publicaciones

Registro real del equipo ([`datos/despliegues.csv`](datos/despliegues.csv)), copiado del *Summary* de cada ejecución de *DORA Pages*:

| Publicación | Cambio | Commit (hora de Chile) | Commit (UTC) | Publicación (UTC) | ¿Falló? | Ejecución |
|---|---|---|---|---|---|---|
| D1 | Versión 1 | 07-12 22:40:12 -03:00 | 08-12 01:40:12 | 08-12 01:40:45 | No | [47964506157](https://github.com/mguaquiante-gif/AUY1102-DORA/actions/runs/47964506157) |
| D2 | Versión 2 | 07-12 22:46:06 -03:00 | 08-12 01:46:06 | 08-12 01:46:33 | No | [47965330855](https://github.com/mguaquiante-gif/AUY1102-DORA/actions/runs/47965330855) |

En ambas versiones comprobé en el navegador que el botón **Reservar** muestra **Reserva confirmada**.

**Ventana UTC:** desde `2026-12-08T00:00:00Z` (incluido) hasta `2026-12-09T00:00:00Z` (excluido), es decir, 1 día. Aunque en Chile los commits fueron el 7 de diciembre, en UTC las dos publicaciones caen el 8.

## 2. Cálculo manual

| Métrica | Fórmula | Cálculo | Resultado |
|---|---|---|---|
| Frecuencia de despliegue | publicaciones efectivas / días de la ventana | 2 / 1 | **2 por día** |
| Lead time de cambios | publicación − commit, promediado | D1: 01:40:45 − 01:40:12 = 33 s · D2: 01:46:33 − 01:46:06 = 27 s · (33 + 27) / 2 | **30 s = 0,50 min** |
| Tasa de fallo de cambios | publicaciones con incidente / publicaciones × 100 | 0 / 2 × 100 | **0 %** |
| Tiempo de recuperación | publicación correctiva − publicación fallida | No hubo incidentes | **No calculable** |

El cálculo manual coincide con la sección *Datos reales del equipo* del informe: 2,00 publicaciones por día, lead time promedio y mediano de 0,50 min, 0 % de fallas y recuperación *No calculable*.

## 3. Caso ficticio (datos/ejemplo.csv)

Este caso se usa para practicar el cálculo de las dos métricas que no se pueden medir con los datos reales.

| Métrica | Resultado | Por qué |
|---|---|---|
| Frecuencia | 4 por día | 4 publicaciones el 19-11-2026 |
| Lead time | 4,5 min de promedio (4 de mediana) | (4 + 6 + 4 + 4) / 4 |
| Tasa de fallo | **25 %** | La publicación 103 causó un incidente: 1 / 4 × 100 |
| Recuperación | **10 min** | La 104 corrige a la 103: 10:34 − 10:24 |

La publicación correctiva (104) también cuenta como publicación. Por eso el total es 4.

## 4. Nivel del equipo

| Métrica | Valor real | Referencia DORA para nivel **élite** | ¿Cumple? |
|---|---|---|---|
| Frecuencia de despliegue | 2 por día | A demanda, varias veces al día | ✅ |
| Lead time de cambios | 0,5 min | Menos de un día | ✅ |
| Tasa de fallo de cambios | 0 % | 0 % a 5 % | ✅ |
| Tiempo de recuperación | No calculable | Menos de una hora | — sin datos |

**Nivel alcanzado: élite**, con una salvedad importante. Las tres métricas que se pueden medir están en el rango élite, pero la muestra es de solo **2 publicaciones en una clase**:
- un 0 % de fallas describe lo observado y no garantiza que el sitio nunca falle;
- sin incidentes no se puede medir la capacidad de recuperación, y "No calculable" no es lo mismo que 0 minutos.

Con estos datos, el nivel describe esta práctica, no el desempeño habitual del equipo.

**Métrica más débil y acción concreta:** la más débil es el **tiempo de recuperación**, porque no hay forma de medirlo. Propongo agregar al workflow `deploy.yml` un paso de *smoke test* después de publicar: un `curl` al sitio que verifique que aparece la versión esperada y el botón Reservar, y que marque `failed=1` si falla. Así el incidente quedaría registrado automáticamente con su hora, y la recuperación se mediría con datos reales en vez de depender de que alguien revise el navegador. Para comprobar el efecto, repetiría el informe y vería que cada falla tiene su `recovery_of` y un tiempo de recuperación calculado.

## 5. Preguntas de la Etapa 5

**1. ¿Por qué la recuperación real es "No calculable" y la del caso ficticio es 10 minutos?**
La recuperación mide el tiempo entre una publicación que causó un incidente y la que lo corrige. En los datos reales, D1 y D2 funcionaron (`failed=0`), así que no hay ningún incidente que recuperar. En el caso ficticio, la publicación 103 falló a las 10:24 y la 104 la corrigió a las 10:34, lo que da 10 minutos. Poner 0 minutos sería decir que hubo un incidente y se recuperó al instante, y eso no ocurrió.

**2. ¿Por qué la duración de Actions no sustituye el intervalo entre commit y publicación?**
La duración del workflow solo mide cuánto tardó la máquina en construir y publicar: 30 s en D1 y 25 s en D2. El lead time empieza en el commit, e incluye la espera en la cola del runner y cualquier revisión o aprobación previa. En un equipo real, un cambio puede esperar horas o días en un pull request antes de que corra el pipeline, y esa espera es justamente lo que DORA quiere medir.

**3. ¿Qué información comunica mejor el informe y qué cambiaría para que sus tablas sean más claras?**
Comunica bien que los datos reales y el caso ficticio están separados, y que "No calculable" es distinto de 0. Para hacerlo más claro:
- agregaría una columna con el nivel DORA de cada métrica;
- mostraría el lead time de cada publicación, no solo el promedio;
- expresaría los tiempos cortos en segundos (0,50 min se lee mejor como 30 s);
- agregaría una fila con el total de publicaciones intentadas, para distinguirlas de las efectivas.

**4. ¿Qué mejora aplicaría al proceso de entrega y cómo comprobaría su efecto?**
Agregaría la verificación automática del sitio (*smoke test*) descrita en el punto 4, más una prueba que confirme que el botón Reservar responde. Hoy esa comprobación es manual, y si alguien la olvida, una publicación rota quedaría registrada como sana. Para comprobar el efecto, compararía varias semanas de informes antes y después: la tasa de fallo debería reflejar los incidentes reales, en lugar de un 0 % por falta de detección, y cada falla debería tener un tiempo de recuperación medido.
