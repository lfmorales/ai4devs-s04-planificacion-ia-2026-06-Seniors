## Autenticación y gestión de cuenta

### Como visitante, quiero crear una cuenta con email y contraseña, para empezar a usar FlowSync con mis tareas guardadas de forma privada

- **Dado** que estoy en la pantalla de registro sin cuenta, **cuando** introduzco un email no registrado y una contraseña de al menos 8 caracteres y confirmo, **entonces** se crea mi cuenta y llego a la pantalla de bienvenida que explica en una frase qué hace FlowSync y me invita a crear mi primera tarea.
- **Dado** que estoy en la pantalla de registro, **cuando** introduzco una contraseña de menos de 8 caracteres, **entonces** el sistema rechaza el registro y muestra un mensaje comprensible indicando el mínimo de 8 caracteres.
- **Dado** que introduzco un email que ya está registrado, **cuando** intento crear la cuenta, **entonces** el sistema me indica que el email ya existe y me ofrece ir al inicio de sesión.
- **Dado** que introduzco un email con formato inválido *(asumido)*, **cuando** intento crear la cuenta, **entonces** el sistema rechaza el registro y muestra un mensaje de validación comprensible, no un error técnico.

Trazabilidad: PRD §3.1

### Como usuario registrado, quiero iniciar sesión con mi email y contraseña, para acceder a mis tareas privadas desde cualquier navegador

- **Dado** que tengo una cuenta y estoy en la pantalla de inicio de sesión, **cuando** introduzco mi email y contraseña correctos, **entonces** se abre mi sesión (mediante token de acceso) y accedo a mi listado de tareas.
- **Dado** que estoy en la pantalla de inicio de sesión, **cuando** introduzco una contraseña incorrecta o un email no registrado, **entonces** el sistema rechaza el acceso y muestra un mensaje comprensible sin revelar cuál de los dos campos es erróneo *(asumido)*.
- **Dado** que he iniciado sesión, **cuando** accedo a mis datos, **entonces** solo veo mis propias tareas y nunca las de otro usuario.
- **Dado** que dejo campos obligatorios vacíos, **cuando** intento iniciar sesión, **entonces** el sistema señala el campo faltante con un mensaje comprensible.

Trazabilidad: PRD §3.1

### Como usuario autenticado, quiero cerrar sesión, para que nadie con acceso al mismo dispositivo pueda ver o modificar mis tareas

- **Dado** que tengo una sesión abierta, **cuando** elijo cerrar sesión, **entonces** mi token de acceso deja de ser válido y vuelvo a una pantalla pública (inicio de sesión).
- **Dado** que he cerrado sesión, **cuando** intento acceder de nuevo a mi listado de tareas sin volver a autenticarme, **entonces** el sistema me redirige al inicio de sesión y no muestra ningún dato de mi cuenta.
- **Dado** que he cerrado sesión, **cuando** vuelvo a iniciar sesión con mis credenciales, **entonces** recupero el acceso a mis tareas tal como estaban.

Trazabilidad: PRD §3.1

## Gestión de tareas (CRUD y estados)

### Como usuario autenticado, quiero crear una tarea indicando al menos un título, para registrar un pendiente sin tener que apuntarlo en otra herramienta

- **Dado** que estoy autenticado y en el formulario de nueva tarea, **cuando** introduzco un título y confirmo, **entonces** la tarea se crea con estado `pending` y aparece en mi listado.
- **Dado** que estoy en el formulario de nueva tarea, **cuando** confirmo sin haber escrito un título, **entonces** el sistema rechaza la creación y muestra un mensaje comprensible indicando que el título es obligatorio.
- **Dado** que estoy creando una tarea, **cuando** añado también una descripción y/o una fecha límite, **entonces** la tarea se guarda con esos campos, que son opcionales.
- **Dado** que creo una tarea sin descripción ni fecha límite, **cuando** confirmo, **entonces** la tarea se crea correctamente igualmente, ya que solo el título es obligatorio.

Trazabilidad: PRD §3.2

### Como usuario autenticado, quiero ver el listado de mis tareas, para saber de un vistazo qué tengo pendiente sin mirar varias herramientas

- **Dado** que estoy autenticado y tengo tareas creadas, **cuando** entro a mi listado, **entonces** veo mis tareas con al menos su título, estado y fecha límite *(asumido)*.
- **Dado** que tengo hasta 200 tareas, **cuando** abro el listado, **entonces** se carga en menos de 1 segundo.
- **Dado** que estoy autenticado, **cuando** abro mi listado, **entonces** solo veo mis propias tareas y nunca las de otro usuario.

Trazabilidad: PRD §3.2

### Como usuario autenticado, quiero editar cualquier campo de una tarea existente, para mantenerla al día cuando cambian sus detalles sin tener que recrearla

- **Dado** que tengo una tarea creada, **cuando** modifico su título, descripción o fecha límite y guardo, **entonces** el listado refleja los nuevos valores.
- **Dado** que estoy editando una tarea, **cuando** borro el título y guardo, **entonces** el sistema rechaza el cambio y muestra un mensaje comprensible indicando que el título es obligatorio.
- **Dado** que estoy editando una tarea, **cuando** elimino su fecha límite o su descripción y guardo, **entonces** la tarea se guarda sin esos campos, por ser opcionales.

Trazabilidad: PRD §3.2

### Como usuario autenticado, quiero borrar una tarea, para quitar del listado lo que ya no es relevante y no acumular ruido

- **Dado** que tengo una tarea en mi listado, **cuando** la borro, **entonces** desaparece de mi listado y deja de contar entre mis tareas.
- **Dado** que solicito borrar una tarea, **cuando** se me pide confirmación *(asumido)*, **entonces** la tarea solo se elimina si confirmo la acción.
- **Dado** que he borrado una tarea, **cuando** vuelvo a cargar el listado, **entonces** la tarea sigue sin aparecer.

Trazabilidad: PRD §3.2

### Como usuario autenticado, quiero cambiar el estado de una tarea entre pending, completed y archived, para reflejar su progreso y dejar de ver lo que ya terminé

- **Dado** que tengo una tarea en estado `pending`, **cuando** la marco como completada, **entonces** su estado pasa a `completed` y el cambio se refleja en el listado.
- **Dado** que tengo una tarea, **cuando** la archivo, **entonces** su estado pasa a `archived`.
- **Dado** que una tarea está en `completed` o `archived`, **cuando** la devuelvo a pendiente, **entonces** su estado vuelve a `pending` *(asumido)*.
- **Dado** que cambio el estado de una tarea, **cuando** consulto sus valores admitidos, **entonces** solo se aceptan los estados `pending`, `completed` o `archived`.

Trazabilidad: PRD §3.2

## Organización y filtrado

### Como usuario autenticado, quiero filtrar mis tareas por estado, para concentrarme solo en lo pendiente sin que me distraiga lo ya completado o archivado

- **Dado** que tengo tareas en distintos estados, **cuando** filtro por `pending`, **entonces** el listado muestra únicamente las tareas pendientes.
- **Dado** que tengo tareas en distintos estados, **cuando** filtro por `completed` o por `archived`, **entonces** el listado muestra únicamente las tareas de ese estado.
- **Dado** que tengo un filtro de estado aplicado, **cuando** lo quito, **entonces** el listado vuelve a mostrar todas mis tareas.
- **Dado** que aplico un filtro por estado, **cuando** ninguna tarea coincide con ese estado, **entonces** veo un resultado vacío comprensible en lugar de un listado en blanco sin explicación *(asumido)*.

Trazabilidad: PRD §3.3

### Como usuario autenticado, quiero ver un estado vacío con una invitación cuando no tengo tareas, para saber cómo empezar en lugar de encontrarme una pantalla en blanco

- **Dado** que acabo de crear mi cuenta y no tengo ninguna tarea, **cuando** abro mi listado, **entonces** veo un estado vacío con una invitación a crear mi primera tarea.
- **Dado** que tenía tareas pero las archivé todas, **cuando** abro mi listado sin filtros, **entonces** veo el estado vacío con la invitación a crear una tarea.
- **Dado** que estoy en el estado vacío, **cuando** acepto la invitación a crear una tarea, **entonces** llego al formulario de nueva tarea.

Trazabilidad: PRD §3.3

## Exportación

### Como usuario autenticado, quiero exportar mis tareas a un archivo CSV, para llevarme mis datos y conservarlos fuera de FlowSync

- **Dado** que tengo tareas creadas, **cuando** solicito la exportación, **entonces** obtengo un archivo CSV que incluye, como mínimo, título, descripción, estado y fecha límite de cada tarea.
- **Dado** que solicito la exportación, **cuando** se genera el CSV, **entonces** este contiene únicamente mis propias tareas y ninguna de otro usuario.
- **Dado** que tengo tareas con descripción o fecha límite vacías, **cuando** exporto, **entonces** esas celdas aparecen vacías en el CSV sin que la exportación falle *(asumido)*.
- **Dado** que no tengo ninguna tarea, **cuando** solicito la exportación, **entonces** obtengo un CSV con solo la cabecera de columnas, sin error *(asumido)*.

Trazabilidad: PRD §3.4

## Sincronización con Google Calendar

### Como usuario autenticado, quiero conectar mi cuenta de Google a FlowSync mediante OAuth, para autorizar la sincronización de mis tareas con mi calendario

- **Dado** que estoy autenticado y mi cuenta de Google no está conectada, **cuando** inicio la conexión y completo la autorización OAuth con Google, **entonces** FlowSync queda autorizado a leer y escribir en mi Google Calendar y mis tokens se almacenan de forma segura.
- **Dado** que estoy en el flujo de autorización OAuth, **cuando** deniego los permisos o cancelo, **entonces** la cuenta de Google no queda conectada y FlowSync me lo indica de forma comprensible.
- **Dado** que tengo mi cuenta de Google conectada, **cuando** consulto mis datos, **entonces** mis tokens de Google nunca son accesibles por otro usuario.

Trazabilidad: PRD §3.5

### Como usuario autenticado, quiero que mis tareas con fecha límite aparezcan como eventos en mi Google Calendar, para ver en un solo sitio qué tengo que hacer hoy sin copiar nada a mano

- **Dado** que tengo mi cuenta de Google conectada, **cuando** creo una tarea con fecha límite, **entonces** se crea el evento correspondiente en mi Google Calendar (el evento toma el título de la tarea como título del evento *(asumido)*).
- **Dado** que tengo tareas sin fecha límite, **cuando** las creo o edito, **entonces** no se genera ningún evento en el calendario.
- **Dado** que estoy creando una tarea con fecha límite, **cuando** la API de Google no está disponible o devuelve error, **entonces** la tarea se guarda igualmente en FlowSync y la sincronización se reintenta más tarde.
- **Dado** que ocurre una operación de sincronización con Google, **cuando** termina con éxito o con fallo, **entonces** queda registrada en logs para poder diagnosticar incidencias.

Trazabilidad: PRD §3.5

### Como usuario autenticado, quiero que al cambiar la fecha de una tarea se actualice su evento en Google Calendar, para que el calendario refleje siempre la fecha real sin que yo lo edite a mano

- **Dado** que una tarea con fecha límite ya tiene su evento en el calendario, **cuando** cambio su fecha límite en FlowSync, **entonces** el evento se actualiza a la nueva fecha.
- **Dado** que una tarea no tenía fecha límite y por tanto no tenía evento, **cuando** le asigno una fecha límite, **entonces** se crea su evento en el calendario.
- **Dado** que actualizo la fecha de una tarea, **cuando** la API de Google no está disponible o devuelve error, **entonces** el cambio se guarda en FlowSync y la sincronización del evento se reintenta más tarde.

Trazabilidad: PRD §3.5

### Como usuario autenticado, quiero que al completar o borrar una tarea su evento en Google Calendar deje de figurar, para que el calendario no me muestre como pendiente algo que ya resolví o eliminé

- **Dado** que una tarea con fecha límite tiene su evento en el calendario, **cuando** borro la tarea en FlowSync, **entonces** el evento correspondiente se elimina del calendario.
- **Dado** que una tarea con fecha límite tiene su evento en el calendario, **cuando** la marco como completada, **entonces** el evento se elimina o se marca según corresponda.
- **Dado** que completo o borro una tarea, **cuando** la API de Google no está disponible o devuelve error, **entonces** el cambio se guarda en FlowSync y la sincronización del evento se reintenta más tarde.

Trazabilidad: PRD §3.5

### Como usuario autenticado, quiero desconectar mi cuenta de Google cuando quiera, para dejar de sincronizar sin perder las tareas que ya tengo creadas

- **Dado** que tengo mi cuenta de Google conectada, **cuando** la desconecto, **entonces** FlowSync deja de sincronizar tareas con el calendario.
- **Dado** que acabo de desconectar mi cuenta de Google, **cuando** reviso mi listado, **entonces** mis tareas ya creadas siguen existiendo y no se borran.
- **Dado** que mi cuenta de Google está desconectada, **cuando** creo o edito una tarea con fecha límite, **entonces** no se genera ni actualiza ningún evento en el calendario hasta que vuelva a conectar.

Trazabilidad: PRD §3.5

## Preguntas abiertas y supuestos

Las siguientes decisiones el PRD las deja deliberadamente abiertas o dependientes de validación; no se han convertido en stories firmes y requieren confirmación del equipo de producto antes de comprometerse:

- **Criterio de ordenación por defecto del listado** (PRD §3.3): el PRD dice que las tareas más relevantes para "hoy" se muestran primero, pero deja el criterio exacto a decisión del equipo durante el refinamiento. No se define aquí.
- **Sincronización inversa Google → FlowSync** (PRD §3.5, nota de producto): editar un evento en Google y que se refleje como cambio en la tarea es deseable, pero su alcance depende de un spike técnico (gestión de conflictos, polling/webhooks). La dirección comprometida del MVP es FlowSync → Google.
- **Zonas horarias** (PRD §7): la correspondencia entre la fecha límite de una tarea y la hora del evento de calendario debe definirse para no crear eventos a horas erróneas. Decisión pendiente.
- **Eventos recurrentes y de todo el día** (PRD §7): casos límite de la API de Google que pueden inflar el alcance; su tratamiento está sujeto al spike técnico.
- **Detalle del evento de calendario**: qué hora/duración y qué descripción toma el evento a partir de una tarea con solo "fecha límite" no está especificado en el PRD (relacionado con la decisión de zonas horarias).
- **Estado del evento al completar una tarea** (PRD §3.5): el PRD indica que el evento "se elimina o se marca según corresponda"; cuál de las dos opciones aplica está sin cerrar.
- **Significado de "reintentar más tarde"** (PRD §3.5/§4): el PRD exige reintento ante fallos de la API de Google y registro en logs, pero no fija la política concreta de reintentos. Pendiente de definición técnica.

### Supuestos menores aplicados (marcados inline con *(asumido)* en las stories)

- Login: no revelar si el campo erróneo es email o contraseña.
- Validación de formato de email en el registro.
- El listado muestra al menos título, estado y fecha límite por tarea.
- Borrado de tarea con confirmación previa.
- Devolver una tarea a `pending` desde `completed`/`archived`.
- Resultado de filtro vacío con mensaje comprensible.
- En el CSV, campos opcionales vacíos se exportan como celdas vacías; sin tareas, se exporta solo la cabecera.
- El evento de Google toma el título de la tarea como título del evento.
