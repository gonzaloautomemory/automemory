# Spec de Producto — Punto 3: Experiencia de Apertura

## Resumen

La experiencia de apertura es donde se concentra el 90% del valor del producto. Es el momento en que el destinatario recibe y vive lo que alguien le preparó. Si esto se siente como abrir un email con adjuntos, fracasamos. Si se siente como entrar a un lugar donde alguien te dejó algo preparado con amor, ganamos. Todo el esfuerzo de creación, captura de esencia y entrega converge en este momento.

---

## 3.1 Principios de Diseño

### La experiencia se vive, no se lee
No es una página con texto y fotos. Es una **experiencia inmersiva con ritmo**. Tiene inicio, desarrollo y cierre. El destinatario no navega — es guiado a través de un recorrido emocional.

### La primera apertura es especial pero revisitable
La primera vez tiene un peso emocional único — es como abrir un regalo. Pero el destinatario puede volver a vivir la experiencia completa cuantas veces quiera. Aunque la primera vez tenga un valor irrepetible, no le quitamos al destinatario la posibilidad de experimentarla nuevamente con la inmersión completa.

### Sin app, sin fricción
La experiencia se vive en el navegador. Un link abre un mundo. No se requiere descargar una app, crear una cuenta, ni registrarse para vivir la experiencia.

### Audio como protagonista
La voz de alguien que ya no está es la cosa más poderosa del mundo. Es lo primero que se olvida y lo más difícil de replicar. Si la memoria incluye audio del creador, el audio es el elemento central de la experiencia, no un adjunto secundario.

---

## 3.2 Flujo de Entrada

### Verificación antes de la experiencia
La verificación de identidad (código por email) es **lo primero que ocurre**, antes de entrar a la experiencia emocional. Aceptamos un pequeño trade-off de configuración inicial para proteger la inmersión:

- El destinatario llega al link
- Se le pide verificación por código de email (rápido, fricción mínima)
- **Mientras se verifica, comienza la pre-carga de los assets de la memoria** en background — para que cuando entre a la experiencia, todo esté listo
- **Chequeo de velocidad de red durante la pre-carga** — antes de permitir iniciar la reproducción, el sistema valida que la conexión sea suficiente para reproducir la experiencia sin interrupciones (especialmente crítico en móvil con conexiones inestables). Si la red es insuficiente:
  - Se le informa al destinatario del problema con un mensaje claro y respetuoso
  - Se ofrece esperar a que la pre-carga complete (mostrar progreso)
  - O cambiar a un modo de carga más conservadora (calidad reducida pero estable)
  - Nunca iniciar la experiencia si hay riesgo de que se corte a mitad de camino
- Una vez verificado y validada la conexión, se accede al momento de anticipación

### Botón "Estoy listo"
Antes de iniciar la experiencia inmersiva, un único click intencional del destinatario:

- Acción: botón claro tipo "Estoy listo" o "Comenzar"
- Función técnica: solicita permisos del navegador necesarios (autoplay de audio, pantalla completa si aplica)
- Función emocional: pausa intencional. Marca el momento en que el destinatario decide abrirse a la experiencia

Esto resuelve la limitación técnica del autoplay (los navegadores bloquean audio sin interacción del usuario) y a la vez crea un momento ritual de entrada.

---

## 3.3 Estructura de la Experiencia

### Momento de anticipación
Tras el click de "Estoy listo", un breve momento de contexto:
- Quién creó esta memoria
- Cuándo fue creada
- Un mensaje breve de anticipación: "Alguien preparó esto para ti"

Este momento genera la pausa emocional necesaria antes de la revelación. No es un splash screen — es parte de la experiencia.

### Revelación progresiva
El contenido no se muestra todo de golpe. Se revela en bloques con ritmo:
- Cada elemento (texto, foto, audio, canción) aparece en su momento
- Las transiciones entre elementos son suaves
- El destinatario avanza a su propio ritmo (no es un video que corre solo) pero la experiencia lo guía

### Elementos de la experiencia

| Elemento | Cómo se presenta |
|----------|-----------------|
| Texto/Dedicatoria | Aparece progresivamente, con tipografía cuidada y espacio para respirar |
| Fotos | Se revelan con transición, a pantalla completa, con peso visual |
| Audio del creador | Reproducción en el momento indicado de la narrativa. La voz del creador llena el espacio |
| Canción | Puede funcionar como fondo emocional de toda la experiencia o como un momento propio |
| Video | Reproducción inmersiva, sin controles visibles en la primera apertura (post-MVP) |

### Momento de cierre
La experiencia tiene un final definido. No se desvanece — cierra con intención:
- Un último mensaje o elemento del creador
- Un momento de silencio/pausa antes de mostrar opciones post-experiencia
- Nunca terminar con un call-to-action comercial. El cierre es emocional, no transaccional

---

## 3.4 Alcance MVP vs. North Star

### MVP — Versión mínima de la experiencia
La promesa cinematográfica completa es costosa de construir y fácil de hacer mal. Para MVP se define una **versión mínima** que mantenga la emoción sin sobre-ingeniería:

- **Revelación secuencial simple** con fades suaves entre elementos
- **Un solo estilo visual estándar** — un único tema visual hermoso y coherente para todas las memorias
- **Sin animaciones complejas** ni efectos avanzados
- **Audio del creador y canción** con reproducción simple, sin sincronización compleja con la narrativa visual
- **Mobile-first** — funcional y hermosa en móvil antes que perfecta en desktop

### North Star — Evolución post-MVP
Basado en feedback de usuarios y métricas:
- Transiciones cinematográficas más complejas
- Múltiples estilos visuales/ambientes seleccionables
- Sincronización avanzada entre audio y elementos visuales
- Video con tratamiento inmersivo (sin controles, fullscreen ritualizado)
- Personalización avanzada por el creador

---

## 3.5 Experiencia por Escenario

### Cápsula del tiempo
- Tono más ligero, puede incluir humor
- Ritmo más ágil
- Cierre celebratorio o nostálgico según el contexto

### Legado
- Tono solemne pero cálido
- Ritmo más pausado, con más espacio entre elementos
- El audio del creador tiene máxima jerarquía
- Cierre con peso emocional — este puede ser el último mensaje de alguien

---

## 3.6 Experiencia Post-Apertura

### Pausa antes de las acciones
El momento posterior al cierre emocional no debe ser invadido por interfaz transaccional. **Debe haber una pausa intencional** antes de mostrar acciones disponibles. Opciones a explorar:

- Las acciones aparecen 30 segundos después del cierre
- O las acciones aparecen en una pantalla separada, accesible con un gesto explícito
- Decisión final a definir en prototipado

### Acciones inmediatas
- **Volver a ver** — el destinatario puede vivir la experiencia completa nuevamente cuantas veces quiera
- **Descargar** — guardar la memoria localmente en su dispositivo
- **Eliminar** — borrar la memoria si no la desea (sin justificación requerida)

### Acciones opcionales
- **Responder al creador (post-MVP)** — crear una memoria de vuelta (si el creador está vivo y tiene cuenta). Esto cierra el ciclo emocional
- **Compartir que recibiste una memoria** — no el contenido, sino el hecho. "Alguien me dejó una memoria en Automemory". El compartir es un motor clave de engagement y vida de la plataforma — es tu propio regalo y es tu decisión compartirlo. Para evitar arrepentimiento o errores, el flujo de compartir requiere **múltiples confirmaciones explícitas** antes de publicar
- **Crear cuenta** — para guardar sus memorias recibidas en la plataforma y recibir futuras memorias

---

## 3.7 Diseño Visual y Sensorial

### Principios visuales
- **Minimalismo emocional** — nada sobra, todo tiene propósito. Sin logos intrusivos, sin navegación visible, sin distracciones
- **Fondo oscuro o neutro** — el contenido es el protagonista, no la interfaz
- **Tipografía con peso** — las palabras del creador se ven importantes, no como un párrafo de blog
- **Espacio generoso** — el contenido respira. No hay prisa por mostrar el siguiente elemento

### Principios de audio
- Si la memoria tiene audio del creador, se prioriza como elemento central
- La canción seleccionada puede acompañar la experiencia como fondo
- Silencio intencional entre elementos — el silencio también comunica

### Responsividad
- La experiencia debe funcionar impecablemente en móvil (la mayoría abrirá desde el link en su teléfono)
- Diseño mobile-first
- En desktop, experiencia igualmente inmersiva con uso del espacio de pantalla

---

## 3.8 Personalización de la Experiencia

### MVP
Un único estilo visual estándar y hermoso para todas las memorias. La personalización viene del contenido del creador, no de plantillas o temas. Esto garantiza coherencia y calidad sin diluir el esfuerzo de diseño.

### Post-MVP (evolución basada en feedback)
- **Múltiples estilos visuales** que el creador puede seleccionar según el tono de su memoria (cálido, solemne, luminoso, íntimo, etc.)
- **Sugerencia de estilo asistida por IA** basada en el contenido y el tono capturado
- **Personalización avanzada** por el creador (paleta de colores, tipografía, transiciones)

### Por el creador (en MVP)
- **Orden de los elementos** — el creador define la secuencia narrativa
- **Canción de fondo** — si quiere música acompañando la experiencia

### Por la IA (asistido, en MVP)
- La IA puede sugerir un orden narrativo basado en el contenido y el tono capturado
- El creador siempre aprueba — la IA sugiere, no decide

---

## 3.9 Consideraciones Técnicas (MVP)

- **Experiencia web** — no app nativa. Accesible desde cualquier navegador moderno
- **Pre-carga durante verificación** — mientras el destinatario verifica su identidad, los assets de la memoria se cargan en background para que la experiencia sea fluida
- **Carga rápida** — el momento de apertura no puede tener un loading de 10 segundos. Los assets deben estar pre-cargados o cargar progresivamente
- **Permisos del navegador** — se solicitan tras el click "Estoy listo" (autoplay de audio, pantalla completa si aplica)
- **Offline resilience** — si la conexión es inestable, la experiencia no se rompe. Los elementos de texto aparecen primero, los pesados cargan progresivamente
- **Sin dependencias externas visibles** — si la canción es de Spotify y el destinatario no tiene Spotify, debe haber un fallback (preview del audio, o la experiencia funciona sin la canción)

---

## Decisiones Abiertas

- [ ] Definir el estilo visual estándar de MVP (paleta, tipografía, transiciones)
- [ ] Diseñar las transiciones simples de la revelación progresiva para MVP
- [ ] Definir cómo se maneja la canción (integración con streaming, upload directo, o link)
- [ ] Definir el formato exacto de la pausa post-apertura (30 segundos vs. pantalla separada)
- [ ] Diseñar el flujo de múltiples confirmaciones para compartir
- [ ] Prototipar la experiencia de primera apertura vs. revisita para validar la diferencia emocional
