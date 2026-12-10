# Gantt_AKI

Proyecto para gestionar cronogramas y planificación de actividades con enfoque en AKI.

## Descripción

Este repositorio está pensado para documentar, organizar y compartir información relacionada con la planificación de tareas, seguimiento de hitos y visualización de cronogramas tipo Gantt.

## Objetivo

- Centralizar información de actividades y fechas.
- Facilitar la coordinación de trabajo.
- Presentar avances de forma clara y visual.

## Estructura sugerida

```text
Gantt_AKI/
├── README.md
├── docs/
│   └── planificacion.md
├── data/
│   └── tareas.csv
├── scripts/
│   └── generar_gantt.py
└── assets/
    └── gantt.png
```

## Uso

1. Revisar la planificación en `docs/planificacion.md`.
2. Actualizar la información de tareas en `data/tareas.csv`.
3. Ejecutar scripts de apoyo para generar gráficos o reportes.

## Páginas publicadas

- `index.html` — contenedor con pestañas (**AKITO** | **Prosone**). Abre `#akito` o `#prosone`.
- `akito.html` — Gantt del roadmap AKITO (antes era `index.html`; se publica desde `claude/gantt-aki.html` del proyecto).
- `prosone.html` — Gantt de US y Problemas con tag AKI del board Prosone (foto de Azure DevOps entre `/*__PROSONE_DATA_START__*/` y `/*__PROSONE_DATA_END__*/`).

## Estado

En desarrollo.

## Licencia

Este proyecto se distribuye bajo una licencia abierta. Ajusta según tus necesidades.
