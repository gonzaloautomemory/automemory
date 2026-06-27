# Spec de Producto — Punto 1: Creación y Captura de Esencia

## Resumen

El flujo de creación es el corazón del producto. Su objetivo es capturar la esencia emocional y comunicativa del creador para componer una experiencia auténtica para el destinatario. La IA actúa como **editor empático**: nunca genera contenido original sin supervisión, sino que ayuda al creador a dar forma a lo que quiere expresar, en su propia voz.

---

## 1.1 Inputs Aceptados

| Tipo | Descripción | Disponibilidad |
|------|-------------|----------------|
| Texto | Mensajes, frases, dedicatorias escritas | MVP |
| Audio | Grabaciones de voz del creador | MVP |
| Fotos | Imágenes significativas | MVP |
| Video | Clips de video | Post-MVP |
| Canciones | Selección de canción con significado emocional (integración streaming o link) | MVP |

---

## 1.2 Captura de Esencia — Sistema Adaptativo

### Fase 1: Entrevista Cálida (Flujo Principal)

Conversación guiada de 5-8 preguntas diseñada para sentirse como una conversación íntima, no como un formulario. El usuario puede responder por texto o audio.

**Preguntas orientativas (no exhaustivas):**
- ¿A quién va dirigida esta memoria? ¿Cómo le dices?
- ¿Cuál es la razón detrás de esta memoria?
- ¿Tienen algún chiste interno o forma especial de hablarse?
- ¿Qué es lo primero que quieres que esta persona sepa?
- ¿Cómo describirías tu relación con esta persona?

**Sugerencia de conversación real (opcional pero de alto valor):**
Durante la entrevista, se sugiere al creador compartir un fragmento de conversación real con el destinatario (ej. un chat de WhatsApp, mensajes de texto). No es obligatorio, pero se presenta como una forma poderosa de capturar la esencia: representa cómo el creador se comunica con esa persona en el día a día — vocabulario, tono, chistes internos, ritmo de la relación. Es la fuente más auténtica posible de calibración.

> "Si quieres, puedes compartir un pedazo de una conversación con [nombre]. Nos ayuda muchísimo a entender cómo se hablan."

**La entrevista ES el inicio de la experiencia.** No hay separación entre onboarding y creación. Desde la primera respuesta, el usuario ya está construyendo su memoria.

### Fase 2: El Espejo

Tras la entrevista, la IA genera un fragmento corto escrito en el tono y estilo detectado del creador. No es contenido de la memoria — es una prueba de calibración.

> Ejemplo: "Basándome en cómo me hablaste, así sonarías tú contándole algo a [nombre]..."

El usuario evalúa: **"¿Esto se siente como tú?"**

Las correcciones del usuario ("no, yo nunca diría eso, yo más bien diría...") son el input más rico para calibrar la esencia. Cada corrección ajusta el modelo de tono.

### Fase 3: Loop de Refinamiento

Si el espejo está lejos, la IA itera (máximo 2-3 ciclos):
- Hace preguntas más específicas basadas en lo que faltó
- Muestra otro fragmento espejo
- Pide que el usuario reescriba el fragmento como él lo diría

Si en 3 iteraciones no se logra match, se necesita más contenido directo del usuario (fragmentos escritos, audios) en vez de más preguntas.

---

## 1.3 Adaptación para Usuarios Escuetos o Introvertidos

El sistema detecta respuestas cortas o genéricas y adapta el formato de extracción automáticamente, sin decirle al usuario "necesitamos más". Estrategias de adaptación:

### Cambio a audio
> "¿Te es más fácil contarme esto hablando?"

### Modo reacción (elegir en vez de crear)
Opciones concretas en vez de preguntas abiertas:
> "¿Tu relación con ella es más de abrazos o de miradas?"
> "¿Quieres que el tono sea más emotivo o que tenga algo de humor?"

### Modo objeto concreto
Pedir una foto, canción o recuerdo específico como ancla:
> "¿Hay una foto con [nombre] que te guste mucho? Súbela."
> "¿Qué estaba pasando ese día?"

Recordar es más fácil que expresar. La esencia sale cuando alguien cuenta un recuerdo con detalle.

### Elecciones binarias
Para el usuario que casi no puede producir nada:
> "¿Esto va a ser para cuando sea grande o para ahora?"

Tres preguntas, tres taps, cero escritura. Suficiente para tono, registro emocional y contexto.

---

## 1.4 El Usuario Introvertido — Diseño Específico

### Principio de diseño
**El piso de la experiencia debe ser dignamente bajo.** El acto de abrir la app ya es un acto de amor. No podemos desperdiciar esa valentía con fricción.

### Flujo para este perfil
1. **Acepta lo mínimo sin juzgar.** Si escribió una frase, esa frase es suficiente para empezar. Nunca comunicar que "falta más".
2. **La IA propone, el usuario confirma.** Borrador completo, corto, sin grandilocuencias. Que incluya la torpeza expresiva como parte de la esencia, no como defecto.
3. **El contenido lo salva lo no-verbal.** Una foto (un tap), una canción (un tap), un audio de 5 segundos diciendo un nombre.

### La torpeza expresiva es parte de la esencia
Una memoria de un introvertido debe sonar a introvertido. "No soy bueno con las palabras, pero..." es auténtico y válido.

---

## 1.5 Rol de la IA en Composición

### Principio: Editor empático, no ghostwriter

| La IA hace | La IA NO hace |
|------------|---------------|
| Sugiere estructura ("¿quieres empezar con un recuerdo o con lo que sientes hoy?") | Genera contenido emocional sin base real del usuario |
| Teje fragmentos del usuario en narrativa coherente | Reemplaza la voz del usuario con prosa genérica |
| Propone versiones para aprobación | Publica nada sin confirmación explícita |
| Adapta su nivel de intervención al perfil del usuario | Presiona por más input cuando el usuario no puede dar más |

### Flujo de composición
1. La IA sugiere estructura, no contenido
2. El usuario escribe, graba, o elige
3. La IA propone una versión tejida con el tono calibrado
4. El usuario aprueba, edita, o descarta
5. **Siempre tiene el control**

### Transparencia sobre asistencia de IA
El contenido generado con asistencia de IA debe ser transparente para el creador (siempre puede editar). Para el escenario de legado, considerar transparencia hacia el destinatario: "Tu papá eligió estas palabras con nuestra ayuda" — más honesto y potencialmente más tierno que pretender autoría completa.

---

## 1.6 Cápsula Mínima Viable

### Escenario Cápsula del Tiempo (casual)
- Una dedicatoria (frase corta, asistida por IA)
- Un elemento sensorial (foto, canción, o audio corto)
- Una fecha de apertura

Esto es suficiente porque la expectativa emocional es proporcional.

### Escenario Legado
Requiere más sustancia para estar a la altura de la promesa emocional:
- Dedicatoria + al menos un mensaje/carta con desarrollo
- Al menos 2 elementos sensoriales
- La IA debe guiar al creador a dejar algo sustancial — no en una sesión, no necesariamente por texto, pero el producto tiene la responsabilidad de que el contenido esté a la altura del momento de apertura

**Advertencia:** la expectativa que genera el concepto "lo que tu papá te dejó" debe matchear con lo que se entrega. Prometer algo grande y entregar poco causa más daño que no tener memoria.

---

## 1.7 Mecanismo de Retorno

El introvertido o usuario casual probablemente no terminará en una sesión. El spec debe contemplar:

- **Guardado automático de progreso** en todo momento
- **Nudge suave** (notificación gentil a los 3 días) sin presión: "Tu memoria para [nombre] te está esperando. Sin apuro."
- **Resumen de dónde quedó** al volver: "La última vez elegiste esta foto y escribiste esto. ¿Seguimos?"
- **Nunca caducar** el borrador — si vuelve en 6 meses, todo sigue ahí

---

## Decisiones Abiertas para Iteración Futura

- [ ] Definir set exacto de preguntas para la entrevista cálida por escenario
- [ ] Diseñar la experiencia conversacional del espejo (UI/UX)
- [ ] Definir umbrales de detección para activar adaptación de flujo
- [ ] Explorar importación de conversaciones existentes (WhatsApp) como fuente de esencia (post-MVP)
- [ ] Definir tono y personalidad de la IA como entrevistador
