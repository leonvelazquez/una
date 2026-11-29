# UNA

Una cosa a la vez. App de enfoque de León Velázquez. Menos ruido, más señal.

Spec: /mnt/chat_specific/spec-mvp-una-v1.md (v1, 29-nov-2026).

## Cómo funciona

1. Un job de madrugada lee dos fuentes: Kanban de IAs y Compromisos DPT.
2. Prioriza por estancamiento (lo más viejo sin mover, primero).
3. Publica una sola candidata a ONE THING, con máximo 2 alternativas.
4. La decisión de León (voy / otra / hecho) queda en el registro local y alimenta la siguiente propuesta.

## Estado

- v0.1 (29-nov-2026): pantalla única, registro en localStorage, seed demo.
- v0.2 (29-nov-2026): diseño LV (crema y tinta, acento uv, sombras duras, Archivo Narrow + Hanken Grotesk + JetBrains Mono), vista de enfoque activo tras "Voy con esta", registro dentro de la app (adiós about:blank), alternativas como chips.
- [ ] Conector 1 real: Kanban de IAs (las tarjetas viven en localStorage del navegador; será export o lectura de la página desplegada).
- [ ] Conector 2 real: Compromisos DPT (Notion API).
- [ ] Job nocturno (GitHub Action).

## Despliegue

GitHub Pages desde la rama main, raíz del repo. URL: https://leonvelazquez.github.io/una/
