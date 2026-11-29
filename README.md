# UNA

Una cosa a la vez. App de enfoque de León Velázquez. Menos ruido, más señal.

Spec: /mnt/chat_specific/spec-mvp-una-v1.md (v1, 29-nov-2026).

## Cómo funciona

1. UNA lee dos fuentes: el Kanban de IAs (localStorage del mismo origen, llave kanban-ias-v6) y los Compromisos DPT (data/tasks.json, después Notion API).
2. Prioriza con la regla calibrada por JEV-1.13 (29-nov-2026, decision gen-dec-1795977087, opcion B con p=0.77): estancamiento ponderado. Días sin moverse, +7 días equivalentes si es compromiso DPT con fecha, +3 si es victoria rápida (campo size: 'chica').
3. Publica una sola candidata a ONE THING, con máximo 2 alternativas, y muestra el racional en una línea: por qué esta y qué sigue en la cola.
4. La decisión de León (voy / otra / hecho) queda en el registro local y alimenta la siguiente propuesta.
5. "Hecho" en una tarjeta del kanban la archiva en el propio Kanban de IAs (write-back con el mismo formato de archive() del board).
6. Si la tarjeta tiene URL (campo link del board v8.13+), el título es hyperlink y las alternativas muestran botón "Abrir /". El registro también liga.

## Estado

- v0.1 (29-nov-2026): pantalla única, registro en localStorage, seed demo.
- v0.2 (29-nov-2026): diseño LV (crema y tinta, acento uv, sombras duras, Archivo Narrow + Hanken Grotesk + JetBrains Mono), vista de enfoque activo tras "Voy con esta", registro dentro de la app, alternativas como chips.
- v0.3 (29-nov-2026): conector 1 real. UNA lee las tarjetas vivas del Kanban de IAs directo del localStorage (mismo origen leonvelazquez.github.io, llave kanban-ias-v6).
- v0.4 (29-nov-2026): write-back. "Hecho" archiva la tarjeta en el Kanban de IAs con el mismo formato del board. Si el tablero está abierto en otra pestaña, refrescarlo para ver el cambio.
- v0.5 (29-nov-2026): hyperlinks. Título de la tarjeta como link cuando tiene URL, botón "Abrir /" en alternativas, y links en el registro y la vista Hecho.
- v0.6 (29-nov-2026): racional de propuesta calibrado con JEV-1.13 vía OpenRouter (decision endpoint, USD 0.000033). Regla B: estancamiento ponderado. Racional en una línea bajo la tarjeta ("Por qué esta / ..."), días en los chips de alternativas, y conteo de cola. Para tarjetas del kanban (sin fecha en el board), el estancamiento corre desde la primera vez que UNA observó cada tarjeta (llave una_seen).
- [ ] Conector 2 real: Compromisos DPT (Notion API).
- [ ] Job nocturno (GitHub Action).

## Despliegue

GitHub Pages desde la rama main, raíz del repo. URL: https://leonvelazquez.github.io/una/

Nota: para que UNA vea (y archive en) el kanban, el board y UNA deben abrirse en el mismo navegador.
