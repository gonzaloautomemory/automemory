# Spec de Producto — Punto 2: Entrega

## Resumen

La entrega es el puente entre la creación y la experiencia de apertura. Define cuándo, cómo y bajo qué condiciones una memoria llega a su destinatario. En el escenario de legado, la entrega debe funcionar incluso cuando el creador ya no está — lo que introduce la figura del custodio.

---

## 2.1 Tipos de Activación

### Fecha fija
La forma más simple. El creador define una fecha específica de apertura.
- "Abrir el 15 de marzo de 2040"
- "Abrir cuando cumpla 18 años"

El sistema calcula la fecha si el creador proporciona una edad objetivo del destinatario.

### Evento
El creador define un evento como condición de apertura. Requiere que alguien confirme que el evento ocurrió.
- "Cuando se gradúe"
- "Cuando nazca su primer hijo"
- "En nuestro aniversario número 10"

**Problema:** el sistema no puede detectar eventos automáticamente. Alguien debe activar la entrega manualmente. Esto conecta directamente con la figura del custodio.

### Activación manual
El creador (o custodio) decide cuándo entregar, sin fecha ni evento predefinido. Útil para el escenario de legado donde el creador quiere dejar la decisión del momento a alguien de confianza.

---

## 2.2 La Figura del Custodio

### Qué es
Una persona designada por el creador como responsable de la entrega cuando el creador no puede hacerlo. Es el rol más crítico del escenario de legado.

### Responsabilidades
- **Activar la entrega** cuando corresponde (en eventos o activación manual)
- **Verificar que el destinatario correcto recibe la memoria**
- **Gestionar entregas múltiples** si el creador dejó varias memorias con diferentes condiciones
- **Decisión de momento:** en algunos casos, el custodio tiene la facultad de decidir si el destinatario está listo para recibir la memoria (ej. un hijo que quizás aún no tiene la madurez emocional)

### Quién puede ser custodio
- Un familiar cercano
- Un amigo de confianza
- Potencialmente más de un custodio (backup en caso de que el custodio principal no esté disponible)

### Flujo de asignación
1. El creador designa al custodio durante o después de la creación
2. El custodio recibe una invitación y acepta el rol
3. El custodio recibe instrucciones claras del creador sobre las condiciones de entrega
4. El sistema le da al custodio acceso a un panel simple donde puede gestionar las entregas pendientes

### Sucesión de custodia
El custodio puede designar un **siguiente custodio** para una memoria, en caso de que él mismo no pueda continuar con la responsabilidad. Esta capacidad es **configurable por el creador** al momento de asignar el custodio:
- **Permitir sucesión:** el custodio puede elegir a su sucesor libremente
- **No permitir sucesión:** solo el creador puede designar custodios (el custodio no puede delegar)

Esto protege la voluntad del creador sobre quién tiene acceso y control de sus memorias, mientras permite flexibilidad cuando el creador lo autoriza.

### Recordatorios periódicos al custodio
El custodio puede tener memorias bajo su responsabilidad durante años o décadas. Para que no pierda conciencia de su rol, el sistema le envía recordatorios periódicos:

- **Frecuencia configurable:** cada 6 meses, cada año, etc. (definida al momento de asignar custodia)
- **Mensaje personal del creador:** al asignar custodia, el creador puede escribir un mensaje personal para el custodio que se incluye en cada recordatorio. Ej: *"Hermano, gracias por cuidar esto por mí. Ya sabes lo importante que es."* Esto mantiene los recordatorios humanos y con peso emocional, no como un email automático del sistema
- **Contenido del recordatorio:** mensaje del creador + resumen de memorias pendientes bajo su custodia, estado de cada una, y acceso directo al panel de gestión
- **Confirmación de actividad:** el recordatorio pide una confirmación simple de que el custodio sigue activo y disponible ("Sigo aquí"). Si no confirma tras varios intentos, se notifica al custodio sucesor (si existe) o se escala internamente

### MVP
Para MVP, un solo custodio por memoria con la opción de sucesión configurable. El custodio aplica únicamente al escenario de legado. En cápsulas del tiempo no existe la figura del custodio — la memoria se entrega automáticamente en la fecha indicada.

---

## 2.3 Notificación al Destinatario

### El momento de notificación ES parte de la experiencia
No es un email transaccional. La notificación de que "alguien te dejó algo" debe tener peso emocional propio. Es el primer contacto del destinatario con la memoria.

### Canales de notificación (MVP)
- **Email** — canal principal, funciona sin que el destinatario tenga la app
- **SMS** — alternativa para destinatarios sin email conocido
- **Link directo** — el custodio puede entregar el link personalmente (en persona, por WhatsApp, etc.)

### Contenido de la notificación
- Quién creó la memoria (nombre, no usuario anónimo)
- Que fue creada especialmente para el destinatario
- Un botón/link claro para abrir la experiencia
- **No revelar el contenido** en la notificación — preservar el momento de apertura

### Destinatario sin cuenta
El destinatario NO necesita tener cuenta para recibir y vivir la experiencia. La memoria se accede vía link único. Crear cuenta es opcional y posterior (para guardar, revisitar, responder).

---

## 2.4 Protección del Destinatario

### Bloqueo desde la notificación
La notificación que recibe el destinatario (antes de abrir la memoria) debe incluir una opción clara de **bloquear al remitente**. Esto previene acoso y memorias no deseadas.

- El destinatario puede bloquear sin necesidad de abrir la memoria
- Al bloquear, todas las memorias pendientes de ese creador se cancelan
- El creador NO es notificado del bloqueo (para proteger al destinatario)
- Inmediatamente después del bloqueo, se envía un **correo de follow-up** al destinatario con un link para **desbloquear al remitente y acceder a las memorias** en caso de que cambie de opinión o haya bloqueado por error

### Eliminación inmediata tras apertura
Después de abrir una memoria, el destinatario tiene la opción de **eliminarla inmediatamente**. No se requiere justificación. Si la memoria no es deseada, el destinatario tiene el control total.

---

## 2.5 Ventana de Apertura y Expiración

### Apertura única vs. revisitable
- **Primera apertura:** es LA experiencia. Inmersiva, con ritmo, diseñada para ser vivida una vez con toda la emoción.
- **Revisitas posteriores:** el destinatario puede volver a acceder al contenido durante la ventana de expiración.

### Descarga y almacenamiento post-apertura
Una vez abierta la memoria, el destinatario tiene disponible un **link de descarga** para guardar la memoria localmente.

**Opciones para el destinatario:**
1. **Descargar la memoria** — el destinatario baja el contenido a su dispositivo.
2. **Suscribirse a la plataforma (post-MVP)** — almacena sus memorias recibidas en la nube de forma permanente con acceso inmediato.

### Política de almacenamiento — Nunca se elimina, se archiva
**Las memorias nunca se eliminan de la plataforma.** Ni las abiertas, ni las no abiertas. La promesa del producto es permanencia.

**Estrategia de almacenamiento por ciclo de vida:**
- **Memorias no abiertas:** almacenamiento activo (acceso inmediato). Permanecen indefinidamente.
- **Memorias abiertas recientemente:** almacenamiento activo durante un periodo definido post-apertura.
- **Memorias abiertas sin actividad prolongada:** se migran a **almacenamiento frío** (cold storage). El contenido sigue existiendo pero el acceso requiere un tiempo de recuperación (minutos a horas). Si el destinatario quiere revisitar una memoria archivada, se le notifica que está siendo recuperada.

Esto permite mantener la promesa de permanencia sin costos de almacenamiento insostenibles. El destinatario siempre puede volver — solo toma un poco más de tiempo si la memoria fue archivada.

### Memorias no abiertas — Política de protección
**NUNCA eliminar ni borrar memorias que no han sido abiertas.** Permanecen en almacenamiento activo indefinidamente.
- El custodio puede extender o renovar condiciones de entrega si es necesario

### ¿Qué pasa si el destinatario no abre?
- Recordatorios suaves periódicos (no spam)
- La memoria se mantiene disponible durante el periodo de expiración extendido
- El custodio puede ser notificado si la memoria no ha sido abierta después de cierto tiempo

---

## 2.6 Entregas Múltiples y Programadas

### Un creador, múltiples memorias
Un creador puede dejar varias memorias para el mismo o distintos destinatarios, cada una con su propia condición de apertura.

Ejemplo (escenario legado):
- Memoria 1: "Para cuando cumplas 15" → fecha fija
- Memoria 2: "Para cuando te gradúes" → evento, custodio activa
- Memoria 3: "Para cuando tengas tu primer hijo" → evento, custodio activa

---

## 2.7 Liberación por Fallecimiento o Incapacidad

### El check de liberación
Durante la creación (o en cualquier momento posterior), el creador puede activar una opción explícita:

> "Si fallezco o quedo en un estado en el que no pueda pensar o decidir por mí mismo, autorizo que mis memorias sean entregadas a sus destinatarios, incluso si no están terminadas."

Esta decisión es:
- **Opcional** — nunca forzada, pero presentada con claridad
- **Revocable** — el creador puede desactivarla en cualquier momento mientras tenga capacidad
- **Por memoria o global** — puede aplicarse a todas sus memorias o solo a algunas específicas

### Memorias inconclusas
Si el check está activado, las memorias en estado de borrador se liberan tal cual están. El destinatario recibe una indicación de que la memoria no fue completada:

> "Esta memoria estaba siendo preparada para ti. Aunque no fue terminada, quisimos entregártela tal como quedó."

Una memoria inconclusa de alguien que ya no está tiene un valor emocional propio — la imperfección es parte del mensaje.

### Reclamación por el destinatario
Si una persona se acerca a la plataforma preguntando si hay memorias para ella de un ser querido:

1. **Solicitud de reclamación** — la persona proporciona sus datos y los del creador
2. **Validación humana de identidad** — un miembro del equipo de Automemory verifica la identidad del solicitante (documento, relación con el creador, contexto)
3. **Verificación del estado del creador** — confirmar que el creador falleció o está incapacitado (certificado de defunción, documentación médica, o validación del custodio)
4. **Revisión del check de liberación** — solo se liberan memorias donde el creador activó la autorización
5. **Entrega** — si todo se valida, las memorias se entregan al destinatario

### Qué NO se libera
- Memorias donde el creador no activó el check de liberación
- Memorias destinadas a otras personas (solo se entregan las del solicitante)

### Consideración MVP
Para MVP, el check de liberación se presenta durante la creación. La reclamación por el destinatario puede ser un proceso manual (email a soporte + validación humana) antes de automatizarlo.

---

## 2.8 Seguridad de la Entrega

### Verificación de identidad del destinatario
- **MVP:** link único + **código de verificación enviado al email del destinatario**. El destinatario debe ingresar el código recibido en su correo antes de acceder al contenido. Aplica tanto para cápsula del tiempo como para legado.

### Protección del contenido
- Las memorias no son indexables ni públicas
- Los links no son predecibles (tokens criptográficamente seguros)
- El creador puede definir si la memoria es descargable o solo visible dentro de la plataforma

---

## 2.9 Casos Borde

| Caso | Solución |
|------|----------|
| El custodio queda inhabilitado sin haber designado sucesor | Las memorias permanecen sin entregar hasta que el destinatario contacte a la plataforma y demuestre su identidad (ver sección 2.7 Reclamación por el destinatario) |
| El destinatario cambió de email/teléfono | El custodio puede actualizar los datos de contacto del destinatario |
| El creador quiere modificar la memoria después de programarla | Permitido mientras no haya sido entregada. Después de la entrega, es inmutable |
| El creador quiere cancelar la entrega | Permitido en cualquier momento antes de la apertura |
| El destinatario es menor de edad | El custodio gestiona la entrega y decide el momento apropiado |

---

## Decisiones Abiertas

- [ ] Definir el diseño exacto de la notificación al destinatario (tono, formato)
- [ ] Definir límites de recordatorios para memorias no abiertas
- [ ] Definir política de herencia digital: ¿qué pasa con las memorias si la plataforma cierra? (conecta con Punto 4: Confianza y Permanencia)
