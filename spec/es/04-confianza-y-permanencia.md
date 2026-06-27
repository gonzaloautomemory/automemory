# Spec de Producto — Punto 4: Confianza y Permanencia

## Resumen

Este es el punto más crítico del producto. Todo el valor emocional de Automemory depende de una sola pregunta: **¿el destinatario va a poder vivir esta memoria en 15, 20 o 30 años?** Si la respuesta no es claramente sí, no hay producto. La confianza no es una característica — es la fundación sobre la que todo lo demás se construye.

Este spec define la postura del producto frente a la permanencia, los compromisos públicos con los usuarios, el modelo de propiedad de las memorias, y los planes de contingencia para los escenarios donde Automemory ya no esté.

---

## 4.1 Postura del Producto

### La promesa
**"Tus memorias existen mientras existamos, y si dejamos de existir, te las devolvemos antes."**

No prometemos "para siempre" — sería deshonesto. Prometemos:
1. **Permanencia activa** mientras la empresa opera
2. **Aviso con tiempo suficiente** si la empresa cierra (mínimo 6 meses)
3. **Portabilidad garantizada** — el usuario siempre puede exportar sus memorias
4. **Lealtad al usuario por sobre el negocio** — las decisiones de la empresa priorizan no romper la confianza emocional

### Confianza percibida vs. confianza real
- **Confianza real:** las garantías técnicas, legales y operacionales que aseguran que las memorias persistan
- **Confianza percibida:** lo que el usuario cree antes de pagar — comunicación clara, transparencia, señales públicas de compromiso

Ambas deben estar alineadas. Si la confianza percibida supera a la real, traicionamos. Si la real supera a la percibida, no convertimos.

### Contexto fundacional (transparencia)
Automemory comienza como un side project bootstrapped por sus fundadores (ingenieros de software con experiencia en big tech). El producto está pensado para crecer con inversión alineada con la visión de lealtad al usuario, no con presión de retornos cortoplacistas que comprometan la promesa de permanencia.

Esta transparencia se comunica al usuario — no como debilidad, sino como compromiso. El usuario debe saber con quién está construyendo su confianza.

---

## 4.2 Modelo de Propiedad

La propiedad de una memoria cambia según el estado:

| Estado de la memoria | Dueño |
|---------------------|-------|
| En creación / borrador | Creador |
| Programada (esperando entrega) | Creador |
| Entregada / abierta | **Destinatario** |

**Las memorias siempre pertenecen al creador desde su creación, sea gratuita o pagada.** Una vez entregada al destinatario, la propiedad pasa irrevocablemente a este.

### Implicaciones
- Las memorias **nunca son de la plataforma**. La plataforma es custodio, no dueña.
- Una vez entregada al destinatario, la propiedad pasa irrevocablemente a este — Automemory no puede acceder ni modificar el contenido sin consentimiento del destinatario
- El creador puede modificar o cancelar una memoria mientras esté bajo su propiedad (pre-entrega). Después de entregada, no puede revocarla — sería romper la confianza con el destinatario
- **La propiedad es irrevocable, pero el nivel de servicio depende del tier de pricing.** La memoria entregada vive en almacenamiento activo durante la ventana definida por el plan del creador (ver sección de pricing). Al vencerse esa ventana:
  - El destinatario (ya dueño) puede pagar la extensión para mantenerla en almacenamiento activo
  - Si nadie extiende, la memoria pasa a **deep archive** (nunca se elimina, pero el acceso normal se reemplaza por un proceso de recuperación especial)
  - El destinatario también puede eliminarla inmediatamente tras abrirla si no la desea (ver Punto 2.4)

La distinción clave es: **la propiedad del contenido no caduca, pero el nivel de acceso activo sí depende del pago vigente.** La memoria nunca se pierde — pero el costo de mantenerla accesible debe estar cubierto.

### Memorias gratuitas
La primera memoria es gratuita y **es del creador desde el primer momento**, con los mismos derechos de propiedad que una memoria pagada. La gratuidad aplica al acceso al servicio, no a la propiedad del contenido.

Sin embargo, las memorias gratuitas tienen **límites de uso** que la plataforma define explícitamente (ej. tamaño máximo, tipos de contenido, ventana de entrega máxima). Para memorias que excedan esos límites, el creador debe pagar un plan. La plataforma puede usar datos agregados y anonimizados de cualquier memoria (gratuita o pagada) para mejorar el producto, lo cual se comunica transparentemente.

---

## 4.3 Portabilidad de Memorias

### Exportación garantizada
**El usuario siempre puede exportar sus memorias.** En cualquier momento, sin justificación, sin fricción.

- **Formato:** paquete portable (zip) con archivos en formatos abiertos (texto plano, JPEG, MP3, etc.) + metadata estructurada (JSON con dedicatorias, fechas, destinatarios)
- **Disponibilidad:** desde el panel del usuario, descarga inmediata
- **Sin penalización:** exportar no cancela la memoria, no degrada el servicio, no genera friction
- **Aplica a creadores y destinatarios** — ambos pueden exportar las memorias que les corresponden

### Por qué esto es crítico
La portabilidad es la prueba más fuerte de que la plataforma no rehén al usuario. Si el usuario sabe que puede irse con todo en cualquier momento, confía más. Y si Automemory desaparece, el usuario ya tiene una copia local de lo importante.

---

## 4.4 Plan de Contingencia

### Si Automemory cierra
**Compromiso público:** en caso de cierre de la empresa, los usuarios recibirán un aviso con un mínimo de **6 meses de antelación** para distribuir, recuperar o compartir sus memorias antes del cierre definitivo.

Durante ese periodo:
- **Notificación proactiva** a todos los creadores y destinatarios (email + dentro de la plataforma)
- **Exportación facilitada** — herramientas para descargar todas las memorias en bloque
- **Entrega anticipada de memorias programadas** — el creador puede optar por entregar memorias pendientes antes del cierre, o el sistema puede entregarlas automáticamente en el último día
- **Transferencia de custodia** — si el creador tiene memorias bajo custodia, se notifica al custodio y se le da la opción de descargar las memorias bajo su responsabilidad

### Fideicomiso / Escrow técnico para escenarios de quiebra súbita
El compromiso de 6 meses de aviso solo funciona en cierres ordenados. Para escenarios de quiebra súbita, insolvencia o eventos imprevistos donde la empresa no pueda operar el periodo de aviso, **se debe contemplar desde el diseño un mecanismo de fideicomiso o escrow técnico que se active automáticamente** y permita:

- Mantener las memorias en almacenamiento frío con costos cubiertos por un periodo predefinido
- Activar exportación masiva automática a los usuarios
- Garantizar entrega de memorias programadas dentro de un periodo extendido

**Consideraciones para implementación:**
- Debe diseñarse desde el día uno — agregarlo después es prohibitivamente complejo
- Posibles formas: porcentaje del revenue mensual reservado en fideicomiso, acuerdo prepagado con proveedor de almacenamiento frío externo, código open source con plan de migración auto-activable
- No es necesariamente costoso si se diseña bien — debe escalar con el volumen de usuarios y revenue

Este mecanismo es lo que convierte la promesa de permanencia de "papel mojado" a un compromiso operacionalmente respaldado.

### Si Automemory es adquirida
Compromiso público: cualquier adquisición o cambio de control debe respetar los términos de servicio originales con los usuarios existentes. No se modifican retroactivamente las garantías de permanencia ni propiedad.

Si el nuevo dueño quiere cambiar términos para nuevos usuarios, es su derecho. Para los existentes, los términos originales son inviolables.

**Estructura legal como soporte del compromiso:**
Una promesa contractual estándar puede ser modificada por un comprador. Para que el compromiso de "términos originales inviolables" sea creíble y legalmente sostenible, **se debe estructurar la entidad legal y los contratos desde el inicio para hacer este compromiso resistente a la adquisición**. Opciones a evaluar:

- **Estructura de B-corp o equivalente local** que obligue legalmente a balancear lealtad al usuario con retorno financiero
- **Restricciones contractuales en los términos de servicio** que sobrevivan a cambios de control (con asesoría legal)
- **Cláusulas de "non-revocable user rights"** que limiten lo que un nuevo dueño puede cambiar para usuarios existentes
- **Fundación o entidad sin fines de lucro** para sostener el compromiso de permanencia (en escenarios extremos)

Esto es un riesgo activo del producto que requiere planificación legal temprana, no una decisión abierta a posponer.

### Alineación entre pricing y costos de almacenamiento a largo plazo
Una promesa de permanencia financiada con un pago único es estructuralmente insostenible si el almacenamiento de largo plazo no está modelado en el pricing. Para resolver este descalce, **el modelo de pricing se unifica para todos los escenarios (cápsula del tiempo y legado) y se construye sobre dos variables: duración de almacenamiento y volumen de contenido.**

**Principio:** ningún tier de pricing debe prometer permanencia que su precio no cubre. La duración y el volumen son las dos dimensiones que determinan el costo real, y por lo tanto deben determinar el precio.

### Modelo de pricing para MVP

| Plan | Cobertura | Precio (referencial) |
|------|-----------|----------------------|
| **Free** | 1 envío de memoria. Máximo 1 semana desde creación hasta entrega — si no se envía en ese plazo, los datos se borran. Contenido acotado (~200MB). El usuario puede crear más memorias en su cuenta, pero una vez gastado el envío gratis, debe pasar a plan pago para enviar nuevas. | $0 |
| **Estándar** | 1 memoria, entrega programada hasta 5 años, almacenamiento post-entrega de 5 años, hasta 1GB de contenido. | ~$19 |
| **Patrimonio** | 1 memoria, entrega programada hasta 30 años, almacenamiento post-entrega de 10 años, hasta 3GB de contenido. | ~$49 |
| **Add-on storage** | +$5 por GB adicional en cualquier plan | — |
| **Add-on extensión** | +$15 por cada +10 años de almacenamiento cuando se acerca el vencimiento (lo puede pagar el creador o el destinatario una vez entregada) | — |

### Lógica detrás del modelo
- **Tres tiers son suficientes para MVP** — minimiza fricción de decisión y permite validar el mercado antes de complejizar
- **El plan Estándar cubre la mayoría de los casos** — cápsulas del tiempo casuales y memorias emotivas de mediano plazo
- **Patrimonio cubre el caso de legado** — entrega futura programable a décadas, con storage post-entrega que permite al destinatario vivir la memoria con tiempo
- **Add-ons mantienen la matemática alineada con costo real** — quien usa más storage paga más
- **La extensión al vencimiento da una salida sin romper la promesa** — el destinatario (ya dueño) puede mantener viva la memoria pagando una fracción
- **Sin renovación, la memoria pasa a deep archive perpetuo** — nunca se elimina (ver política de almacenamiento en Punto 2)

### Caso especial: continuidad de pago en legado
Para escenarios de legado donde el creador puede no estar disponible para extender el plan (ej. enfermedad terminal), el creador puede **pre-pagar extensiones desde el inicio** o **designar al custodio como responsable de la extensión** al momento de configurar la custodia.

El detalle del modelo de pricing se desarrolla en el Punto 6: Modelo de Negocio.

### Si un proveedor de infraestructura falla
A nivel producto, lo que se necesita garantizar — independiente de cómo se implemente técnicamente:

- **Permanencia ante caídas:** las memorias no se pierden ante la falla de un proveedor. Esto requiere algún tipo de redundancia de almacenamiento (geográfica, multi-proveedor, o ambas — la decisión técnica se aborda en el spec técnico).
- **Recuperabilidad documentada:** debe existir un procedimiento claro para recuperar todas las memorias en caso de falla mayor de un proveedor, ejecutable por el equipo en tiempo razonable.
- **Distinción entre disponibilidad y permanencia:** la promesa central del producto es **permanencia** (las memorias existen en 15+ años), no **disponibilidad continua** (las memorias son accesibles 24/7 sin downtime). Las degradaciones temporales de acceso son aceptables si las memorias siguen seguras.
- **Comunicación honesta al usuario:** la página de "Cómo cuidamos tus memorias" comunica claramente la promesa (siempre recuperable) sin prometer lo que no se garantiza (siempre disponible).

La decisión específica entre estrategias técnicas (single-cloud con backups robustos vs. multi-cloud desde el inicio) se evalúa en el spec técnico, balanceando costo, complejidad operacional y nivel de garantía. Lo importante a nivel producto es que **cualquier solución técnica elegida debe cumplir estos requisitos.**

---

## 4.5 Marco Legal y Ético

### Cumplimiento legal
Automemory opera bajo el marco legal de los países donde se ofrece el servicio (Chile inicialmente, expandiéndose a Latam, Brasil, USA). Esto implica:

- Cumplimiento con leyes de protección de datos (GDPR en Europa, LGPD en Brasil, leyes locales en Chile y USA)
- Cumplimiento con solicitudes legales legítimas (órdenes judiciales, herencia digital)
- Documentación clara de jurisdicción y términos aplicables

### Postura ante solicitudes legales
La postura es **cumplir con el marco legal aplicable mientras protegemos al usuario lo máximo posible dentro de la ley**. Esto incluye:

- Transparencia con el usuario cuando es legalmente posible notificarle (ej. transparency reports)
- Resistir solicitudes que excedan la ley
- No entregar contenido sin orden judicial válida
- Documentar cada solicitud recibida y cómo se manejó

### Decisiones éticas que pueden chocar con el negocio
Se reconoce explícitamente que habrá decisiones donde lo ético y lo financieramente óptimo no coincidan. La postura del producto es **priorizar lo ético**, dentro del flujo de caja sostenible que permita seguir operando. La pérdida de confianza es irreversible — un mal manejo público destruye más valor que cualquier ahorro.

---

## 4.6 Validador de Contenido Dañino

### El problema
El producto puede ser usado para:
- Acoso emocional asíncrono (memorias con contenido manipulador, abusivo, amenazante)
- Manipulación post-mortem (mensajes hechos para herir al destinatario en el peor momento)
- Contenido ilegal (pornografía infantil, incitación a la violencia)
- Suplantación de identidad
- Material que viole derechos de terceros (música con copyright, imágenes de personas sin consentimiento)

### Estrategia de validación
Se implementa un **validador de contenido dañino** que opera en múltiples capas, **calibrado para minimizar falsos positivos en contenido emocionalmente sensible**:

1. **Validación automática en el momento de creación** — escaneo de texto, audio (transcripción + análisis), imágenes y videos contra patrones de contenido dañino conocido. **La sensibilidad debe estar calibrada para tolerar lenguaje emocional crudo, vulnerabilidad expresiva, despedidas, expresiones de dolor o ira legítimas** que son parte natural del propósito del producto. El validador automático debe ser conservador en lo que flaggea — preferir un falso negativo a un falso positivo en contenido emocional.
2. **Reportes del destinatario** — el destinatario puede reportar una memoria como dañina, lo que dispara revisión humana
3. **Revisión humana como filtro real** — el escaneo automático nunca bloquea ni elimina contenido por sí solo en casos ambiguos. Solo flaggea para revisión humana. El humano decide. Esto protege la autenticidad emocional del producto frente al riesgo de censura algorítmica.
4. **Bloqueo del creador en casos extremos** — solo tras revisión humana, no por decisión automática. Usuarios que crean contenido inequívocamente dañino son bloqueados de la plataforma

### Tensión con la privacidad
La validación de contenido implica que la plataforma "lee" lo que el usuario crea. Esto debe ser comunicado transparentemente al usuario:
- El escaneo automático es para detección de contenido dañino, no para minería de datos comercial
- La revisión humana solo ocurre en casos disparados por reportes o por flags de validación automática
- Las memorias entregadas y abiertas no son revisadas activamente (la propiedad ya es del destinatario)

### MVP — Operación realista
La operación de Trust & Safety debe escalarse con honestidad. Para MVP, dado que el equipo opera con recursos limitados (bootstrapped, side project), se define el siguiente nivel de servicio:

- **Validación automática desde el día uno** — escaneo básico usando servicios de moderación de contenido maduros y probados, no modelos custom. Cubre patrones obvios: contenido ilegal, amenazas explícitas, abuso evidente. La selección del proveedor específico se aborda en el spec técnico.
- **Bloqueo automático preventivo solo en casos inequívocos** — la validación automática nunca bloquea por casos ambiguos. Solo actúa por sí sola cuando los servicios maduros tienen alta confianza en detección de contenido inequívocamente ilegal.
- **Revisión humana en best-effort dentro de 48-72 horas** — durante MVP, los reportes pasan a revisión humana en ese rango. No prometemos 24/7 ni respuesta inmediata.
- **Equipo de revisión = los fundadores en MVP** — escalando a equipo dedicado cuando el volumen lo justifique.
- **Comunicación transparente al usuario** — al momento de reportar contenido, el usuario ve claramente el tiempo de respuesta esperado. No se promete lo que no se puede cumplir.
- **Evolución del nivel de servicio** — a medida que el volumen y el revenue crecen, se contrata equipo dedicado, se reducen los tiempos de respuesta, y se aumenta la sofisticación de los validadores automáticos.

Este enfoque protege la promesa de confianza del producto sin comprometer la operación con expectativas insostenibles.

---

## 4.7 Señales Públicas de Confianza

### Comunicación al usuario
La confianza no se asume — se gana con comunicación constante y transparente:

- **Página de "Cómo cuidamos tus memorias"** — explica en lenguaje claro el modelo de propiedad, el plan de contingencia, las garantías técnicas
- **Términos de servicio en lenguaje humano** — además del legal, una versión leíble para personas normales
- **Reportes periódicos de transparencia** — solicitudes legales recibidas, incidentes técnicos, cambios importantes
- **Estado del servicio público** — uptime, disponibilidad, incidentes (status page)

### Compromisos públicos verificables
Algunos compromisos se documentan públicamente y se mantienen visibles:
- "Mínimo 6 meses de aviso si cerramos"
- "Tus memorias siempre exportables"
- "Nunca compartimos contenido sin orden judicial válida"
- "Validamos contra contenido dañino"

Estos compromisos se incluyen en términos de servicio y son referenciables públicamente.

---

## 4.8 Riesgos Reconocidos (Spec Producto)

Los riesgos técnicos detallados se abordan en el spec técnico. A nivel producto, se reconocen explícitamente los siguientes riesgos a manejar:

| Riesgo | Estrategia general |
|--------|--------------------|
| Dependencia de un solo proveedor de cloud | Estrategia de multi-cloud o portabilidad técnica (detalle en spec técnico) |
| Obsolescencia de formatos de archivo a largo plazo | Estandarización a formatos abiertos + plan de migración periódica (detalle en spec técnico) |
| Pérdida geográfica de datos (catástrofe regional) | Redundancia geográfica (detalle en spec técnico) |
| Cambios regulatorios que afecten la operación | Monitoreo legal continuo, adaptación proactiva |
| Pérdida de financiamiento antes de break-even | Modelo bootstrapped controlado + plan de contingencia documentado |
| Destinatario inalcanzable a largo plazo (cambió email, falleció antes de abrir) | Política de custodia + extensión por custodio + reclamación validada por familiares |
| Pérdida del custodio sin sucesor | Reclamación validada por destinatario (definida en Punto 2: Entrega) |
| Disputas familiares sobre acceso a memorias | Política clara de propiedad post-entrega + validación humana en casos ambiguos |
| Adquisición que comprometa la visión original | Compromiso público de respetar términos originales para usuarios existentes |

---

## Decisiones Abiertas

- [ ] Definir el copy exacto de la página de "Cómo cuidamos tus memorias"
- [ ] Definir el formato y la frecuencia de los reportes de transparencia
- [ ] Definir el flujo de exportación detallado (UX, formato exacto del paquete)
- [ ] Definir la política específica de qué tipos de contenido se rechazan en validación
- [ ] **(Riesgo activo, no posponible)** Definir la estructura legal de la entidad para soportar la promesa de permanencia (B-corp, fundación, restricciones contractuales) — requiere asesoría legal temprana
- [ ] Definir si se ofrece algún mecanismo de "seguro" externo a la plataforma (ej. backup de memorias importantes en almacenamiento independiente como un Archive.org-style trust)
