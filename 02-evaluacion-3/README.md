# Práctica 2: Evaluación 3, pipeline CI/CD con despliegue en GitHub Pages

## Qué hice

En pareja con Juan Pablo Carvajal armamos un pipeline de GitHub Actions para el "Servicio de reservas del laboratorio", una página web con una calculadora en Python como código de prueba.
El pipeline tiene tres jobs: `pruebas` con pytest, `seguridad` con CodeQL (`security-extended`) y `despliegue`, que publica la carpeta `site` en GitHub Pages y deja un registro DORA con la hora del commit y la de publicación.
Completamos los dos TODO de la pauta. Agregamos el evento `pull_request` para `main` y usamos `needs: [pruebas, seguridad]`, así el despliegue solo parte si las pruebas y el análisis terminan bien.
Las dos primeras ejecuciones fallaron sin correr ningún job: la clave `despliegue:` quedó repetida dentro del propio job y el YAML no era válido. Al quitar la línea duplicada, el pipeline quedó en verde.
Después publicamos la versión 2 en la rama `feature/version-2`, introdujimos un error en `sumar`, lo corregimos y fusionamos el PR #1. En el PR, el despliegue aparece como *skipped* porque solo se publica desde `main`.

**Repositorio de la evaluación:** [jucarvajalg-jpg/AUY1102-EP3-ju.carvajalg-jpg-ma.guaquiante](https://github.com/jucarvajalg-jpg/AUY1102-EP3-ju.carvajalg-jpg-ma.guaquiante) · [Sitio publicado](https://jucarvajalg-jpg.github.io/AUY1102-EP3-ju.carvajalg-jpg-ma.guaquiante/) · [PR #1](https://github.com/jucarvajalg-jpg/AUY1102-EP3-ju.carvajalg-jpg-ma.guaquiante/pull/1)

## Cómic

**El despliegue que no arrancaba**: 7 viñetas en estilo manga. El error es real: la clave `despliegue:` repetida dejó el YAML inválido y las dos primeras ejecuciones fallaron sin correr ningún job.

![Cómic: El despliegue que no arrancaba](comic/comic-evaluacion-3.png)

## Evidencias

### Código

| Archivo | Qué contiene |
|---|---|
| [`codigo/pipeline.yml`](evidencias/codigo/pipeline.yml) | El pipeline final: pruebas, CodeQL y despliegue con registro DORA |
| [`codigo/pipeline-con-error.yml`](evidencias/codigo/pipeline-con-error.yml) | La versión con la clave `despliegue:` duplicada, que hizo fallar las dos primeras ejecuciones |
| [`codigo/calculadora.py`](evidencias/codigo/calculadora.py) · [`codigo/test_calculadora.py`](evidencias/codigo/test_calculadora.py) | El código probado y sus 5 pruebas |
| [`codigo/requirements.txt`](evidencias/codigo/requirements.txt) | Dependencias antiguas a propósito, para que Dependabot las detecte |
| [`codigo/site/index.html`](evidencias/codigo/site/index.html) | La página publicada (versión 2) |
| [`EP3-informe-pipeline.pdf`](evidencias/EP3-informe-pipeline.pdf) | El informe entregado en la evaluación |

### Historial de ejecuciones

| Ejecución | Commit | Evento | Resultado |
|---|---|---|---|
| [46032851746](https://github.com/jucarvajalg-jpg/AUY1102-EP3-ju.carvajalg-jpg-ma.guaquiante/actions/runs/46032851746) | feat: Publica reservas version 1 | push | ❌ YAML inválido |
| [46034171500](https://github.com/jucarvajalg-jpg/AUY1102-EP3-ju.carvajalg-jpg-ma.guaquiante/actions/runs/46034171500) | feat: publica reservas version 1 | push | ❌ YAML inválido |
| [46034409451](https://github.com/jucarvajalg-jpg/AUY1102-EP3-ju.carvajalg-jpg-ma.guaquiante/actions/runs/46034409451) | feat: publica reservas version 1 | push | ✅ pruebas, CodeQL y despliegue |
| [46038080178](https://github.com/jucarvajalg-jpg/AUY1102-EP3-ju.carvajalg-jpg-ma.guaquiante/actions/runs/46038080178) | feat: version 2 con error | pull_request | ✅ despliegue *skipped* |
| [46039813470](https://github.com/jucarvajalg-jpg/AUY1102-EP3-ju.carvajalg-jpg-ma.guaquiante/actions/runs/46039813470) | fix: corrige sumar | pull_request | ✅ despliegue *skipped* |
| [46040581267](https://github.com/jucarvajalg-jpg/AUY1102-EP3-ju.carvajalg-jpg-ma.guaquiante/actions/runs/46040581267) | Merge pull request #1 | push | ✅ versión 2 publicada |

### Capturas

| Captura | Qué muestra |
|---|---|
| [`01-actions-historial-rojo-y-verde`](evidencias/capturas/01-actions-historial-rojo-y-verde.png) | Las 7 ejecuciones: las dos fallidas del inicio y las siguientes en verde |
| [`02-ejecucion-roja-yaml-invalido`](evidencias/capturas/02-ejecucion-roja-yaml-invalido.png) | El error: *Invalid workflow file*, `Unexpected value 'despliegue'` en la línea 56 |
| [`03-ejecucion-verde-despliegue-dora`](evidencias/capturas/03-ejecucion-verde-despliegue-dora.png) | Pruebas y CodeQL en verde, el despliegue después y el registro DORA de la publicación |
| [`04-pr-1-merged`](evidencias/capturas/04-pr-1-merged.png) | El PR #1 fusionado, con sus 3 commits y los checks aprobados |
| [`05-sitio-publicado-version-2`](evidencias/capturas/05-sitio-publicado-version-2.png) | El sitio en GitHub Pages con la versión 2 y la reserva confirmada |
