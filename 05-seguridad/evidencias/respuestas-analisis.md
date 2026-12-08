# Guía 3.2.4: respuestas de análisis y reflexión

Repositorio de la práctica: [mguaquiante-gif/AUY1102-Pipeline](https://github.com/mguaquiante-gif/AUY1102-Pipeline) (fork del repositorio del curso).
Pull request de la práctica: [#1 ci: ejecuta CodeQL en pull requests](https://github.com/mguaquiante-gif/AUY1102-Pipeline/pull/1).

## Etapa 6: evaluación de resultados

**1. ¿Cuántas alertas de Code scanning tiene master y cuál es la de mayor severidad?**
Master tiene 2 alertas abiertas. La de mayor severidad es **Code injection (Critical)** en `src/quality/insecure-1-object.ts:21`. La otra es **Clear-text logging of sensitive information (High)** en `src/quality/insecure-2-object.ts:32`.

**2. En la alerta Code injection, ¿cuál es la fuente (source) y cuál el destino (sink)?**
La fuente es `req.body.username`, el valor que envía el usuario en el formulario. El destino es `pug.compile(template)`: el texto del usuario se inserta en una plantilla Pug que luego se compila y ejecuta como código. Un atacante podría enviar una expresión como `#{global.process.exit(1)}` y ejecutar código en el servidor.

**3. ¿Qué recomienda CodeQL para corregirla?**
No incluir datos del usuario en expresiones que se evalúan dinámicamente. Si es inevitable, aplicar un escape adecuado al contexto. En este caso, la plantilla debe ser fija y el nombre del usuario debe pasarse como variable al renderizar (por ejemplo `pug.compile(plantillaFija)({ username: input })`), para que Pug lo trate como dato y no como código.

**4. Una alerta de Dependabot.**
- Paquete: `handlebars`
- Identificador: GHSA-p8wg-vrv2-v86f (CVE-2026-106445)
- Severidad: Critical
- Problema: inyección de JavaScript mediante una omisión en la verificación de propiedades.
- Versiones vulnerables: desde 3.0.0 hasta 4.7.9. Se corrige en la **4.7.10**.

En total, Dependabot reportó 79 alertas: 5 críticas, 43 altas, 26 medias y 5 bajas.

**5. ¿Por qué Secret scanning muestra "No secrets found" si `credentials.yml` contiene un token?**
- **Secreto heredado del repositorio original.** El token se subió en 2024 al repositorio del curso, no a este fork. Secret scanning genera alertas en el repositorio donde se detecta el secreto, y no siempre crea alertas en un fork para secretos que ya estaban en el historial del repositorio original.
- **Token revocado o caducado.** GitHub avisa al proveedor (en este caso, al propio GitHub) cuando detecta un token en un repositorio público. El proveedor lo revoca, y un token inválido no siempre genera una alerta visible.

Si un token real llega a publicarse:
1. **Revocarlo** de inmediato en la configuración del proveedor.
2. **Rotarlo:** crear uno nuevo y guardarlo como secreto del repositorio (Settings > Secrets), nunca en un archivo.
3. **Limpiar el historial** con `git filter-repo` o BFG, porque borrar el archivo en un commit nuevo no lo elimina de los commits anteriores.
4. Revisar los registros de acceso para comprobar si alguien lo usó.

En esta práctica activé **Push protection** para que GitHub rechace un push que contenga un secreto.

**6. ¿Qué diferencia práctica hay entre el evento push y el evento pull_request?**
Con `push`, CodeQL analiza el código después de que llegó a master: si hay una vulnerabilidad, ya está integrada. Con `pull_request`, el análisis corre sobre la propuesta antes de integrarla. Junto con el ruleset `proteccion-master`, el PR con el XSS quedó bloqueado y no se pudo fusionar hasta corregirlo. Además, el check del PR solo evalúa las alertas **nuevas** que introduce el PR: las 2 alertas antiguas de `src/quality` no lo bloquearon.

## Etapa 7: dependencias entre jobs (needs)

| Experimento | Resultado observado | Ejecución |
|---|---|---|
| A: sin `needs` | Los 3 jobs partieron al mismo tiempo. Lint falló con 12 problemas de ESLint (11 errores y 1 advertencia); Unit tests y Analyze terminaron en verde. La ejecución completa quedó en rojo. | [Run 47960196976](https://github.com/mguaquiante-gif/AUY1102-Pipeline/actions/runs/47960196976) |
| B: con `needs` | Lint falló y Unit tests y Analyze quedaron **skipped**. El PR quedó bloqueado esperando los resultados de CodeQL. | [Run 47960418051](https://github.com/mguaquiante-gif/AUY1102-Pipeline/actions/runs/47960418051) |

**Reflexión:** no es deseable que un error de formato impida el análisis de seguridad. Un problema de estilo no es urgente, mientras que dejar código sin analizar sí es un riesgo.

## Etapa 8: continue-on-error

Con `continue-on-error: true` en el paso *Run ESLint*, el job Lint quedó en verde aunque ESLint encontró errores. Unit tests y Analyze se ejecutaron en orden y el PR se pudo fusionar ([Run 47960588739](https://github.com/mguaquiante-gif/AUY1102-Pipeline/actions/runs/47960588739)). Después del merge, la ejecución en master terminó en verde con los 3 jobs ([Run 47960989983](https://github.com/mguaquiante-gif/AUY1102-Pipeline/actions/runs/47960989983)).

**¿Error tolerado a nivel de paso o de job?**
- A nivel de **paso**, el job aparece en verde y el problema de estilo queda escondido dentro del log.
- A nivel de **job**, el job Lint aparece en rojo y el PR muestra un check fallido, aunque la ejecución siga.

Tolerarlo a nivel de job comunica mejor al equipo que hay un problema pendiente.

**¿Qué estrategia conviene en cada caso?** Para una verificación de **estilo** sirve `continue-on-error`: informa sin detener el pipeline. Para una de **seguridad** conviene `if: ${{ !cancelled() }}` en el job `analyze`, para que el análisis corra aunque fallen sus dependencias y nunca se omita.

**Prueba inestable (flaky test):** con `needs`, una prueba que falla al azar puede impedir el análisis de seguridad, y un cambio vulnerable podría quedar sin revisar. Para evitarlo:
- desacoplar `analyze` de los tests (o usar `if: ${{ !cancelled() }}`);
- corregir la prueba inestable, por ejemplo fijando la semilla del generador aleatorio;
- como medida temporal, reintentar automáticamente las pruebas fallidas.
