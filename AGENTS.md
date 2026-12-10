# AGENTS.md

Guía para agentes que trabajen en este repositorio.

## Qué es esto

**Entrenador** es una PWA de rutinas de entrenamiento, en español, para un solo usuario.
Funciona sin conexión y se instala en el móvil. Está pensada **principalmente para
móvil**: cualquier cambio de interfaz se valida primero a 375×812.

Hay **doce rutinas**: seis zonas del cuerpo (pecho, espalda, hombros, brazos, abdomen y
piernas) × dos ubicaciones (en casa sin equipo, y en el CAF, el gimnasio de la
universidad). Las rutinas del CAF solo usan las máquinas documentadas en
`CAF-espacios-y-equipos.md`: no inventes equipamiento.

El usuario tiene antecedente de lesión del manguito rotador, de ahí el calentamiento
específico de hombro, los avisos de dolor, el tope a la altura del hombro en las
elevaciones y las variantes alternativas de varios ejercicios. **No quites ni suavices
esos avisos.**

## Estructura

```
index.html                      toda la app: HTML + CSS + JS en un solo archivo (~195 KB)
sw.js                           service worker (cachea el shell, red primero)
manifest.webmanifest            manifiesto PWA
icon.svg                        icono
tests/test_*.py                 pruebas en Python que analizan index.html como texto
.github/workflows/pages.yml     despliegue a GitHub Pages
.claude/launch.json             servidor local de previsualización (puerto 8777)
CAF-espacios-y-equipos.md       inventario de equipos del gimnasio CAF
INVESTIGACION-funcionalidades.md  comparativa con otras apps y hoja de ruta
```

**Todo el código vive en `index.html`.** No lo dividas en archivos sueltos sin que el
usuario lo pida: el despliegue copia cuatro archivos y el funcionamiento sin conexión
depende de esa simplicidad.

## Cómo probar

Las pruebas **no usan pytest** (no está instalado) y no funcionan con
`unittest discover`: cada archivo es un script que se ejecuta directo desde la raíz del
repositorio.

```powershell
Get-ChildItem tests\test_*.py | ForEach-Object { python $_.FullName; if ($LASTEXITCODE -ne 0) { Write-Output "FALLO: $($_.Name)" } }
```

Qué vigila cada una:

- `test_syntax.py` — que las llaves y paréntesis del JS estén balanceados.
- `test_js_integrity.py` — que **todo `data-act` del marcado tenga su manejador** en el
  objeto `A`. Si añades un botón con `data-act` nuevo, añade su manejador o falla.
- `test_abdomen.py` — los 10 ejercicios de abdomen y una simulación de las 23 series.
- `test_navigation_hub.py` — exige que las **seis categorías** existan en `CATEGORIES`,
  que cada una tenga su rutina de casa y su rutina del CAF (`'x', 'caf-x'`), y que la
  rejilla de zonas las enlace. También comprueba que ya no quede el marcador
  «Otras rutinas», que se sustituyó al implementar todas las zonas.
- `test_summary_navigation.py` — que nunca te quedes atrapado en la pantalla de resumen.

## Cómo previsualizar

El service worker y `localStorage` necesitan HTTP; abrir el archivo con `file://` no
sirve. Usa el servidor de `.claude/launch.json` (`python -m http.server 8777`) y mira la
app en `http://localhost:8777` a tamaño móvil.

## Convenciones

- **Interfaz en español**, con el tuteo que ya usa la app.
- **Solo tema oscuro** (`color-scheme: dark`); los colores salen de las variables CSS de
  `:root`.
- Todo el texto que venga de datos pasa por `esc()` antes de interpolarse en HTML.
- La vista se redibuja entera: `render()` reconstruye `#app` según `ui.view` y el estado
  de `session`. Para una pantalla nueva, añade una rama en `render()` y su vista.
  `tick()` no redibuja: actualiza elementos sueltos cada 250 ms.
- **Para añadir una rutina** hacen falta tres sitios: el array de ejercicios,
  una entrada en `ALL_ROUTINES` (con `categoryId`) y su id en `ROUTINE_DEFS`. El resto
  —configuración, almacenamiento, editor de ajustes, filtro del historial, exportación—
  recorre `ROUTINE_DEFS` y se actualiza solo. Si la rutina pertenece a una zona nueva,
  añade también la categoría a `CATEGORIES` y su ilustración a `sectionIllustration()`.
  Las rutinas con `warmup: true` ofrecen el calentamiento de hombro antes de empezar.
- Los ajustes del usuario viven en `cfgs[id]` y las rutinas construidas en
  `routines[id]`. Tras tocar una configuración, llama a `rebuildRoutine(id)` y `saveCfg()`.
  Las cuatro rutinas originales conservan su clave de `localStorage` histórica
  (`CFG_KEYS`): no la cambies o el usuario pierde sus ajustes.
- Los diagramas de ejercicio son SVG en línea dentro de `exerciseDiagram()`, con
  `viewBox="0 0 160 100"` y el suelo en `y=86`. Componlos con las primitivas
  (`dFloor`, `dHead`, `dTorso`, `dLimb`, `dCap`, `dArrow`…) en vez de dibujar a mano, para
  que todas las figuras compartan escala. Envuelve la parte que se mueve en `dMove()` o
  `dSwing()` para que el diagrama muestre el gesto y no solo la postura final.
- Los rótulos largos se recortan: `fitDiagramCaptions()` los comprime después de cada
  render. Si añades un diagrama no hace falta que hagas nada, pero no subas el tamaño
  de `.hd-txt`.
- Toda animación debe quedar desactivada bajo `prefers-reduced-motion`, que ya se aplica
  de forma global con `animation:none!important`: no uses animaciones por JavaScript.
- **Carga (kg)**: `usesLoad(e)` decide qué ejercicios la piden (repeticiones + `machine`
  o `equipment`). Cada serie guarda `load`, y `totalsOf()` calcula volumen y 1RM. Si
  añades un ejercicio con máquina, basta el campo `machine` para que pida kilos.
- **El cronómetro de sesión solo corre entrenando**: `touch()` suma tiempo únicamente con
  la app visible y en las pantallas de la sesión (`TRAINING_VIEWS`). No lo amplíes a
  otras vistas o el «tiempo total» del resumen volverá a inflarse.
- Los temporizadores guardan un `endAt` absoluto. Al restaurar la sesión se devuelven
  **en pausa**: si no, al reabrir la app el `endAt` ya vencido daba la serie por hecha.
- Los datos del usuario viven en `localStorage` bajo las claves `KEY_*`. Si cambias la
  forma de un registro guardado, actualiza también las funciones `sanitize*`, que son las
  que protegen de datos viejos o corruptos.
- Nada de dependencias externas, CDN ni llamadas de red: la app tiene que funcionar
  completa sin conexión.

## Despliegue

Cada push a `main` publica en GitHub Pages. El flujo copia **solo** `index.html`,
`manifest.webmanifest`, `sw.js` e `icon.svg`; los `.md` y las pruebas no se publican.
Ten presente que un commit en `main` sale en directo.

## Qué falta

`INVESTIGACION-funcionalidades.md` tiene la comparativa con las apps del mercado y la
hoja de ruta priorizada. La fase 1 (registro de carga en kg, volumen y 1RM estimado) ya
está hecha. Lo siguiente es la **fase 2**: precargar las repeticiones de la última
sesión, sugerir progresión por doble progresión con techo de RPE, y detectar récords.
Todo eso se apoya en datos que la app ya guarda.
