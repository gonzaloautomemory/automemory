# Spec de Producto — Punto 5: Colaboración

> ⚠️ **NO ES MVP.** Toda esta funcionalidad es post-MVP en su totalidad. Este spec documenta la visión de producto y los requisitos para cuando se implemente, pero **ningún elemento de colaboración estará disponible en el MVP**. El MVP se enfoca exclusivamente en memorias creadas por un único creador.

## Resumen

La colaboración convierte una memoria individual en un **retrato colectivo**. Es la diferencia entre "lo que tu papá te dejó" y "lo que tu papá, sus amigos de universidad, su hermana y su mejor amigo te dejaron sobre quién era él". En el escenario de legado, esto es transformador. En cápsula del tiempo, agrega calidez a regalos compartidos.

Este punto define cómo otros podrán sumar capas a una memoria sin comprometer la intención del creador principal ni la autenticidad del contenido — una vez que se implemente post-MVP.

---

## 5.1 Casos de Uso

### Legado colaborativo
Un grupo de amigos suma sus recuerdos sobre alguien que ya no está, construyendo un retrato emocional más rico que una sola perspectiva.

> Ejemplo: la pareja de un padre fallecido crea una memoria para sus hijos. Invita a los amigos de universidad, hermanos y colegas a sumar sus propios recuerdos: anécdotas, audios, fotos del padre que la pareja no tenía. Los hijos reciben un retrato multidimensional.

### Regalo grupal
Un grupo de personas crea conjuntamente una memoria para alguien que cumple años, se casa, se gradúa, etc.

> Ejemplo: 10 amigos crean una cápsula del tiempo para el cumpleaños número 50 de su amigo. Cada uno suma su propia capa.

### Legado pre-mortem con contribuciones de terceros
El creador principal (ej. una persona con enfermedad terminal) invita a familiares cercanos a contribuir mientras él está creando su propia memoria — para que el destinatario reciba la voz del creador acompañada de las voces de quienes lo rodearon.

---

## 5.2 Roles en la Colaboración

### Creador principal
- Persona que inicia la memoria y define su propósito, destinatario y momento de entrega
- Tiene **control total**: invita, aprueba, edita o rechaza contribuciones
- Decide qué contribuciones se incluyen en la entrega final
- Es la única persona que puede modificar la estructura narrativa general

### Colaborador
- Persona invitada por el creador principal a sumar contenido
- Puede aportar: textos, fotos, audios, videos, canciones — el mismo tipo de inputs que el creador principal
- **No puede ver el contenido completo de la memoria** — solo su propia contribución (privacidad)
- No tiene visibilidad sobre quiénes son los otros colaboradores (a menos que el creador principal lo permita explícitamente)
- Puede retirarse en cualquier momento antes de la entrega

### Custodio
- Tal como en el escenario de legado individual, el custodio puede ser asignado en memorias colaborativas
- Si el creador principal queda inhabilitado, el custodio asume la coordinación de las contribuciones pendientes

---

## 5.3 Flujo de Colaboración

### Invitación
1. El creador principal invita a colaboradores por email (o link compartible)
2. La invitación incluye:
   - Quién está haciendo la memoria
   - Para quién es (puede ser opcional revelarlo, según privacidad)
   - Qué tipo de contribución se espera (libre, o con guía específica)
   - Fecha límite para contribuir (si aplica)
3. El colaborador acepta y entra a su propio flujo de contribución (similar al flujo de creación del punto 1, pero más acotado)

### Contribución
- El colaborador pasa por su propia mini-entrevista de captura de esencia (más corta, enfocada en su relación con el destinatario)
- Aporta su contenido en los formatos disponibles
- La IA opera como editor empático también para los colaboradores
- El colaborador previsualiza su contribución antes de enviarla

### Aprobación del creador principal
- Cada contribución llega al creador principal para revisión
- El creador puede aprobar, rechazar, o pedir cambios
- En caso de rechazo, se notifica al colaborador con respeto y explicación opcional
- El creador puede decidir el orden y posición de cada contribución en la narrativa final

### Configuración delegable
El creador puede definir reglas de aprobación más laxas si lo desea:
- **Aprobación manual** (default): cada contribución requiere su OK
- **Aprobación automática**: todas las contribuciones de colaboradores invitados pasan directo (útil para grupos pequeños de confianza)

---

## 5.4 Privacidad entre Colaboradores

Por defecto, los colaboradores **no se ven entre sí**. Esto es importante porque:
- Permite contribuciones honestas y vulnerables sin presión de grupo
- Protege al creador principal de dinámicas grupales tóxicas
- Cada contribución es una conversación privada entre el colaborador y el creador

### Niveles de visibilidad (configurables por el creador principal)
- **Privado total** (default): los colaboradores no saben de la existencia de otros
- **Lista visible**: los colaboradores saben quiénes son los otros, pero no ven sus contribuciones
- **Todos ven todo**: los colaboradores ven las contribuciones de los demás (útil para regalos grupales coordinados)

---

## 5.5 Experiencia del Destinatario

### Transparencia sobre los colaboradores
El destinatario, al recibir la memoria, sabe que es **colaborativa**. La experiencia presenta:
- El creador principal como el "anfitrión" de la memoria
- Las contribuciones de otros, identificadas claramente (con nombre y relación, si fue compartido)
- Opción del creador principal de mantener algunas contribuciones anónimas si así fue acordado

### Estructura narrativa
La memoria colaborativa no es un agregado caótico de contribuciones. El creador principal (con asistencia de IA) define una **estructura narrativa** que integra las contribuciones de forma coherente:
- Las contribuciones pueden agruparse por momentos, por relación, por tipo
- La IA puede sugerir un orden basado en el contenido
- El creador siempre aprueba la estructura final

---

## 5.6 Colaboración Post-mortem

### El caso especial
Tras el fallecimiento del creador, otras personas (familia, amigos) pueden querer agregar contribuciones a una memoria existente o crear una nueva memoria colectiva sobre el creador, para entregarla a otros destinatarios.

### Flujo
- **Solo a través del custodio** — el custodio es la única figura que puede autorizar nuevas contribuciones a memorias del creador fallecido
- **Nuevas memorias colectivas** — un grupo puede crear una nueva memoria con el fallecido como tema central. En este caso, no hay creador principal viviente — el "anfitrión" se elige democráticamente o por designación previa del fallecido (si hubo)
- **Distinción clara para el destinatario** — las contribuciones póstumas deben estar marcadas como tales. No se puede dar la impresión de que el creador fallecido aprobó algo que no aprobó en vida

### Consentimiento previo
El creador puede definir, durante la creación de sus memorias, si autoriza contribuciones post-mortem:
- **Sí, abiertas** (cualquier persona autorizada por el custodio puede sumar)
- **Sí, lista cerrada** (solo personas pre-aprobadas por el creador en vida)
- **No** (la memoria queda como el creador la dejó)

---

## 5.7 Validación de Contenido en Colaboraciones

El validador de contenido dañino (Punto 4.6) **aplica igual a contribuciones de colaboradores**. Casos especiales:

- Una contribución puede ser bloqueada automáticamente si viola los límites
- El creador principal recibe notificación de contribuciones flaggeadas
- El colaborador no se entera del bloqueo a menos que el creador decida comunicárselo
- Disputas entre creador principal y colaborador sobre el contenido se resuelven con la decisión final del creador principal — su memoria, su decisión

---

## 5.8 Roadmap de Implementación (todo post-MVP)

Toda la funcionalidad de colaboración se implementa post-MVP. Dentro de post-MVP, se propone una secuenciación gradual:

### Fase 1 (primera implementación post-MVP)
- Colaboración disponible solo en plan **Patrimonio** — porque agrega complejidad y costo operacional
- Máximo de colaboradores por memoria: **10** (suficiente para casos típicos, evita ingenierías de escala temprana)
- Solo nivel de privacidad **privado total** (los colaboradores no se ven entre sí)
- Aprobación manual obligatoria de cada contribución
- Sin colaboración post-mortem en esta fase (requiere flujos legales adicionales)

### Fase 2 (evolución posterior)
- Colaboración en plan Estándar también
- Niveles de visibilidad configurables (privado/lista visible/todos ven todo)
- Aprobación automática opcional
- Colaboración post-mortem con autorización del custodio
- Más colaboradores por memoria
- Flujos de coordinación entre colaboradores (chat, notas internas)

---

## Decisiones Abiertas

- [ ] Definir el copy de las invitaciones a colaborar (debe sentirse como una invitación cálida, no transaccional)
- [ ] Definir cómo se presentan visualmente las contribuciones de colaboradores en la experiencia de apertura
- [ ] Definir si el colaborador puede ver el resultado final de la memoria una vez entregada (con consentimiento del destinatario)
- [ ] Explorar si los colaboradores también tienen costos asociados o si el creador principal cubre todo
- [ ] Definir mecanismo de "recordatorio" a colaboradores que no han enviado su contribución cerca de la fecha límite
