# Práctica 1: Evaluación 2, pruebas unitarias y calidad (BiblioTech)

## Qué hice

En pareja con Juan Pablo Carvajal revisamos la calidad de BiblioTech, un sistema en Python para préstamos, multas y usuarios de una biblioteca.
Ejecutamos pytest como línea base (4 pruebas fallaban), encontramos el defecto del ISBN con dígito verificador 0 en `catalogo.py` y lo corregimos hasta dejar las pruebas en verde.
Escribimos pruebas nuevas para multas y devoluciones (días negativos, periodo de gracia docente, tope de multa, devoluciones que caen en fin de semana). Primero quedaron en rojo y las dejamos en verde al corregir el código.
Con Flake8 limpiamos el estilo, con Bandit corregimos inyección SQL, `eval`, `os.system` y MD5, y con pip-audit actualizamos `requests`, `urllib3` y `jinja2`, que sumaban 36 vulnerabilidades.
Al final, un pipeline de GitHub Actions corre las cuatro puertas de calidad en cada push.
Sin estas pruebas, un ISBN válido terminado en 0 se habría rechazado en producción y un docente podría haber recibido una multa negativa.

**Repositorio de la evaluación:** [jucarvajalg-jpg/auy1102-ep2-Carvajal-Guaquiante_2](https://github.com/jucarvajalg-jpg/auy1102-ep2-Carvajal-Guaquiante_2) · [Ejecución en verde del pipeline](https://github.com/jucarvajalg-jpg/auy1102-ep2-Carvajal-Guaquiante_2/actions/runs/39053414367/job/117456428004)

> **Nota sobre la pauta:** la pauta del portafolio describe la Evaluación 2 como pruebas unitarias sobre el repositorio AUY1102-Pipeline. Nuestra Evaluación Parcial 2 se hizo sobre el proyecto BiblioTech ([parcial_II_ciclo_vida_software](https://github.com/jcmolinad/parcial_II_ciclo_vida_software)), que también se centra en pruebas unitarias en rojo y en verde. Presento ese trabajo porque es el que realmente entregamos y nos evaluaron.

## Cómic

**El ISBN que terminaba en cero**: 7 viñetas en estilo manga. El error es real: `validar_isbn13` rechazaba los ISBN válidos con dígito verificador 0, porque el cálculo daba 10 en vez de 0. Se corrigió aplicando módulo 10 al final.

![Cómic: El ISBN que terminaba en cero](comic/comic-evaluacion-2.png)

## Evidencias

### Archivos de prueba

| Archivo | Qué contiene |
|---|---|
| [`codigo/tests/test_catalogo.py`](evidencias/codigo/tests/test_catalogo.py) | Pruebas del ISBN, incluido el caso con dígito verificador 0 |
| [`codigo/tests/test_multas.py`](evidencias/codigo/tests/test_multas.py) | Pruebas agregadas: días negativos, sin atraso, gracia docente y tope de multa |
| [`codigo/tests/test_devolucion.py`](evidencias/codigo/tests/test_devolucion.py) | Pruebas agregadas: devoluciones que caen en sábado o domingo y tipo de usuario inválido |
| [`codigo/tests/test_usuarios.py`](evidencias/codigo/tests/test_usuarios.py) | Pruebas de seguridad: inyección SQL y nombres con comilla simple |
| [`codigo/workflow/calidad.yml`](evidencias/codigo/workflow/calidad.yml) | Pipeline con pytest, Flake8, Bandit y pip-audit |
| [`EP2-informe-de-calidad.pdf`](evidencias/EP2-informe-de-calidad.pdf) · [`INFORME-calidad.md`](evidencias/INFORME-calidad.md) | El informe de calidad entregado |

### Pruebas en rojo y en verde

| Captura | Qué muestra |
|---|---|
| [`01-pytest-linea-base-4-failed`](evidencias/capturas/01-pytest-linea-base-4-failed.png) | Línea base: 4 pruebas fallando |
| [`02a-test-catalogo-rojo`](evidencias/capturas/02a-test-catalogo-rojo.png) → [`02b-catalogo-codigo-corregido`](evidencias/capturas/02b-catalogo-codigo-corregido.png) → [`02c-test-catalogo-verde`](evidencias/capturas/02c-test-catalogo-verde.png) | El defecto del ISBN: en rojo, corregido y en verde (9 passed) |
| [`03a-test-multas-pruebas-agregadas`](evidencias/capturas/03a-test-multas-pruebas-agregadas.png) → [`03b-test-multas-rojo`](evidencias/capturas/03b-test-multas-rojo.png) → [`03c-test-multas-verde`](evidencias/capturas/03c-test-multas-verde.png) | Las pruebas nuevas de multas: escritas, en rojo y en verde (7 passed) |
| [`04a-test-devolucion-pruebas-agregadas`](evidencias/capturas/04a-test-devolucion-pruebas-agregadas.png) → [`04b-test-devolucion-verde`](evidencias/capturas/04b-test-devolucion-verde.png) | Las pruebas de devoluciones en verde (6 passed) |

### Análisis estático, seguridad y pipeline

| Captura | Qué muestra |
|---|---|
| [`05a-flake8-errores`](evidencias/capturas/05a-flake8-errores.png) → [`05b-flake8-cero`](evidencias/capturas/05b-flake8-cero.png) | Flake8: de 9 errores a 0 |
| [`06a-bandit-hallazgos`](evidencias/capturas/06a-bandit-hallazgos.png) → [`06b-bandit-sin-hallazgos`](evidencias/capturas/06b-bandit-sin-hallazgos.png) | Bandit: de los hallazgos a *No issues identified* |
| [`06c-pruebas-seguridad-sql`](evidencias/capturas/06c-pruebas-seguridad-sql.png) | Las pruebas de inyección SQL |
| [`07a-pip-audit-36-vulnerabilidades`](evidencias/capturas/07a-pip-audit-36-vulnerabilidades.png) → [`07b-requirements-actualizado`](evidencias/capturas/07b-requirements-actualizado.png) → [`07c-pip-audit-sin-vulnerabilidades`](evidencias/capturas/07c-pip-audit-sin-vulnerabilidades.png) | pip-audit: 36 vulnerabilidades, dependencias actualizadas, 0 vulnerabilidades |
| [`08a-calidad-yml`](evidencias/capturas/08a-calidad-yml.png) → [`08b-pipeline-calidad-verde`](evidencias/capturas/08b-pipeline-calidad-verde.png) | El pipeline de calidad y su ejecución en verde |

Las capturas provienen del informe de calidad entregado en la evaluación.
