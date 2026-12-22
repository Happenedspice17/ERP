# Reglas para Claude

Respuestas a Charles: español de México, directas y cortas. README y docs: completos y profesionales, para quien los lea.

Avance (mayo 2024) del ERP de ventas del curso de POO, con PyQt6 y SQLite. La versión final vive en el repo `OOP` (`ERP/`). Proyecto archivado: solo mantenimiento.

## Cómo correr / probar
- Requiere PyQt6. `python3 checar.py` (login) o `python3 mainPruebas.py`.
- `main.py` falla: importa `ventana_4`, que no existe en el repo.
- Compila todo: `python3 -m compileall -q .` (luego borra `__pycache__/`, está ignorado).

## Rutas: lee MAPA.md antes de explorar
`MAPA.md` es el mapa del repo (una línea por carpeta). Empieza por ahí y abre solo lo que la ruta indica:
- carpeta: `python3 tools/mapa.py <carpeta>` · archivo: `python3 tools/mapa.py <archivo>` y lee solo ese rango
- dónde se define: `python3 tools/mapa.py def <nombre>` · quién lo usa: `python3 tools/mapa.py usa <texto>`

Tras crear, mover o borrar archivos corre `python3 tools/mapa.py` y sube `MAPA.md`.

## Trabajo completo
Charles no revisa GitHub: lo que entregues es lo que queda. Por eso:
- **Termina, no te detengas en el primer paso.** Una tarea acaba cuando el resultado existe y lo verificaste: corre el script, la prueba, el render o el export, lee la salida y arregla lo que falle antes de reportar.
- **Si algo falla, busca otra vía** (otro comando, otro script, otra fuente) antes de decir que no se puede. Di qué probaste.
- **Decide tú lo reversible** (nombres, carpetas, formato, el valor por defecto razonable) y di en una línea qué elegiste. Pregunta solo lo que cuesta dinero, se publica o no se puede deshacer.
- **PRs:** rama → commit → PR → espera los checks → si están verdes, haz merge tú (squash) y borra la rama. Si un check falla, arréglalo en la misma rama; no lo desactives.
- **Deja el repo mejor que como lo encontraste:** si falta una ruta, un script o una regla, o una está mal, arréglala en el mismo PR (tabla "Pide → Haz", `tools/README.md`, `MAPA.md`).
- **Cierra con el siguiente paso:** al reportar, di qué sigue; si es reversible y está dentro del repo, hazlo.
