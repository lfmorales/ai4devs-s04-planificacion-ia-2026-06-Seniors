No reescribo la story; solo listo lo que falta o queda asumido. Lo agrupo por categorías.

Edge cases no cubiertos

- Token expirado / refresh: el OAuth de Google entrega un access_token de vida corta y un refresh_token. No hay criterio sobre qué pasa cuando el access_token caduca ni sobre el uso/rotación del refresh_token. Si Google no devuelve refresh_token (p. ej. el usuario ya había autorizado antes y no se fuerza prompt=consent), la conexión quedaría "muerta" sin que nadie lo detecte.
- Permisos parciales: Google permite que el usuario marque/desmarque scopes individualmente en la pantalla de consentimiento. No hay criterio para "autorizó pero NO concedió el scope de escritura en Calendar" → FlowSync quedaría conectado pero incapaz de crear eventos.
- Revocación externa: el usuario revoca el acceso desde su cuenta de Google (no desde FlowSync). El token deja de ser válido de golpe; no hay escenario que cubra cómo se detecta ni cómo se le comunica.
- Reconexión / ya conectado: ¿qué pasa si el usuario ya tiene Google conectado y vuelve a iniciar el flujo? ¿Se sobrescriben tokens, se duplica la conexión, es idempotente?
- Cuenta de Google distinta: conecta hoy la cuenta A y mañana la cuenta B. ¿Qué pasa con los eventos ya creados en el calendario de A? No definido.
- Callback OAuth fallido: error en el redirect (timeout, state no coincide, code ya canjeado, code expirado). Solo se cubre "deniego o cancelo", no el fallo técnico del intercambio code→token.
- Sesión perdida durante el flujo: el usuario tarda y su sesión de FlowSync caduca mientras está en la pantalla de Google; al volver, ¿a quién se asocia el token?

Supuestos implícitos (no escritos)

- Una sola cuenta de Google por usuario (relación 1:1). El PRD no lo dice explícitamente, pero la story lo presupone.
- "Almacenan de forma segura" se asume como cifrado en reposo, pero el criterio no es verificable como está: no define qué significa "seguro" en términos comprobables (cifrado, no logueo del token, no exposición en respuestas de API).
- Existe un único calendario destino (el primario del usuario). No se contempla elegir entre varios calendarios.
- El scope solicitado es de lectura+escritura de Calendar — coherente con el PRD §3.5/§8, pero la story no nombra el scope concreto, lo que deja ambiguo si pide más permisos de los necesarios (principio de mínimo privilegio).
- La conexión es un prerrequisito de la sincronización, no un disparador retroactivo: no se dice si al conectar se sincronizan las tareas con fecha límite ya existentes o solo las futuras. Este es un hueco importante y conecta con la story de "tareas con fecha límite aparecen como eventos".

Escenarios faltantes (criterios que faltarían)

- Visibilidad del estado de conexión: no hay criterio para que el usuario vea si está conectado o no (indicador en la UI). Sin esto, "desconectar" (otra story) no tiene punto de partida observable.
- Backfill al conectar: ¿se crean eventos para las tareas con fecha límite que ya existían antes de conectar? Sí/no debería ser un criterio explícito.
- Manejo de errores transitorios durante el propio OAuth (Google caído en mitad del flujo) — la story hermana de sincronización sí cubre "API caída", pero la conexión inicial no.
- Concurrencia / state y CSRF: validación del parámetro state del OAuth como criterio de seguridad (hoy implícito).

Dependencias y riesgos no mencionados

- Configuración en Google Cloud Console (proyecto OAuth, pantalla de consentimiento, credenciales) — el PRD §7 lo marca como riesgo de setup; la story no lo refleja como dependencia previa.
- Estado de verificación de la app de Google: si la app OAuth está en modo "testing" o sin verificar, Google limita a usuarios de prueba y/o muestra la pantalla "app no verificada". Riesgo real para usuarios reales (criterio de éxito del MVP: ≥40% conectan).
- Pantalla de consentimiento y scopes sensibles: Calendar es scope sensible/restringido → puede requerir security assessment de Google. Riesgo de calendario/proceso, no técnico.
- Almacenamiento seguro de tokens depende de infraestructura de cifrado/secrets que el PRD menciona pero la story no enlaza.
- Zonas horarias (PRD §7) — no afecta a la conexión en sí, pero la conexión habilita la creación de eventos, donde el riesgo aparece. Dependencia aguas abajo.
- Rate limits de la API de Google (PRD §7) — relevante si la conexión dispara un backfill masivo.

Lo que asumí al leer la story

- Que "conectar" implica scope de escritura, no solo lectura (la story dice "leer y escribir").
- Que es 1 usuario → 1 cuenta de Google → 1 calendario primario.
- Que "tokens seguros" = cifrado en reposo + no exposición en logs/respuestas.
- Que el flujo es interactivo y manual (lo inicia el usuario), no automático.

Recomendación accionable: dos huecos merecen decisión de producto antes de aceptar la story — (1) ¿se hace backfill de tareas existentes al conectar? y (2) ¿qué ocurre con tokens caducados/revocados/refresh?. El resto puede entrar como criterios adicionales o como notas técnicas en el refinamiento. Ninguno de estos los inventé como features: salen de tensiones reales entre la story y el PRD §3.5/§4/§7.

¿Quieres que incorpore alguno de estos como criterios nuevos en la story del backlog.md, o que los añada a la sección de Preguntas abiertas?
