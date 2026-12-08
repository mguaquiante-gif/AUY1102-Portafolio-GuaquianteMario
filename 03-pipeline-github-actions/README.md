# Práctica 3: Pipeline con GitHub Actions

## Qué hice

Configuré un workflow de integración continua en GitHub Actions para una calculadora en Python con pruebas en pytest.
El workflow se activa con cada `push` y cada `pull_request` a `main`, y corre las pruebas en Ubuntu, Windows y macOS con una matriz.
Agregué la función `potencia` en una rama y la integré con un pull request: los 3 checks quedaron en verde (6 passed).
Después rompí `sumar` a propósito y el pipeline se puso en rojo con `FAILED test_sumar - assert -1 == 5`.
Al corregir cometí un segundo error (cambié `restar` en vez de `sumar`) y el pipeline lo volvió a frenar; con la corrección final quedó en verde.
Así comprobé que el CI funciona como un guardia automático: ningún cambio roto pasa sin que alguien se entere.

**Repositorio donde se ejecuta el workflow:** [mguaquiante-gif/practica-cicd](https://github.com/mguaquiante-gif/practica-cicd) · [Historial de Actions](https://github.com/mguaquiante-gif/practica-cicd/actions)

## Cómic

**El guardia automático**: 7 viñetas en estilo manga. El error del cómic es real: la ejecución en rojo de `test_sumar` y el segundo error, cuando corregí `restar` en vez de `sumar`.

![Cómic: El guardia automático](comic/comic-pipeline-github-actions.png)

## Evidencias

| Archivo | Qué muestra |
|---|---|
| [`codigo/pull_request.yml`](evidencias/codigo/pull_request.yml) | El workflow: disparadores `push` y `pull_request`, matriz de 3 sistemas operativos y los pasos |
| [`codigo/calculadora.py`](evidencias/codigo/calculadora.py) · [`codigo/test_calculadora.py`](evidencias/codigo/test_calculadora.py) | El código probado y sus 6 pruebas |
| [`01-actions-historial.png`](evidencias/01-actions-historial.png) | Historial de ejecuciones en verde y en rojo, por push y por pull request |
| [`02-pr-checks-verde-merged.png`](evidencias/02-pr-checks-verde-merged.png) | [Pull request #1](https://github.com/mguaquiante-gif/practica-cicd/pull/1) fusionado con 3 checks aprobados |
| [`03-ejecucion-roja-failed.png`](evidencias/03-ejecucion-roja-failed.png) | [Ejecución fallida](https://github.com/mguaquiante-gif/practica-cicd/actions/runs/47950658868): `FAILED test_sumar` |
| [`04-ejecucion-verde-6-passed.png`](evidencias/04-ejecucion-verde-6-passed.png) | [Ejecución corregida](https://github.com/mguaquiante-gif/practica-cicd/actions/runs/47950880721): 6 passed |
