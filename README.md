# AUY1102-Portafolio-GuaquianteMario

**Estudiante:** Mario Enrique Guaquiante Barahona
**Asignatura:** Ciclo de Vida del Software (AUY1102), Duoc UC
**Examen transversal:** portafolio del semestre en GitHub, contado en cómic

## Presentación

Este repositorio reúne las cinco prácticas que hice este semestre en Ciclo de Vida del Software. Cada una está contada como un cómic de 6 a 8 viñetas: qué problema había, qué hice, qué herramienta usé, qué falló y cómo lo resolví. Junto a cada cómic están las evidencias técnicas que prueban el trabajo: código, archivos de configuración y capturas reales. El recorrido va desde las pruebas unitarias y el análisis de calidad hasta la integración continua con GitHub Actions, la medición del desempeño de entrega con métricas DORA y la seguridad del pipeline con CodeQL, Dependabot y Secret scanning.

## Índice

| N° | Práctica | Qué hice | Cómic |
|---|---|---|---|
| 1 | [Evaluación 2: pruebas y calidad](01-evaluacion-2/) | Pruebas unitarias, Flake8, Bandit, pip-audit y pruebas de carga sobre BiblioTech | <a href="01-evaluacion-2/"><img src="01-evaluacion-2/comic/miniatura.png" width="160" alt="Cómic 1"></a> |
| 2 | [Evaluación 3: pipeline CI/CD](02-evaluacion-3/) | Pipeline con pruebas, CodeQL y despliegue en GitHub Pages | <a href="02-evaluacion-3/"><img src="02-evaluacion-3/comic/miniatura.png" width="160" alt="Cómic 2"></a> |
| 3 | [Pipeline con GitHub Actions](03-pipeline-github-actions/) | Workflow de integración continua que se activa con cada push y pull request | <a href="03-pipeline-github-actions/"><img src="03-pipeline-github-actions/comic/miniatura.png" width="160" alt="Cómic 3"></a> |
| 4 | [Métricas DORA](04-metricas-dora/) | Medición de las cuatro métricas DORA sobre el historial del pipeline | <a href="04-metricas-dora/"><img src="04-metricas-dora/comic/miniatura.png" width="160" alt="Cómic 4"></a> |
| 5 | [Seguridad en el pipeline](05-seguridad/) | Análisis con CodeQL, Dependabot y Secret scanning (Guía 3.2.4) | <a href="05-seguridad/"><img src="05-seguridad/comic/miniatura.png" width="160" alt="Cómic 5"></a> |

## Estructura

```
AUY1102-Portafolio-GuaquianteMario/
├── README.md                     ← esta portada
├── 01-evaluacion-2/
│   ├── README.md                 ← resumen de la práctica
│   ├── comic/                    ← el cómic (PNG o PDF)
│   └── evidencias/               ← código, capturas y archivos
├── 02-evaluacion-3/
├── 03-pipeline-github-actions/
├── 04-metricas-dora/
└── 05-seguridad/
```

## Forma de trabajo

- Una rama por práctica (`practica/01-evaluacion-2`, `practica/02-evaluacion-3`, …), fusionada a `main` con un pull request.
- Commits pequeños con mensajes del tipo `feat:`, `docs:` o `fix:`.
- Versión final etiquetada con SemVer: `v1.0.0`.

## Uso de inteligencia artificial

Usé **Claude** (Anthropic), un asistente de inteligencia artificial, para:

- **Ilustrar los cómics.** Los personajes, el estilo manga y la diagramación de las viñetas se generaron con IA a partir del guion de cada práctica.
- **Redactar y ordenar.** La IA me ayudó a escribir los README y a organizar el repositorio: ramas, commits y pull requests.

Las capturas de pantalla, el código, las ejecuciones de GitHub Actions y los resultados son reales. Vienen de mis repositorios y de los que trabajé en pareja con Juan Pablo Carvajal. Los errores que muestra cada cómic ocurrieron de verdad durante las prácticas.
