# Investigación: qué hacen las demás apps y qué le falta a Entrenador

Fecha: 9 de diciembre de 2026.

Comparación entre las funciones habituales de las apps de entrenamiento del mercado
(Hevy, Strong, Fitbod, JEFIT, Boostcamp, Setgraph, HeavySet, Nike Training Club,
Freeletics y varios trackers menores) y lo que hoy hace `index.html`.

> **Sobre las fuentes:** buena parte del material disponible son fichas de las tiendas
> de apps, páginas de los propios fabricantes y blogs de comparativas con enlaces de
> afiliado. Las funciones están razonablemente bien descritas, pero los precios y los
> límites de las versiones gratuitas varían entre fuentes y conviene confirmarlos en
> la tienda antes de darlos por ciertos. Las descripciones de funciones son material
> promocional, no reseñas independientes.

---

## 1. Los seis patrones que se repiten en el mercado

### 1.1 Registro de carga y volumen
Es el núcleo de todo tracker de gimnasio. Cada serie guarda **peso × repeticiones**, y
de ahí salen las métricas que el usuario mira: volumen total, 1RM estimado, peso máximo.
Varias apps calculan el 1RM estimado en vivo, mientras se escribe la serie.

### 1.2 Progresión: del registro pasivo a la sugerencia activa
El mercado se divide en dos campos:

- **Loggers** (Hevy gratis, Strong): te enseñan lo que hiciste la vez pasada y tú decides.
- **Apps que proponen la progresión** (Fitbod, JEFIT Elite, Hevy Pro): te dicen qué peso
  o cuántas repeticiones tocan hoy.

El método que más se repite en el segundo grupo es la **doble progresión**: se fija un
rango de repeticiones (por ejemplo 3×8–12), se suben repeticiones manteniendo la carga
y, cuando todas las series llegan al tope del rango, se sube la carga y se vuelve al
mínimo del rango. Encima se añade el **RPE como filtro**: la subida solo se propone si
las series se completaron por debajo de un RPE techo (típicamente 8). Si el RPE se
mantiene alto varias sesiones seguidas, en vez de subir se mantiene o se baja.

### 1.3 Descargas (deload)
Dos enfoques: programadas (cada 4–6 semanas) o reactivas (se disparan cuando hay señales
de fatiga sostenida, como que el RPE suba un punto durante dos o tres sesiones con la
misma carga). La regla práctica que más aparece: una sesión mala es fatiga puntual
—se mantiene la carga o se quita una serie—; una caída sostenida en dos o tres sesiones
pide descarga.

### 1.4 Constancia: calendario, rachas, recordatorios
El combo habitual es: objetivo semanal de días de entrenamiento + racha + calendario
con los días entrenados + recordatorio opcional a la hora que elija el usuario. Algunas
apps avisan antes de que la racha se rompa, o mandan un resumen semanal.

### 1.5 Récords personales y celebración
Detección automática de récords en varias categorías (más peso, más repeticiones, mejor
volumen de una serie, mejor 1RM estimado), con aviso en el momento. Algunas apps avisan
*antes* de empezar la serie de que estás a punto de batir un récord.

### 1.6 Contenido guiado y biblioteca
NTC va por vídeo con entrenador y programas de varias semanas; JEFIT presume de más de
1.400 ejercicios con demostración; Freeletics reajusta el plan cada semana según la
valoración que das al terminar. Es el terreno más caro de copiar y el menos necesario
aquí.

---

## 2. Lo que Entrenador ya hace (y dónde va por delante)

| Función | Estado |
|---|---|
| Rutinas guiadas serie a serie | 4 rutinas (2 casa, 2 CAF) |
| Cronómetro de trabajo y descanso | Sí, con tempo guiado y descanso configurable |
| Registro por serie | Repeticiones + RPE 1–10 + omitida/completada |
| Ajuste de series, repeticiones y descanso | Sí, por ejercicio y persistente |
| Reanudar sesión interrumpida | Sí, sobrevive al cierre de la app |
| Historial y gráfica | Sí (series, duración, repeticiones) |
| Comparación con la sesión anterior | Sí |
| Respaldo de datos | Exportar / importar / copiar JSON |
| Funciona sin conexión | Sí, service worker + instalable |
| Calentamiento específico de manguito rotador | Sí |
| Alternativas por molestia (rodillas flexionadas, sin salto, sin superficie) | Sí |
| Accesibilidad | `aria-live`, roles, atajos de teclado |

**Tres cosas en las que está por encima de la media del mercado:**

1. **Adaptación a una lesión concreta.** El calentamiento de manguito rotador, los avisos
   de dolor y las variantes alternativas por ejercicio son algo que las apps comerciales
   no hacen: ellas dan un catálogo genérico.
2. **Cero fricción.** Sin cuenta, sin suscripción, sin anuncios, sin conexión. Un archivo.
3. **Diagramas SVG propios.** Pesan nada, funcionan sin conexión y se ven bien en móvil,
   frente a las bibliotecas de vídeo que exigen descarga o conexión.

---

## 3. Huecos reales, por prioridad

### P1 — No se registra la carga (peso). *Era el hueco más grave.* ✅ Resuelto
Las rutinas del CAF usan máquinas, pero la app solo guardaba repeticiones. Sin carga no
había forma de ver progreso en esas rutinas: hacer 10 repeticiones con 20 kg y con 40 kg
se registraba igual.

Implementado:
- Campo de carga por serie, activo solo en ejercicios de repeticiones con `machine` o
  `equipment` (`usesLoad()`). La carga se arrastra entre series y se propone la de la
  última sesión de la misma rutina.
- Volumen por sesión (Σ repeticiones × kg) y 1RM estimado (fórmula de Epley:
  `1RM ≈ peso × (1 + reps/30)`), en `totalsOf()`.
- Las dos métricas en el selector de la gráfica y en la comparación con la sesión
  anterior, y los kilos por serie en el resumen y el historial.

Sin esto, las dos rutinas del CAF son la mitad de útiles que las de casa.

### P2 — El RPE se recoge pero no se usa para nada
La app ya guarda RPE 1–10 por serie y ya tiene `repMin`/`repMax` por ejercicio: tiene
todos los ingredientes de la doble progresión y no la aplica. Hoy el RPE solo aparece
como «esfuerzo medio» en el resumen.

Propuesta concreta, que es exactamente lo que cobran Hevy Pro y JEFIT Elite:
- Al abrir una rutina, precargar las repeticiones **de la última sesión**, no el
  `defaultReps` fijo del código.
- Si en la última sesión todas las series llegaron a `repMax` con RPE ≤ 8 → sugerir
  subir (carga en máquinas, repeticiones o progresión del ejercicio en casa).
- Si el RPE medio del ejercicio fue ≥ 9 en dos sesiones seguidas → sugerir mantener,
  y a la tercera proponer una semana de descarga.
- Mostrarlo como sugerencia aceptable con un toque, nunca como imposición.

### P3 — No hay detección de récords
El historial ya guarda todo lo necesario. Faltaría comparar al cerrar cada serie y
avisar: «mejor marca en Chest press: 12 repeticiones». Es barato de construir sobre lo
que ya existe y es de lo que más engancha según las comparativas.

### P4 — No hay noción de semana
La app sabe de rutinas pero no de calendario: no responde a «¿qué me toca hoy?». Faltaría
un plan semanal sencillo (qué rutina cada día), un calendario con los días entrenados y
una racha. Es el patrón de constancia más extendido del mercado y aquí no existe nada.

### P5 — El descanso con la pantalla apagada *(específico de móvil)*
Hay wake lock, pero conviene comprobar qué pasa si se bloquea el teléfono en mitad de un
descanso de 120 segundos: si el aviso sonoro no suena, el temporizador no sirve en el
gimnasio. Si falla, la salida es la API de notificaciones con vibración.

### P6 — No se pueden anotar molestias
Dado el antecedente de manguito rotador, poder marcar «hoy molestó el hombro» en un
ejercicio concreto y que eso quede en el historial sería más valioso aquí que en
cualquier app genérica. Hoy no hay ni notas de sesión ni notas de serie.

### P7 — Las rutinas están escritas en el código
No se pueden crear, duplicar ni reordenar rutinas desde la app, ni cambiar un ejercicio
por otro. Ya existe la configuración por ejercicio (series, repeticiones, descanso), que
es media parte del camino. La categoría «Otras rutinas» lleva la etiqueta «Próximamente»
y hoy ni siquiera se muestra.

### P8 — No hay volumen por grupo muscular
Haría falta etiquetar cada ejercicio con los músculos que trabaja para poder decir «esta
semana: pecho 12 series, core 15». Varias apps lo ofrecen como función de pago o mapa
corporal.

### P9 — No hay medidas corporales
Peso, perímetros, fotos de progreso. Es estándar en el mercado; aquí es opcional y
encaja mal con el enfoque actual de la app, centrado en la sesión.

### P10 — Detalles técnicos sueltos
- El manifiesto solo declara un icono SVG. Chrome en Android pide un PNG de 192 y otro
  de 512 px para considerar la app instalable: el botón «Instalar aplicación» puede no
  aparecer nunca en Android.
- Solo hay tema oscuro (`color-scheme: dark`), sin alternativa clara para entrenar con
  sol directo.
- El historial se puede borrar, pero no corregir: si registras mal una serie, no hay
  manera de arreglarla.

---

## 4. Plan sugerido por fases

**Fase 1 — Que las rutinas del CAF sirvan (P1).** ✅ Hecha: carga por serie, volumen y
1RM estimado. La siguiente es la fase 2.

**Fase 2 — Que la app opine (P2 + P3).** Precargar lo de la última sesión, sugerir
progresión por doble progresión con techo de RPE, y detectar récords. Aquí es donde la
app pasa de cuaderno a entrenador, y se apoya en datos que ya se están guardando.

**Fase 3 — Que ayude a ser constante (P4 + P5 + P6).** Plan semanal, calendario, racha,
aviso de descanso fiable con pantalla apagada y notas de molestias.

**Fase 4 — Que crezca (P7 + P8).** Editor de rutinas y etiquetado muscular. Es lo que
da sentido a la categoría «Otras rutinas» que hoy está vacía.

**Suelto, cuando sea:** los iconos PNG del manifiesto (P10) son quince minutos y
arreglan la instalación en Android.

---

## 5. Lo que conviene NO copiar

- **Entrenador con IA y planes que se regeneran solos.** Exigen servidor y rompen el
  funcionamiento sin conexión, que hoy es una de las mejores cualidades de la app.
- **Biblioteca de vídeos.** Pesada, necesita conexión y los diagramas SVG actuales ya
  cumplen mejor para este caso.
- **Feed social y gamificación de puntos, insignias y rangos.** Para una app de un solo
  usuario es ruido.
- **Cuentas y sincronización en la nube.** El respaldo en JSON ya resuelve el problema
  real (no perder el historial) sin infraestructura.

---

## 6. Fuentes

Comparativas y listados:
- [Best progressive overload app: we tested 22 apps (2026) — Liftosaur](https://www.liftosaur.com/compare/progressive-overload-apps)
- [10 Best Workout Tracker Apps in 2026 — JEFIT](https://www.jefit.com/blog/10-best-workout-tracker-apps-in-2026-complete-comparison-guide)
- [Best Progressive Overload Tracker Apps in 2026 — Find Your Edge](https://www.findyouredge.app/news/best-progressive-overload-trackers-2026)
- [Best Workout And Fitness Apps Of 2026 — Forbes Health](https://www.forbes.com/health/weight-loss/best-fitness-apps/)
- [Best Bodyweight Workout Apps (2026) — Busy Dad Training](https://busydadtraining.com/best-bodyweight-workout-apps-2026/)
- [Freeletics vs Nike Training Club (2026)](https://fitnessaitrends.com/blog/freeletics-vs-nike-training-club/)

Fichas de aplicaciones (funciones concretas):
- [Strong Workout Tracker Gym Log — App Store](https://apps.apple.com/us/app/strong-workout-tracker-gym-log/id464254577)
- [HeavySet — Gym Workout Log — App Store](https://apps.apple.com/us/app/heavyset-gym-workout-log/id1171500310)
- [Setgraph: Gym Workout Tracker — App Store](https://apps.apple.com/us/app/setgraph-gym-workout-tracker/id1209781676)
- [Boostcamp: Workout Tracker — App Store](https://apps.apple.com/us/app/boostcamp-workout-tracker/id1529354455)
- [Nike Training Club — Nike](https://www.nike.com/gb/ntc-app)
- [MacroFactor Workouts](https://macrofactor.com/workouts/)
- [PR Streak — Simple Workout Tracker](https://prstreak.com/)

Progresión, RPE y descargas:
- [How to Keep Progressing as a Novice and Intermediate Trainee — Rippedbody](https://rippedbody.com/progression/)
- [The Complete RPE Programming Guide — Fitness Volt](https://fitnessvolt.com/rpe-training/guides/rpe-programming-guide/)
- [Understanding Progressive Overload — rpe.training](https://rpe.training/guides/understanding-progressive-overload/)
- [Autoregulative Progression Models — Calintellect](https://www.calintellect.com/articles/autoregulative-progression-models)
