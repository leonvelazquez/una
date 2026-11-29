# UNA

Una cosa a la vez. App de enfoque de León Velázquez. Menos ruido, más señal.

Spec: /mnt/chat_specific/spec-mvp-una-v1.md (v1, 29-nov-2026).

## Cómo funciona

1. UNA lee dos fuentes: el Kanban de IAs (localStorage del mismo origen, llave kanban-ias-v6) y los Compromisos DPT (data/tasks.json, después Notion API).
2. Prioriza por estancamiento (lo más viejo sin mover, primero).
3. Publica una sola candidata a ONE THING, con máximo 2 alternativas.
4. La decisión de León (voy / otra / hecho) queda en el registro local y alimenta la siguiente propuesta.

## Estado

- v0.1 (29-nov-2026): pantalla única, registro en localStorage, seed demo.
- v0.2 (29-nov-2026): diseño LV (crema y tinta, acento uv, sombras duras, Archivo Narrow + Hanken Grotesk + JetBrains Mono), vista de enfoque activo tras "Voy con esta", registro dentro de la app, alternativas como chips.
- v0.3 (29-nov-2026): conector 1 real. UNA lee las tarjetas vivas del Kanban de IAs directo del localStorage (mismo origen leonvelazquez.github.io, llave kanban-ias-v6). Sin export, sin doble captura.
- [ ] Conector 2 real: Compromisos DPT (Notion API).
- [ ] Job nocturno (GitHub Action).

## Despliegue

GitHub Pages desde la rama main, raíz del repo. URL: https://leonvelazquez.github.io/una/

Nota: para que UNA vea el kanban, el board y UNA deben abrirse en el mismo navegador.
