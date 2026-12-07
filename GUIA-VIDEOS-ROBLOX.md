# Guía completa: videos «¿Qué pasaría si…?» en un mundo de bloques estilo Roblox

> **Para Claude (o quien lo lea):** este documento describe un sistema que ya produjo 31 episodios terminados. Viene
> junto a un paquete de código (`paquete-videos-roblox.zip`) con todo el proyecto. Úsalo como **biblia del proyecto**:
> el formato, la fórmula del guion, la arquitectura del código, el pipeline de producción, los controles de calidad y las
> lecciones aprendidas. Si el paquete no está, este documento alcanza para reconstruir el sistema desde cero, pero
> tardarás mucho más. **Lee las secciones 9 y 11 antes de renderizar nada:** ahí están los errores que ya cometimos.

---

## 0. Resumen en 30 segundos

- **Qué es:** videos verticales (1080×1920, 30 fps) de **~60 s** para TikTok/Reels/Shorts. Cada episodio es una historia
  absurda del tipo «¿qué pasaría si…?» en un pueblo hecho de bloques con look de Roblox. Lo cuenta un narrador con voz
  rápida, con subtítulos palabra por palabra, números gigantes en pantalla, cortes cada ~1 s, música y efectos.
- **Protagonista fijo:** **Nico**, 10 años, **calvo**, playera amarilla con rayas rojas, jeans y tenis rojos. Siempre
  resuelve el problema con una idea ingeniosa.
- **Cómo se hace:** todo es código. **Remotion** (React → video) + **Three.js** con React Three Fiber para el 3D.
  - **Voz:** ElevenLabs «Adam», acelerada ×1.37.
  - **Tiempos de cada palabra:** faster-whisper.
  - **Música y efectos:** sintetizados en Python (numpy), sin archivos externos.
  - **Personajes:** de bloques propios, con ropa procedural y objetos gratuitos oficiales del catálogo de Roblox.
- **Calidad garantizada por herramientas:**
  - un detector de choques 3D (nadie atraviesa nada);
  - un detector de parpadeos;
  - una auditoría de letreros (nada se encima con los textos);
  - revisión visual toma por toma con hojas de contacto.

---

## 1. El formato (qué se ve y qué se oye)

### 1.1 Look visual
- **Mundo de bloques tipo Roblox, propio:** casas de colores con techos de dos aguas, plaza con fuente, árboles de bolas,
  calles con banquetas. Nada de logos ni marcas.
- **Personajes estilo R6** (avatar clásico de Roblox):
  - torso de bloque 2×2×1;
  - brazos y piernas de bloque 1×2×1;
  - cabeza cilíndrica redondeada con la **cara dibujada** en una textura (ojos negros ovalados con brillo, boca simple).
  - Material plástico ligeramente brillante.
- **Iluminación y posproceso:**
  - Luz cálida de día, sombras suaves (mapa de 4096) y entorno *RoomEnvironment* para los reflejos.
  - Oclusión ambiental N8AO en calidad Ultra, *bloom* suave, tone mapping NEUTRAL y SMAA.
  - Cielos con degradado.
- **Efectos 2D encima del 3D:**
  - líneas de velocidad, *whip pan* (desenfoque horizontal en el corte), sacudida suave, destello blanco, viñeta y glare;
  - lluvias de partículas 2D: confeti, monedas, billetes, dulces, hojas, «zzz», estrellas.

### 1.2 Ritmo y montaje
- **45–55 tomas por episodio**, un corte cada **~1,1 s** (entre 0,6 y 2 s). Los cortes van sincronizados con palabras: cada
  toma empieza en el índice de una palabra del guion (el corte cae 0,03 s antes de esa palabra).
- **Cada toma tiene un movimiento de cámara suave:** acercamiento, paneo, grúa o *dolly*. Nunca estática del todo.
- **Mezcla de planos:** primerísimos planos de caras con expresión exagerada, planos medios, generales y algún cenital. La
  vista aérea del pueblo existe, pero **prohibida en las 3 primeras tomas**.

### 1.3 Textos en pantalla (especificaciones exactas)
| Elemento | Fuente | Tamaño | Posición | Estilo |
|---|---|---|---|---|
| **Subtítulo** | Montserrat 900 | 68 px | `top: 1215` (≈63 % de la altura), centrado | MAYÚSCULAS, blanco, contorno negro 12 px al 78 %, sombra. **Una palabra a la vez**, sincronizada con la voz |
| **Stat (texto grande)** | Lilita One | 140 px (1 línea) / 128 px (2 líneas) | `top: 190`, centrado | Relleno con degradado **amarillo** (`#fff7a8→#ffd23f→#ff9f1c`) o **verde** (`#d6ff7a→#6fe34b→#2fb344`), contorno oscuro 30 px + interior blanco 10 px, sombra. Entra con «pop» (rebote) y se balancea suave |

- **Contenido de los stats:** cifras y conceptos clave («3 KM», «10 AÑOS», «0 GOTAS», «LA MÁS GRANDE»). Pueden ser
  **contadores** que suben (`counter: [desde, hasta, fotogramas]`, texto con `{n}`, por ejemplo «{n}\nPATADAS»).
- **Zonas reservadas para texto (pantalla de 1080×1920):**
  - **Zona del stat:** y = 120–500 px (2 líneas) o 130–385 px (1 línea), mientras hay stat visible.
  - **Zona del subtítulo:** y = 1180–1330 px, siempre.
  - **Ningún letrero del escenario 3D puede tocar estas zonas en ningún fotograma.** O se lee completo fuera de ellas, o
    queda fuera de cuadro. Las **caras** van **por encima** del subtítulo.

### 1.4 Voz
- **Narrador:** voz masculina, enérgica, **rápida** (230–250 palabras/minuto), con tono algo agudo. Es la voz «Adam» de
  ElevenLabs (`pNInz6obpgDQGcFmaJgB`, modelo `eleven_multilingual_v2`, español), **acelerada ×1.37 subiendo el tono**,
  con las pausas largas recortadas.
- **Diálogos:** los dice el mismo narrador, cambiando el ritmo. No se usan otras voces.

### 1.5 Música y efectos
- **Música:** sintetizada, con secciones por estilo según el momento de la historia (juguetona, brillante, suspenso,
  crescendo, caos, feliz, misterio, marcha, dron, silencio). Va **bajo la voz** (~5 dB por debajo, con *ducking*).
- **Efectos en momentos clave:** whoosh, boing, pop, golpe seco, «cha-ching», destellos, grillos (silencio incómodo),
  aplausos, retumbe, explosión, crack, martillazo, «dun», tic-tac, campana, splash, zap, ronquido, estornudo, bostezo…
- **Mezcla final a −14 LUFS** (pico −1 dBTP).

---

## 2. El guion (la parte más importante)

### 2.1 Fórmula
1. **Gancho (1–2 frases):** algo absurdo en frío. **Varía el tipo de inicio en cada episodio** (ver 2.3).
2. **La regla del mundo (2–4 frases):** «Aquí, …». Una sola regla mágica, clara y concreta.
3. **Ejemplos graciosos de la regla (3–6 frases):** lo absurdo llevado a lo cotidiano. Ejemplos: «Los peces aprendieron a
   caminar», «el dentista nunca está: sus zapatos lo llevan a su casa. Odia los dientes».
4. **El problema:** un antagonista con nombre gracioso (Don Codicio, Don Témpano, Doña Queja, el Gato…) abusa de la regla
   o la regla causa una crisis.
5. **Nico, 10 años:** se le ocurre la solución ingeniosa, **usando la misma regla al revés o de forma inesperada**.
   Incluye 1–2 diálogos breves con raya («—Así nunca va a regresar —le dijo Nico—.»).
6. **Resolución rápida y visual.**
7. **Remate seco:** una última frase corta, de preferencia **callback** al gancho o con un giro irónico. Ejemplos:
   - «Llovió agua… y una suegra.»
   - «Lleva tres semanas dando su discurso de victoria. Le quedan trece millones.»
   - «Y Toño, con un trapeador.»

### 2.2 Reglas de escritura
- **225–240 palabras**, que dan 56–63 s de voz. Español neutro mexicano.
- **Frases cortas.** Números **siempre en letra** («diez años», «tres kilómetros»), porque la voz los lee mejor y los
  subtítulos quedan bien.
- **Nico siempre «tiene diez años»** (dilo en el guion). Nico es la clave del giro.
- **Nombres nuevos en cada episodio** (no repetir antagonistas).
- **Nada de violencia real, sustos fuertes ni temas adultos:** humor blanco y absurdo.

### 2.3 Tipos de inicio (rotarlos; no empezar siempre igual)
| Tipo | Ejemplo real |
|---|---|
| Pregunta al espectador | «¿Alguna vez perdiste un calcetín? Aquí regresa solo. Caminando.» |
| Diálogo en frío | «—Esta chamarra sabe dónde está el tesoro —dijo Nico.» |
| Presentación directa | «Este es el reflejo de Nico. Y está a punto de salir del espejo.» |
| Número en frío | «Cuarenta y cinco años. Esa es la edad del alumno nuevo de cuarto grado.» |
| Onomatopeya | «¡Splash! Una bicicleta vieja cae al río. Y sale una moto.» |
| Dato extraño del personaje | «Nico tiene diez años. Los martes, usa pañal.» |
| *In medias res* | «Estos zapatos están arrastrando al alcalde. Y él no puede hacer nada.» |
| Flashforward | «Hay un dragón en el patio de la escuela. Y todo empezó con un gis.» |
| Final primero | «Este faro antes era el niño más molesto de la escuela.» |
| Sensorial | «Shhh. Este frasco tiene adentro el silencio de una biblioteca.» |
| Noticiero | «Pronóstico para hoy: lluvia de pizza, con probabilidad de calcetines.» |
| Antes y después | «Antes este pueblo era más grande.» |
| Cuenta regresiva | «Novecientas noventa y ocho. Novecientas noventa y siete. Contar me sale carísimo.» |

La **primera toma** también debe ser distinta cada vez (un calcetín saliendo de una lavandería de noche, el reflejo
sacando una pierna del espejo, la luna hundida en la cancha…).

### 2.4 Guion de ejemplo completo (episodio 25, 239 palabras, 59,6 s)
```
Esta fila mide tres kilómetros. Nadie sabe para qué es.
Empieza en la parada del camión. Termina en la carretera.
Aquí nadie se sale de la fila. Si te sales, pierdes tu lugar.
La gente hace todo formada. Doña Marta cumplió setenta años en la fila. Le cantaron las mañanitas los de adelante y los de atrás.
Los Pérez se casaron en la fila. El cura también estaba formado.
Hay un bebé que nació en la fila. Ya tiene dos años. Nunca ha visto el principio.
Don Ramiro duerme parado desde hace una semana. Dicen que ya casi le toca.
Nico tiene diez años. Un día le preguntó a la señora de enfrente:
—¿Para qué es la fila?
—No sé. Pero si todos están formados, debe ser algo bueno.
Nico no aguanta la curiosidad. Caminó tres kilómetros, hasta el principio.
Ahí estaba un viejito sentado en la parada, con un boleto amarillo.
—¿Qué está esperando? —le preguntó Nico.
—El camión de las ocho y cuarto.
—¿De hoy?
—De mil novecientos noventa y cinco.
Ese camión dejó de pasar hace treinta años. Nico se lo dijo.
El viejito se quedó callado, dobló su boleto y se fue a su casa.
Detrás de él, la fila se deshizo. Tres kilómetros de gente que por fin se fue a comer.
Al día siguiente, Nico se agachó a amarrarse el zapato.
Cuando se levantó, tenía doscientas personas formadas detrás.
Nadie sabe para qué.
```

### 2.5 Premisas ya producidas (no repetir; sirven de inspiración)
| # | Premisa | Giro de Nico / remate |
|---|---|---|
| 1 | Cada mentira hace crecer el pelo un metro | La calva del candidato era de plástico; explota. Nico, alcalde |
| 2 | De 3 a 4 de la tarde no hay gravedad | Rescata a la niña nueva con chicle pegado a un avión; el chicle es obligatorio |
| 3 | Ganar una discusión te hace crecer 10 cm | Le da la razón 1000 veces al alcalde gigante hasta que no cabe en el pueblo |
| 4 | El sol se vende por horas | Nico compra la noche por un peso: incluye todas las sombras |
| 5 | A las 5, el suelo es lava 10 minutos | Un trampolín no es suelo: llena el pueblo de trampolines |
| 6 | A Nico le toca el poder de convertir en queso lo que toca | Un meteorito cae como fondue; los ratones lo nombran rey |
| 7 | Todos llevan sobre la cabeza su número de amigos | El de 999 cae a un pozo y solo Nico (0) lo ayuda: ahora ambos tienen 1 |
| 8 | Si estornudas, cambias de cuerpo con el más cercano | El ladrón queda en cuerpo de niño y su mamá lo pone a hacer la tarea |
| 9 | El dinero crece en los árboles; un pan cuesta un millón | Nico siembra un manzano y cambia una manzana por todo el bosque de billetes |
| 10 | Ver un bostezo te duerme 10 minutos | Un espejo duerme a la Banda del Bostezo; en la cárcel se contagian sin fin |
| 11 | A los 10 años la fuente concede un deseo, pero al revés | Nico desea «que nunca me pase nada bueno» |
| 12 | Lo perdido regresa caminando a su dueño | El ladrón era un niño perdido en la feria; su mamá lo «busca» y vuelve con el botín |
| 13 | La ropa usada recuerda lo que sabía su dueño | La chamarra del ladrón recuerda dónde está el tesoro; la ropa nueva no sabe nada |
| 14 | Tu reflejo hace tus mandados, pero al revés | El reflejo del ladrón deposita todo su dinero en el banco |
| 15 | Eres adulto cuando se te cae el último diente de leche | El alcalde tiene uno: lo mandan a cuarto grado; Nico, alcalde sin recreo |
| 16 | Lo que tiras al río regresa mejorado | El avaro se avienta y sale buena persona |
| 17 | Los martes la edad se voltea | Nico cumple 11 en martes y ese día es el mayor de su casa |
| 18 | Tus zapatos te llevan a donde de verdad quieres ir | Los del alcalde lo llevan con la abuela de Nico: boda |
| 19 | Los dibujos de gis cobran vida en el recreo | Una nube de gis deshace al dragón del abusón |
| 20 | Si nadie te mira en todo un día, te vuelves invisible | Todo el pueblo mira al bromista y brilla tanto que lo usan de faro |
| 21 | El silencio se guarda en frascos | El grito del ruidoso queda atrapado; ahora es mimo |
| 22 | Los apodos se cumplen | Por eso Nico es pelón; le dicen «el Amable» al abusón y se vuelve amable |
| 23 | Se cayó la luna en la cancha | Flota si se ríe: cada noche alguien le cuenta un chiste |
| 24 | Llueve lo que el pueblo soñó | Todos sueñan con agua por un cuento… menos uno, que soñó con su suegra |
| 25 | Una fila de 3 km que nadie sabe para qué es | Esperaban un camión de 1995 |
| 26 | Si no quieres a tu casa, se va caminando | Le pide perdón; ahora la casa no lo deja salir |
| 27 | Las piñatas devuelven los golpes | Solo se abren con «por favor» |
| 28 | Se paga con abrazos | El gruñón aprende a abrazar y se vuelve el más rico |
| 29 | Cada tarea sin hacer se vuelve un monstruo de papel | Califican 20 años de tareas en una noche |
| 30 | Cada queja encoge el pueblo | Semana sin quejas: el pueblo crece |
| 31 | Mil palabras al día; las que no usas se ahorran | El abuelo callado tiene 14 millones y gana la elección |

---

## 3. Stack y requisitos

| Herramienta | Versión usada | Para qué |
|---|---|---|
| Node.js | 20+ (con npm) | Remotion |
| `remotion`, `@remotion/cli`, `@remotion/three`, `@remotion/google-fonts` | **4.0.547** | Video desde React |
| `@react-three/fiber` | 9.3.0 | Three.js en React |
| `three` / `@types/three` | 0.179.1 / 0.179.0 | 3D |
| `react`, `react-dom` | 19.1.1 | |
| `postprocessing` | 6.39.6 | Bloom, tone mapping, SMAA |
| `n8ao` | 2.1.0 | Oclusión ambiental |
| `typescript` | 5.9.2 | `npx tsc --noEmit -p .` antes de cada render |
| Python | 3.11+ con `numpy`, `scipy`, `pillow`, `faster-whisper` | Voz, alineado, música, QA, Roblox |
| ffmpeg / ffprobe | cualquiera reciente, en el PATH | Audio, análisis, hojas de contacto |
| GPU | Una GPU media alcanza (se usó una RTX 3050) | 2 renders a la vez como máximo |

- **`remotion.config.ts`:** `setChromiumOpenGlRenderer('angle')`, `setVideoImageFormat('jpeg')`, `setJpegQuality(92)`,
  `setConcurrency(4)`.
- **Render final:** `--crf=17 --audio-bitrate=256k`.
- **Licencias:**
  - Remotion es gratis para personas y empresas pequeñas; revisa su licencia si es para una empresa.
  - La voz requiere cuenta propia: ElevenLabs directo, o el proxy VOZNELYA que usamos nosotros.
  - Los objetos de Roblox se descargan con la herramienta incluida y **no** vienen en el paquete.
- **Windows:** si Chrome headless falla con `ENOENT` por rutas demasiado largas (MAX_PATH), descarga el navegador de
  Remotion en una carpeta de ruta corta con `tools/ensure_browser.js` y pásalo con `--browser-executable=…`.
  `tools/rv.ps1` ya lo hace.

### 3.1 Instalación del paquete
1. Descomprime `paquete-videos-roblox.zip`. Quedan `video/` (proyecto Remotion) y `tools/` (scripts).
2. Instala las dependencias:
   ```
   cd video
   npm ci
   ```
3. Instala lo de Python y ffmpeg:
   ```
   pip install numpy scipy pillow faster-whisper
   ```
   y deja ffmpeg en el PATH.
4. Descarga y convierte los objetos gratuitos de Roblox, unos 20 MB en `video/public/rbx`:
   ```
   python -I tools/rbx_build.py tools/roblox/catalog_free_roblox.json video
   ```
5. Configura la voz:
   - con **VOZNELYA**, define la variable de entorno `VZ_KEY=<tu clave>`;
   - con **ElevenLabs directo**, adapta `tools/vz.py`: `POST https://api.elevenlabs.io/v1/text-to-speech/{voice_id}`
     con header `xi-api-key`, mismo body (`text`, `model_id`, `voice_settings`), que devuelve el mp3 directo.
6. Prueba con el catálogo de vestuario:
   ```
   npx remotion render lookbook out/lookbook --sequence --image-format=jpeg --frames=0-19
   ```
   Deben salir páginas con personajes vestidos.

---

## 4. Estructura del proyecto

```
video/
  package.json  tsconfig.json  remotion.config.ts  check-props.json ({"check": true})
  SERIE.md                      ← biblia de la serie: tablas de episodios + protocolo (mantenerla al día)
  src/
    index.ts  Root.tsx          ← una <Composition> por episodio (id = nombre de carpeta) + "lookbook"
    Main.tsx                    ← motor genérico: tomas, cámara, overlays, audio, modo check
    types.ts                    ← Shot, Fx, Word, Stat, VideoDef
    Cam.tsx                     ← cámara animada por toma
    kit.tsx                     ← primitivas (Box/Ball/Cyl con caché), Sign con texto, easings, pelo procedural, partículas
    Character.tsx               ← el personaje R6: caras, poses, caminar, vestuario, objetos Roblox, elenco base (NICO…)
    wardrobe.tsx                ← telas procedurales, estampados, cuellos, bolsillos, peinados, sombreros, zapatos
    outfits.ts                  ← outfit(seed, {age, fem, vibe}) y dress(job, seed): atuendos variados deterministas
    rbx.tsx  rbx/manifest.json  ← objetos oficiales gratuitos de Roblox (pelo, sombreros, lentes, ropa clásica, cara Smile)
    World.tsx  lib.tsx          ← pueblo, plaza, edificios, multitudes (Crowd), interiores (cocina, salón, recámara…)
    overlays.tsx  fonts.ts      ← subtítulos, stats, lluvias 2D, speed lines, flash, viñeta, glare, grade
    Post.tsx                    ← cielo, entorno y posproceso
    Probe.tsx                   ← detector de choques (solo en modo check)
    Lookbook.tsx                ← catálogo de vestuario y prueba de movimiento (no es un episodio)
    videos/
      registry.ts               ← importa todos los episodios
      <id>/index.ts  shots.tsx  stats.ts  words.json  props.tsx (escenarios y utilería propios del episodio)
  audio/
    synth2.py                   ← música + efectos sintetizados desde un plan JSON
    <id>/guion.txt  plan.json  (narr_raw.mp3  narr.wav: se generan)
  public/
    <id>/mix.wav                ← mezcla final del episodio (la lee Main.tsx)
    rbx/mesh  rbx/tex           ← objetos Roblox convertidos (los genera rbx_build.py)
  out/<id>/                     ← check.mp4, preview.mp4, <id>.mp4 (final), hojas de contacto
  terminados/NN-<id>.mp4        ← entregas (solo la toca el coordinador)
  ejemplos-qa/                  ← auditorías de letreros/zonas de texto hechas en episodios reales (para adaptar)
tools/
  rv.ps1          ← ÚNICA forma de renderizar: turno de GPU + modos render/preview/check/still
  make_voice.py   vz.py       ← voz + alineado de palabras
  flicker.py      sheets.py   shot_frames.py   collisions.py   ← control de calidad
  rbx.py          rbx_build.py   roblox/catalog_free_roblox.json   ← biblioteca de objetos Roblox
  make_placeholders.py   ensure_browser.js
```

---

## 5. Arquitectura del render

### 5.1 Tipos (`src/types.ts`)
```ts
export type Fx = {
  whip?: boolean;                       // desenfoque horizontal en los primeros 5 fotogramas
  speed?: [number, number];             // líneas de velocidad entre esos fotogramas locales
  shake?: (f: number, k: (i: number) => number) => number;   // px de sacudida (suave, con senos)
  flash?: (k: (i: number) => number) => number;              // fotograma local de un destello blanco
  vignette?: number; glare?: number; zoom?: [number, number];
  rain?: 'confetti' | 'coins' | 'bills' | 'candy' | 'leaves' | 'zzz' | 'stars';   // partículas 2D
};
export type Shot = { w: number; mode?: 'day' | 'night' | 'indoor'; sky?: string; fx?: Fx; r: (c: Ctx) => React.ReactNode };
export type Word = { w: string; s: number; e: number };   // palabra, inicio y fin en segundos
export type Stat = { a: number; b: number; text: string; green?: boolean; counter?: [number, number, number]; delay?: number };
export type VideoDef = { id: string; title: string; shots: Shot[]; words: Word[]; stats: Stat[]; durationInFrames: number };
```

### 5.2 Cómo funciona `Main.tsx`
- **Inicio de cada toma:** fotograma = `round((words[shot.w].s − 0.03) × 30)`.
- **Contexto de la toma:** `ctx = { f: fotograma local, d: duración de la toma, k: (i) => fotograma local de la palabra i }`.
  Con `ctx.k(i)` sincronizas acciones con palabras: `pop(c.f, c.k(52))`.
- **Escena:** `<ThreeCanvas>` 1080×1920 con `shadows`, `flat`, cámara `near 0.3 / far 1200`. Adentro van `Atmosphere`
  (cielo/entorno), `Lights`, `shot.r(ctx)` y luego `<Probe/>` en modo check o `<Post/>` (posproceso) en render.
- **Encima van los overlays HTML:** grade, viñeta, glare, lluvia 2D, speed lines, `Stats`, `Captions`, flash y el
  `<Audio>` de `public/<id>/mix.wav`, que se omite en modo check.
- **Precarga:** antes del primer fotograma se cargan las fuentes y toda la biblioteca Roblox (`delayRender`), para que nada
  «aparezca» a mitad de una toma.

### 5.3 Una toma típica (`shots.tsx`)
```tsx
{
  w: 115, // empieza en la palabra 115
  fx: {whip: true},
  r: (c) => (
    <>
      {day(c.f)}  {/* pueblo de día con nubes */}
      <Character {...NICO} id="nico" f={c.f} p={[2, 0, 4]} ry={-0.3} s={0.62} face="happy" talk={c.f > c.k(117)} />
      <Character {...outfit(41)} id="vecina" f={c.f} p={[-2.6, 0, 3]} ry={0.4} face="smile" />
      <Cam c={c} from={[3, 3.2, 12]} to={[2.4, 3.0, 9]} look={[1, 2.8, 3]} fov={38} />
    </>
  ),
},
```

### 5.4 Cámara (`Cam.tsx`)
`<Cam c from to look lookTo fov fovTo ease shake prog/>` interpola posición, objetivo y lente durante la toma (por defecto
*easeOutSine*). La sacudida es suma de senos: **nunca valores aleatorios por fotograma**, que se ven como parpadeo.

### 5.5 Stats (`stats.ts`)
```ts
export const STATS: Stat[] = [
  {a: 0, b: 3, text: '¡PUM!'},                                   // visible de la palabra 0 a la 3
  {a: 27, b: 30, text: 'SE VAN\nCAMINANDO', green: true},          // 2 líneas, verde
  {a: 46, b: 53, text: '{n}\nPATADAS', counter: [0, 10950, 30]},   // contador de 0 a 10 950 en 30 fotogramas
];
```

---

## 6. Personajes

### 6.1 El rig (`Character.tsx`)
- **Medidas en unidades de escena** (escala 1 = adulto de ~5,3 de alto; niños con `s≈0.62`):
  - torso 2×2×1 centrado en y=3;
  - piernas 1×2×1 con pivote en y=2 (cadera);
  - brazos con pivote en (±1,5; 3,72);
  - cabeza: lathe de radio 0,64 y alto 1,24, centro en y=4,64, con la costura atrás.
- **Cara:** textura de canvas sobre un cilindro abierto (radio 0,668, ±1,25 rad al frente).
  - 13 expresiones: neutral, smile, happy, talk, shock, angry, smug, nervous, determined, squint, sad, proud, scared.
  - Parpadeo automático. Con `talk` la boca alterna.
  - Rasgos (`feats`): pestañas, rubor, pecas, barba, barba de días, cejas, arrugas, lunar, lentes de sol.
- **Props principales:**
  - posición y escala: `p`, `ry`, `s`, `face`, `talk`;
  - brazos: `armL/armR` (rotación x; negativo = al frente o arriba) y `armLz/armRz` (abrir hacia afuera);
  - **`walkDist`**: distancia recorrida, para que los pasos vayan sincronizados con el avance real (una zancada cada
    4,4 unidades; nunca «caminar en el lugar»);
  - `jump` (salto con `sin²`, aterrizaje suave), `headTurn`, `headTilt`, `headShake` (temblor suave);
  - `holding` / `holdingL` (objeto en la mano) e `id` (nombre para el detector de choques).
- **Vestuario** (`Look`):
  - prendas: `top` (tee, vneck, tank, polo, shirt, hoodie, sweater, jacket, blazer, suit, vest, cardigan, overalls,
    dress, labcoat, puffer, jersey, uniform) y `bottom` (pants, jeans, shorts, skirt, track, cargo, gown);
  - telas (`shirtFab`, `pantsFab`): stripes, plaid, check, dots, denim, knit, camo, floral, stars, hearts, zigzag,
    argyle, quilt, corduroy, straw, leaves, leopard, pleats;
  - `print`: estampados como estrella, rayo, gato, dino, o `txt:HOLA` / `num:10`;
  - `shoe`: sneaker, boot, formal, sandal, rain, slipper;
  - `hat`: 18 tipos, de gorra a sombrero de charro, chef, policía, copa o corona;
  - `hairStyle`: 15 peinados procedurales;
  - `acc`: mochila, bufanda, corbata, moño, cinturón, reloj, collar, audífonos, tirantes, placa;
  - **objetos Roblox**: `rbx: [ids]`, `rbxShirt`, `rbxPants`, `rbxTShirt`, `rbxFace`.

### 6.2 Generadores (`outfits.ts`)
- **`outfit(seed, {age, fem, vibe, hats, roblox})`:** persona cotidiana aleatoria pero **determinista**: misma semilla,
  misma persona en todas las tomas.
  - `age`: kid, teen, adult, elder;
  - `vibe`: casual, formal, sport, winter, summer, party.
  - ≈85 % lleva pelo del catálogo de Roblox y ≈20 % ropa clásica de Roblox.
- **`dress(job, seed)`:** 42 uniformes y arquetipos: police, chef, doctor, nurse, firefighter, builder, farmer, mechanic,
  judge, waiter, mail, referee, prisoner, mime, clown, magician, business, rich, mayor, grandma, grandpa, athlete,
  student, pajamas, swimmer, winter, rain, baker, librarian, rocker, cowboy, mariachi, scientist, gardener, teacher,
  thief, king, queen, painter, party, tourist, musician.
- **`townie(i)`:** atajo para extras.

### 6.3 Objetos oficiales de Roblox (`rbx.tsx`, `tools/rbx_build.py`)
- **Qué hay:** 132 objetos **gratuitos hechos por Roblox**, descargados de los endpoints públicos del catálogo, sin cuenta:
  - 68 peinados («Short Fringe», «Wavy Middle Part», «Braided Hair», «Pony Tail», «Curly Afro»…, en negro, castaño,
    castaño frío, rubio y rojo; más el clásico «Pal Hair» o *bacon hair*);
  - 34 sombreros (25 fedoras con bandera de país);
  - lentes, collar y una mochila;
  - 14 camisas y 8 pantalones clásicos (plantillas 2D);
  - la cara «Smile».
- **Uso:**
  ```ts
  rbx: [rbxId('Short Fringe - Brown')]
  rbxShirt: rbxId('Blue Plaid Shirt')
  ```
- **Cómo se convierten:**
  - se parsean los formatos binario y XML de modelos y los `.mesh` v1–v5, sin dependencias;
  - se pasan a los ejes del rig (frente = +Z), relativos a su *attachment* R6;
  - la ropa clásica se mapea cara por cara del bloque con la plantilla de 585×559.
- **Pelo «layered» moderno:** está hecho para otra cabeza. `rbx_build.py` lo **ajusta a nuestra cabeza** así:
  1. Calcula la caja de la cabeza en la *cage* de referencia (busca el cuello por el perfil de ancho).
  2. Lo escala a la cabeza del rig.
  3. **Subdivide** los triángulos cerca de la cabeza (aristas ≤ 0,12) y empuja cada vértice 3 cm afuera de la cabeza
     (si no, la orilla redondeada asoma como una calva ovalada).
  4. Aplica una **línea de nacimiento**: frente a la cara, nada baja de y=0,30 (arriba de las cejas), para que el
     flequillo nunca tape los ojos.
  5. Toma el color de `SurfaceAppearance.ColorMap`, no de `TextureID`.
- **Archivos de malla con nombre versionado** (`<id>.<hash>.bin`) y manifiesto escrito de forma atómica: así un render en
  curso nunca lee una versión a medias.
- **Nada con el logo de ROBLOX sale al azar** (gorras ROBLOX, ROBLOX Jacket…).

### 6.4 Nico y el elenco
- **Nico:**
  ```ts
  NICO = {skin:'#f2c9a0', shirt:'#ffc93c', stripe:'#ff5e5b', pants:'#3a86ff', shoes:'#e63946',
          top:'tee', bottom:'jeans', shoe:'sneaker', feats:['brows']}
  ```
  **Calvo siempre**: nunca se le pone pelo (decisión del dueño de la serie). La única excepción es un recuerdo de
  infancia donde el chiste lo pide.
- **Personajes con nombre:** cada uno lleva un `Look` propio y reconocible: pelo del catálogo, ropa con patrón,
  accesorio. En una misma toma no se repite el mismo atuendo, salvo uniformes.

---

## 7. Escenarios y utilería
- **Compartidos:**
  - `World.tsx`: el pueblo (`Town`) con plaza, fuente, escenario, casas, árboles, faroles y banderines; multitudes
    (`Crowd`) con separación garantizada; mapas de obstáculos.
  - `lib.tsx`: cocina, salón de clases, recámara, baño; helpers como `day(f)`.
- **Propios de cada episodio:** van en `src/videos/<id>/props.tsx`: una casa con patas, una luna con cara, piñatas, un faro,
  monstruos de papel, dibujos de gis… Allí se arma todo lo nuevo **sin tocar archivos compartidos**.
- **Letreros:** `Sign` de `kit.tsx` (texto en canvas). Al escribir un letrero, comprueba que quede fuera de las zonas de
  texto en **todos** los fotogramas de la toma.

---

## 8. Pipeline de un episodio (paso a paso)

### 8.1 Guion
Escribe `audio/<id>/guion.txt` siguiendo la sección 2.

### 8.2 Voz y tiempos de palabras
```
set VZ_KEY=<tu clave>
python -I tools/make_voice.py video/audio/<id>/guion.txt video/audio/<id> video/src/videos/<id>/words.json
```
`make_voice.py` hace lo siguiente:
1. Genera la voz con Adam: `stability 0.45, similarity_boost 0.8, style 0.15, use_speaker_boost true, speed 1.1`.
2. La procesa con ffmpeg:
   ```
   asetrate=44100*1.37,aresample=44100,silenceremove=start_periods=1:start_threshold=-45dB:stop_periods=-1:stop_duration=0.14:stop_threshold=-45dB:stop_silence=0.07,highpass=f=70,acompressor=threshold=-20dB:ratio=3:attack=5:release=80,loudnorm=I=-16:TP=-1.5:LRA=7
   ```
3. Transcribe con faster-whisper («small», `word_timestamps`, `condition_on_previous_text=False`, **sin
   initial_prompt**).
4. Expande las cifras a palabras.
5. Alinea con `difflib` contra las palabras exactas del guion.
6. Imprime la duración, las ppm, el *match* y el `durationInFrames` sugerido (`round((fin última palabra + 0,9) × 30)`).

- **Si dura más de 63 s:** recorta palabras y regenera. También puedes acelerar la voz con `atempo=1.03–1.05` y reescalar los
  tiempos, sin gastar créditos.
- **Si Whisper no reconoce un tramo:** corrige esos tiempos a mano sobre la forma de onda.
- **La voz cuesta créditos:** genérala **una sola vez** por guion (el script no la regenera si ya existe `narr_raw.mp3`).

### 8.3 Tomas y stats
- Crea la carpeta del episodio (o usa `tools/make_placeholders.py` agregando el id a su lista) y regístralo en `registry.ts`.
- Escribe `shots.tsx` con 45–55 tomas, una por idea, cada una empezando en el índice de palabra donde se dice.
- Escribe `stats.ts` con 10–16 stats: números, conceptos y días de la semana.

### 8.4 Audio
- Escribe `audio/<id>/plan.json`:
  ```json
  {
    "seed": 26,
    "music": [
      {"from": 0, "to": "w:10-0.05", "style": "drone"},
      {"from": "w:10", "to": "w:13-0.05", "style": "chaos"},
      {"from": "w:13", "to": "end", "style": "playful"}
    ],
    "cues": [
      {"at": "w:0", "sfx": "whoosh", "gain": 0.35, "args": [0.5, false]},
      {"at": "w:12-0.05", "sfx": "boing", "gain": 0.5, "args": [0.5, 160, 950]},
      {"at": "w:29-0.02", "sfx": "chaching", "gain": 0.55}
    ],
    "final_hit": true
  }
  ```
  - **Tiempos:** `w:N` (inicio de la palabra N), `e:N` (fin), con desfase `±s`, `end` o segundos.
  - **Estilos de música:** playful, bright, suspense, build, chaos, happy, drone, riser, mystery, march, silence.
  - **Efectos** (con sus argumentos): whoosh, boing, pop, thud, chaching, sparkle, crickets, applause, rumble (con
    `until`), boom, crack, rip, gavel, dun, ticks, tiptoe, bell, splash, zap, snore, sneeze, yawn, sizzle, spring, wind,
    slide.
- Genera la mezcla:
  ```
  python -I video/audio/synth2.py video/audio/<id>/narr.wav video/src/videos/<id>/words.json video/audio/<id>/plan.json video/public/<id>/mix.wav <segundos>
  ```

### 8.5 Choques
```
tools/rv.ps1 -Comp <id> -Mode check
```
Corre a escala 0,25 con `check-props.json` y debe dar **0 fotogramas con choques**. Puedes acotar a un tramo con
`-Frames 300-420`.

### 8.6 Preview y revisión
1. Renderiza el preview:
   ```
   tools/rv.ps1 -Comp <id> -Mode preview
   ```
   Sale a escala 0,4 en `out/<id>/preview.mp4`.
2. Saca un fotograma representativo de cada toma, al inicio y a la mitad:
   ```
   python -I tools/shot_frames.py video/src/videos/<id>/shots.tsx video/src/videos/<id>/words.json <total_frames> 0.1
   python -I tools/shot_frames.py ... 0.6
   ```
3. Arma las hojas de contacto (8 columnas) y revísalas **toma por toma**:
   ```
   python -I tools/sheets.py out/<id>/preview.mp4 out/<id>/p 8 <frames…>
   ```
   Corrige, vuelve a correr el check si moviste algo y vuelve a revisar.

### 8.7 Final
```
tools/rv.ps1 -Comp <id> -Mode render                         → out/<id>/<id>.mp4
python -I tools/flicker.py out/<id>/<id>.mp4 video/src/videos/<id>/shots.tsx video/src/videos/<id>/words.json
ffmpeg -i out/<id>/<id>.mp4 -af ebur128 -f null -              → I ≈ −14 LUFS
```
Después, haz hojas de contacto **del mp4 final** (no solo del preview) y revísalas antes de entregar.

### 8.8 Tiempos de referencia (GPU media)
| Paso | Tiempo |
|---|---|
| Check | 5–8 min |
| Preview | 3–5 min |
| Final | 4–13 min, según la cola |
| Episodio completo con un agente, incluyendo correcciones | 1,5–3 h |

---

## 9. Control de calidad (obligatorio)

### 9.1 Detector de choques (`Probe.tsx`)
- **Cómo funciona:** en modo check, cada fotograma construye una caja orientada (OBB) por malla y reporta:
  - **persona contra persona**;
  - **el brazo de alguien contra su propio cuerpo**;
  - **persona contra objeto** (paredes, muebles, piso, árboles…);
  - **persona contra pelo suelto** y **pelo contra objeto**;
  - **la cámara** a menos de 1 unidad de cualquier cosa.
- **Precisión:**
  - Personajes y pelo se encogen 6 cm, para que el contacto de reposo (pies en el piso) no cuente.
  - Las **esferas completas** se prueban como esferas.
  - Los cilindros se prueban como prisma octagonal (dos cajas, una girada 45°).
  - Las esferas parciales (domos) usan su caja.
- **Exclusiones:**
  - `userData.decal` (pintura plana), `userData.fx` (partículas, escombros) y `userData.ignore` (sustitutos o pintura de
    piso) no cuentan.
  - Si algo no se puede medir bien, pon un **sustituto invisible** con la forma correcta y marca el original como `ignore`.
- **Salida:** líneas `COLLISION|toma|fotograma|descripción` o `CLEAN|toma|fotograma`; `collisions.py` las resume.
- **Requisito:** **0** fotogramas con choques, comprobado sobre el código final.

### 9.2 Detector de parpadeo (`flicker.py`)
- **Puntaje:** `score(i) = (d(i−1,i) + d(i,i+1))/2 − d(i−1,i+1)`, sobre gris a 135×240 y excluyendo los cortes.
- **Umbrales:** menos de 1,5 es invisible; se acepta menos de 3. Por encima, solo si es un movimiento brusco
  **intencional** (un golpe o algo que sale del agua de golpe) y debe justificarse.

### 9.3 Auditoría de letreros
Proyecta cada letrero y cada texto 3D con la cámara de **cada fotograma** (las mismas cuentas que `Cam.tsx` y `Main.tsx`,
incluidos zoom, *whip* y sacudida). Comprueba que no toque la zona del stat (cuando hay stat) ni la del subtítulo, y que no
quede cortado en un borde. Hay ejemplos listos para adaptar en `video/ejemplos-qa/`:
- `dinero-arboles/sign_audit.py`;
- `diente-de-adulto/signcheck.py`;
- `palabras-contadas/zones.py`;
- `pagar-con-abrazos/display_audit.py`.

### 9.4 Lista de revisión visual (en cada toma)
- [ ] Caras visibles, **por encima** del subtítulo y no tapadas por stats.
- [ ] Nada importante cortado en los bordes. Nadie de espaldas en el momento clave (salvo que sea a propósito).
- [ ] El pelo no tapa ojos ni cejas, y no hay calvas en el pelo del catálogo.
- [ ] Ningún letrero encimado con textos.
- [ ] Multitudes sin gente encimada ni caminando en el lugar.
- [ ] Vestuario variado; ningún atuendo repetido en la misma toma.
- [ ] La acción se entiende sin sonido.
- [ ] El remate final se lee claro.

---

## 10. Producción en paralelo (10 episodios a la vez)
- **Organización:**
  1. Un coordinador escribe las 10 premisas en `SERIE.md`: tabla con id, premisa, giro, tipo de inicio, primera toma y
     lugares.
  2. Crea las carpetas.
  3. Lanza **un subagente por episodio** (en Claude Code, con forks o subagentes en segundo plano).
- **Cada subagente:**
  - solo edita **sus** carpetas: `video/src/videos/<id>/*`, `video/audio/<id>/*`, `video/public/<id>/*`,
    `video/out/<id>/*`;
  - **nunca** toca archivos compartidos (Character, wardrobe, outfits, rbx, kit, World, lib, Main, overlays, Probe, Post,
    Cam, types, registry, Root, fonts, Lookbook, synth2.py). Si algo compartido falla, lo resuelve en su `props.tsx` y lo
    reporta;
  - **nunca** toca la carpeta de entregas ni borra nada fuera de sus carpetas;
  - renderiza **solo** con `rv.ps1` y **un render a la vez**. `rv.ps1` reparte la GPU: 2 renders simultáneos en total, con
    candado por PID;
  - no mata procesos que no lanzó (puede haber otros proyectos renderizando) y usa `Push-Location`/`Pop-Location`, no
    `Set-Location`;
  - es eficiente con los turnos: agrupa comandos y no relee archivos (hay límite de turnos);
  - reporta al final: ruta del mp4, duración y fotogramas, resultado del check, peor flicker, palabras y ppm, créditos de
    voz, sinopsis, lugares nuevos, notas y pendientes.
- **El coordinador** verifica cada entrega:
  1. ffprobe, LUFS y flicker;
  2. lee el guion;
  3. hace hojas de contacto del final y las revisa;
  4. si hay problemas, devuelve el episodio con instrucciones concretas (toma, segundo y qué arreglar);
  5. si todo está bien, copia a `terminados/NN-<id>.mp4` (solo lectura) y entrega.
- **Si cambias algo compartido a mitad de la producción** (por ejemplo la biblioteca de pelo), **avisa a todos** los agentes
  y **vuelve a renderizar** lo que se haya hecho con la versión anterior.

### 10.1 Plantilla de encargo para un subagente
```
Produce completo SOLO el episodio NN `<id>`. Fuente de verdad: video/SERIE.md (tabla y reglas).
Premisa: … Giro: … Remate: … Inicio del guion: «…». Primera toma: … (nada de vista aérea en las primeras 3 tomas).
Notas visuales: …
Reglas: solo tus carpetas (…); no toques archivos compartidos; voz con make_voice.py (VZ_KEY); renders solo con rv.ps1,
uno a la vez; 55–63 s; check = 0 choques sobre el código final; flicker < 3; ningún letrero toca las zonas de texto;
revisión toma por toma del preview y del final. Reporte final con: ruta, duración, check, flicker, ppm, créditos,
sinopsis, lugares nuevos, notas.
```

---

## 11. Lecciones aprendidas (léelas antes de empezar)

### 11.1 Look y personajes
1. **Personajes R6 de bloques**, no cápsulas: la cabeza cilíndrica con la cara pintada en textura es lo que da el look.
2. **El pelo nunca tapa los ojos.** Lo pidió el dueño de la serie. El pelo procedural queda arriba de las cejas; el del
   catálogo pasa por la línea de nacimiento (sección 6.3).
3. **Pelo del catálogo:** ajustarlo a la cabeza, subdividir cerca de ella y empujarlo afuera; si no, salen calvas ovaladas.
   El color viene de `SurfaceAppearance.ColorMap`.
4. **Variedad:** gente con `outfit()`/`dress()` y semillas distintas; personajes con nombre con look propio. Nada de logos.

### 11.2 Parpadeos (flicker)
5. **Nada aleatorio por fotograma** (sacudidas, partículas): usa senos o funciones suaves del tiempo.
6. **Saltos con `sin²`, no con `|sin|`:** `|sin|` tiene un pico duro que se ve como salto.
7. **N8AO en Ultra sin acumulación** y `near/far` ajustados (0,3 / 1200) para que no haya *z-fighting*.
8. **Nada de superficies coplanares:** por ejemplo, la pierna termina 1,5 cm arriba de la suela.
9. **Movimientos que engañan al ojo:**
   - nada que gire 360° en pocos fotogramas;
   - nada que avance media separación o más por fotograma (anillos, rayas, rayos de rueda): da efecto estroboscópico;
   - ojo con los rebotes que cruzan cero: una escala negativa hace desaparecer el objeto.

### 11.3 Choques y física
10. **Multitudes:** radio de 2,25 por persona (incluye los brazos), filas con separación real, y `walkDist` para caminar.
    Nunca «caminar en el lugar».
11. **Brazos levantados** se abren poco, para que los vecinos de una multitud no se toquen las manos.
12. **Abrazos:** cuerpos separados ≥0,1, con los brazos rodeando sin entrar en el otro cuerpo. Fílmalos de lado y en alto
    para que se vea la cara importante.
13. **Asientos:**
    - con faldas y vestidos no se sienta nadie: usa pantalón;
    - mochilas y capuchas chocan con los respaldos: usa bancos sin respaldo.
14. **Limitaciones del detector:**
    - la caja de un toroide llena su hueco: arma barandales con barras;
    - el detector no soporta escalas negativas: no espejees personajes con escala −1.
15. **Cámara:** siempre a ≥1 unidad de todo; revisa que no atraviese letreros, faroles ni micrófonos.

### 11.4 Textos y encuadre
16. **Letreros:** auditar fotograma por fotograma. Si un letrero no cabe limpio, se oculta en esa toma.
17. **Caras sobre el subtítulo** y nada cortado. En los primeros planos, deja aire arriba para el stat.

### 11.5 Voz y audio
18. **Whisper:** sin `initial_prompt` (se salta palabras), `condition_on_previous_text=False`, y las cifras se expanden a
    palabras antes de alinear.
19. **Duración:** si pasa de 63 s, quita palabras o usa `atempo` y reescala tiempos.

### 11.6 Producción y entrega
20. **Windows:**
    - rutas largas: navegador en ruta corta;
    - el candado de GPU se libera por PID muerto, nunca por tiempo (robar turnos amontona renders);
    - no mates procesos `chrome-headless-shell` que no sean tuyos.
21. **Revisa siempre el mp4 final,** no solo el preview: los cambios de última hora y las bibliotecas compartidas pueden
    cambiar el resultado.
22. **Entregas:** a una carpeta propia, de solo lectura, numeradas `NN-<id>.mp4`; solo el coordinador escribe ahí.

---

## 12. Cómo pedirle un episodio nuevo a Claude (prompt sugerido)
```
Lee GUIA-VIDEOS-ROBLOX.md y video/SERIE.md. Produce el episodio <NN> `<id>`:
Premisa: <regla absurda del mundo>. Giro de Nico: <solución ingeniosa>. Remate: <frase final>.
Inicio: <tipo de inicio + frase>. Primera toma: <imagen>. Lugares: <…>.
Sigue el pipeline de la sección 8 y el control de calidad de la sección 9. Entrégame el mp4 cuando pase la revisión.
```
Para una tanda: «hazme 10 videos nuevos». El coordinador inventa 10 premisas nuevas (sin repetir las de la tabla 2.5),
con 10 tipos de inicio distintos, y lanza un subagente por episodio (sección 10).
