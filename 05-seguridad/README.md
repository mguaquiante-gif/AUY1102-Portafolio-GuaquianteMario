# Práctica 5: Seguridad en el pipeline (Guía 3.2.4)

## Qué hice

En mi fork del repositorio del curso activé Dependabot alerts, Secret scanning con Push protection y un workflow de CodeQL que analiza el código en cada push y en cada pull request.
Dependabot encontró 79 dependencias vulnerables (5 críticas) y CodeQL detectó 2 alertas en master: Code injection (Critical) y Clear-text logging (High).
Creé el ruleset `proteccion-master`, que exige resultados de CodeQL con umbral All antes de fusionar.
Para probarlo, subí en un pull request un endpoint con Reflected XSS: CodeQL lo marcó (High) y la fusión quedó bloqueada.
Lo corregí respondiendo JSON en lugar de HTML, la alerta pasó a Fixed y el PR se desbloqueó.
Por último exploré `needs` (un error de lint dejó el análisis de seguridad en *skipped*) y `continue-on-error`, que dejó el lint como aviso, antes de fusionar el PR con los 3 jobs en verde.

**Repositorio de la práctica:** [mguaquiante-gif/AUY1102-Pipeline](https://github.com/mguaquiante-gif/AUY1102-Pipeline) · [Pull request #1](https://github.com/mguaquiante-gif/AUY1102-Pipeline/pull/1) · [Historial de Actions](https://github.com/mguaquiante-gif/AUY1102-Pipeline/actions)

## Cómic

**El villano en el código**: 7 viñetas en estilo manga. El error es real: el endpoint con XSS que CodeQL detectó y que el ruleset bloqueó, más el primer ruleset con umbral *High or higher*, que cambié a *All*.

![Cómic: El villano en el código](comic/comic-seguridad.png)

## Evidencias

### Alertas encontradas

| Archivo | Qué muestra |
|---|---|
| [`00a-fork-forked-from.png`](evidencias/00a-fork-forked-from.png) | El fork en mi cuenta (*forked from* el repositorio del curso) |
| [`00b-overview-enabled.png`](evidencias/00b-overview-enabled.png) | Dependabot alerts, Code scanning alerts y Secret scanning alerts en *Enabled* |
| [`00c-dependabot-79-alertas.png`](evidencias/00c-dependabot-79-alertas.png) | 79 alertas abiertas de Dependabot, entre ellas inyecciones críticas en `handlebars` y `cross-spawn` |
| [`00d-code-scanning-2-alertas.png`](evidencias/00d-code-scanning-2-alertas.png) | Las 2 alertas de CodeQL en master: Code injection (Critical) y Clear-text logging (High) |

### La alerta y su corrección

| Archivo | Qué muestra |
|---|---|
| [`codigo/saludo-service-vulnerable.ts`](evidencias/codigo/saludo-service-vulnerable.ts) | El endpoint vulnerable: inserta `req.query.nombre` en el HTML |
| [`codigo/saludo-service-corregido.ts`](evidencias/codigo/saludo-service-corregido.ts) | La corrección: responde JSON ([commit `39aabfe`](https://github.com/mguaquiante-gif/AUY1102-Pipeline/commit/39aabfe)) |
| [`04-pr-bloqueado-merging-blocked.png`](evidencias/04-pr-bloqueado-merging-blocked.png) | El PR bloqueado: *1 high severity security vulnerability* |
| [`05a-files-changed-alerta-xss.png`](evidencias/05a-files-changed-alerta-xss.png) · [`05b`](evidencias/05b-files-changed-check-failure-xss.png) | La alerta Reflected cross-site scripting sobre `res.send(...)` |
| [`06a-pr-alerta-xss-fixed.png`](evidencias/06a-pr-alerta-xss-fixed.png) · [`06b`](evidencias/06b-pr-desbloqueado-checks-verde.png) | La alerta marcada como Fixed y el PR desbloqueado |

### Configuración

| Archivo | Qué muestra |
|---|---|
| [`codigo/codeql.yml`](evidencias/codigo/codeql.yml) | El workflow final: `push`, `pull_request`, jobs lint, test y analyze, `needs` y `continue-on-error` |
| [`01-umbral-any-push-protection.png`](evidencias/01-umbral-any-push-protection.png) | Umbral de alertas Any y Push protection activa |
| [`02a-ruleset-proteccion-master-activo.png`](evidencias/02a-ruleset-proteccion-master-activo.png) · [`02b`](evidencias/02b-ruleset-codeql-all.png) | El ruleset `proteccion-master` activo, con CodeQL en All / All |
| [`03-pr-checks-verde-pull-request.png`](evidencias/03-pr-checks-verde-pull-request.png) | CodeQL ejecutándose dentro del PR |

### Dependencias entre jobs y cierre

| Archivo | Qué muestra |
|---|---|
| [`07a-experimento-a-jobs-paralelo.png`](evidencias/07a-experimento-a-jobs-paralelo.png) | Jobs en paralelo: Lint en rojo, el resto en verde |
| [`07b-experimento-b-needs-skipped.png`](evidencias/07b-experimento-b-needs-skipped.png) · [`07c`](evidencias/07c-anotaciones-eslint.png) | Con `needs`, Lint falla y los demás quedan *skipped* |
| [`08-continue-on-error-verde.png`](evidencias/08-continue-on-error-verde.png) | Con `continue-on-error`, todo en verde |
| [`09a-master-merge-3-jobs-verde.png`](evidencias/09a-master-merge-3-jobs-verde.png) · [`09b`](evidencias/09b-pr-merged.png) · [`09c`](evidencias/09c-pr-merged-commits.png) | El PR fusionado y la ejecución en master con los 3 jobs en verde |

### Respuestas

[`respuestas-analisis.md`](evidencias/respuestas-analisis.md): preguntas de análisis de la Etapa 6 y reflexiones de las Etapas 7 y 8.
