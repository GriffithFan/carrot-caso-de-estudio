# Las decisiones, en detalle

Nueve decisiones de arquitectura, con el contexto que las forzó, lo que descarté y lo que
me cuestan hoy. Están ordenadas de la más discutible a la más obvia.

Volver al [caso de estudio](README.md).

---

## 1. Leer el CRM del cliente por su interfaz web, no por API

**Contexto.** El trabajo entra por el CRM del cliente (Salesforce). De ahí salen las
incidencias abiertas, los cronogramas de cada predio y si están activos, los equipos que
figuran instalados, las coordenadas y los motivos de rechazo. No hay acceso de API a ese
CRM: hay credenciales de un usuario de la interfaz web, provistas por el cliente.

**Decisión.** Un extractor en Python (Selenium + navegador sin interfaz gráfica) entra con
esas credenciales y lee las pantallas. Corre en el servidor, lanzado por la aplicación.

**Alternativas descartadas.** Pedir acceso de API es una gestión que excede al proyecto y
no tiene fecha. Cargar los datos a mano es volver al problema que el sistema vino a
resolver.

**Lo que cuesta.** Es la deuda técnica más grande del sistema y la única que no depende de
mí. Tres lecciones que pagué caro:

- **Un parser de listas diferidas no falla: miente.** Si la lista relacionada no terminó de
  cargar, devuelve las filas de otra sección como si fueran las correctas. No hay error, hay
  datos equivocados. Hay que pedir cada lista por su identificador, nunca leer lo que haya
  en pantalla.
- **Un tilde puede ser una imagen.** La columna que indica si un cronograma está activo no
  es texto: es un ícono. Leyéndola como texto, ningún cronograma figura activo y toda la
  regla que depende de eso da el resultado opuesto.
- **Entrar por el lugar equivocado contamina el resultado.** Un mismo dato leído desde dos
  pantallas distintas no da lo mismo, porque la barra de elementos recientes ensucia una de
  las dos.

Además es lento y caro: una corrida abre un navegador y recorre predio por predio. Por eso
la sincronización es un trabajo programado y no una consulta en vivo.

**Cuándo la revierto.** Apenas haya API.

---

## 2. Un predio es *código + incidencia*, no sólo el código

**Contexto.** Al principio el código del predio era único: un código, un registro. Parecía
natural, porque el código identifica un lugar físico, y un lugar no se duplica. (Un predio
es el terreno, no la institución: adentro puede funcionar un solo establecimiento o varios,
cada uno con su propia clave.)

Pero el trabajo no entra por predio: entra por **incidencia**. La incidencia es la orden de
trabajo — qué hay que hacer (un mantenimiento, una reingeniería, una mudanza, una
reinstalación), con sus comentarios y auditorías, y con los cronogramas colgando de ella. El
mismo predio puede recibir incidencias distintas con meses de diferencia. Con el código
único, la única salida era reusar el registro y pisarle la incidencia vieja.

**Decisión.** El código dejó de ser único. La identidad es el par *código + incidencia*, y
toda resolución pasa por una única función.

**Por qué.** Pisar la incidencia vieja borraba el rastro del trabajo anterior. El daño
concreto: al archivar un predio ya facturado se perdía el técnico que lo había resuelto, y
con él su crédito en el ranking y en la liquidación. Un trabajo nuevo sobre el mismo predio
**es** trabajo nuevo; que compartan el código no los hace el mismo registro.

**Lo que cuesta.** Buscar por código a secas pasó a ser ambiguo. Cualquier proceso que tome
un código de un archivo del cliente tiene que desambiguar, o elige un registro al azar. Los
scripts que corren una sola vez sobre datos reales abortan si el par no identifica
exactamente una fila.

**Lo que más me enseñó** no es que el modelo estuviera mal de entrada, sino *por qué* parecía
bien. El contrato siempre permitió volver al mismo predio; lo que faltaba era volumen. Con
pocas incidencias por mes un predio no llegaba a repetirse, y los datos nunca mostraron un caso
que contradijera el supuesto. Después la operación mejoró, el volumen creció, el mismo predio
empezó a volver meses más tarde con otra incidencia, y el supuesto se cayó solo.

Que algo no aparezca en los datos no prueba que el dominio lo prohíba: puede estar esperando
escala. Y cambiar la identidad de una entidad con años de datos encima obliga a revisar todo
lo que la consulta — es la migración más cara que hice.

---

## 3. Los permisos se resuelven en el servidor, no en el menú

**Contexto.** La primera versión de los permisos decidía qué ítems mostrar en la barra
lateral. Si alguien no tenía Stock, no veía Stock.

**Decisión.** El menú es una conveniencia visual. Cada ruta de API vuelve a resolver el
permiso por su cuenta, aunque el menú ya haya decidido.

**Por qué.** Hubo un momento en que las rutas de ranking, métricas y stock respondían a
cualquier sesión autenticada, aunque el menú no las mostrara. Esconder un ítem no es un
permiso: es una sugerencia.

**Lo que cuesta.** Cada handler repite la verificación. A cambio, un cambio en el menú no
puede abrir un agujero.

Un detalle que resultó más útil de lo esperado: **una excepción por persona le gana al rol,
incluso a un administrador**. Sirve en los dos sentidos —abrirle una carpeta a alguien
puntual, o taparle una a un administrador— y evitó tener que inventar roles nuevos cada vez
que apareció un caso que no encajaba.

---

## 4. Auditoría automática por extensión del cliente de base

**Contexto.** El sistema necesita saber quién cambió qué: un predio reasignado, una fecha
corrida, un estado movido. Es lo que permite reconstruir qué pasó cuando algo sale mal.

**Decisión.** El cliente de base de datos está extendido para registrar toda escritura, y
el autor del cambio viaja por almacenamiento de contexto asíncrono que el middleware llena
al entrar la petición. Ningún handler tiene que acordarse de registrar nada.

**Alternativa descartada.** Llamar a mano a un registrador en cada uno de los 195 handlers,
que equivale a garantizar que algunos van a quedar sin registrar.

**Lo que cuesta.** Se registra todo, incluso lo que no me interesa, y el volumen crece. A
cambio, cuando una limpieza desasignó técnicos por error, devolverle a cada uno el crédito
de su trabajo fue leer el registro en vez de confiar en la memoria de alguien.

---

## 5. Las reglas de negocio viven puras, separadas de HTTP

**Contexto.** Las reglas caras de este sistema no son visuales: son condiciones que deciden
plata y acceso. Si un predio cuenta como conforme esta semana. Si un trabajo cumple la
condición para cobrarse. Si alguien ve a quién.

**Decisión.** Esas reglas viven en módulos que no importan nada de la capa web. El handler
valida la entrada, resuelve el permiso y delega. La regla no sabe que existe HTTP.

**Por qué.** Porque así se pueden probar sin levantar un servidor ni una base. Las 48
pruebas corren en segundos y cubren lo que importa: visibilidad de carpetas, agrupamiento de
estados, regiones, cierre semanal, codificación de exportaciones.

**Lo que cuesta.** Una capa más de indirección en cada handler, y la disciplina de no
"resolver rápido" dentro de la ruta.

**Lo que deliberadamente no hice.** No hay pruebas de interfaz. Es una decisión de dónde
poner el esfuerzo: el daño caro acá no es un botón descolocado, es una regla mal aplicada
—un predio facturado dos veces, alguien que ve lo que no le corresponde—.

---

## 6. Una sola imagen de contenedor, con Python y navegador adentro

**Contexto.** La aplicación lanza procesos externos: el extractor de datos y el generador de
documentos, los dos en Python, y uno de ellos necesita un navegador.

**Decisión.** Una única imagen que incluye la aplicación, Python y el navegador.

**Alternativa descartada.** Separar los procesos en contenedores propios. Habría obligado a
inventar un protocolo entre ellos —una cola, un servicio HTTP interno— para algo que hoy es
una llamada a un proceso hijo.

**Lo que cuesta.** La imagen es grande y el build es lento. Es una decisión que revisaría si
los procesos externos crecieran en cantidad o necesitaran escalar por separado; hoy no es el
caso.

---

## 7. Sincronizar el esquema en vez de migraciones versionadas

**Contexto.** El ORM ofrece dos caminos: migraciones versionadas que se aplican en orden, o
sincronizar la base contra el esquema declarado.

**Decisión.** Sincronización, y **nunca durante el despliegue**: si el cambio toca el
esquema, se aplica a mano antes, a conciencia.

**Por qué.** Con un solo entorno productivo y una sola persona tocando el esquema, el
historial de migraciones agrega ceremonia sin agregar seguridad. Lo que sí agrega seguridad
es que nadie sincronice automáticamente: una sincronización puede decidir que para llegar al
esquema nuevo hay que borrar una columna, y en medio de un despliegue eso es pérdida de
datos sin pregunta previa.

**Lo que cuesta.** No tengo historial del esquema ni *rollback* automático. Si el equipo
crece o aparece un entorno de pruebas con datos propios, esta decisión se cae sola y hay que
pasar a migraciones.

---

## 8. Los archivos que recibe el cliente se emiten en Windows-1252

**Contexto.** El sistema exporta planillas que el cliente sube a su propia plataforma. Esa
plataforma acepta "CSV delimitado por comas" y **rechaza** "CSV UTF-8". Son dos formatos
distintos en su menú, y el segundo no entra.

**Decisión.** Todas las exportaciones pasan por un módulo propio que emite Windows-1252 sin
marca de orden de bytes, con una transliteración explícita para los caracteres que esa
codificación no tiene.

**Por qué.** Porque es la única forma de que el archivo entre. Discutirlo con el cliente no
era una opción en el plazo en que había que entregar.

**Lo que cuesta.** Un módulo que no debería existir, por el que pasan ocho exportaciones y
el importador. El costo real de no tenerlo centralizado fue peor: la misma conversión
reimplementada en cada exportación, con un criterio distinto cada vez.

---

## 9. Empaquetador viejo y más lento para el build de producción

**Contexto.** El framework trae un empaquetador nuevo, por defecto, sensiblemente más rápido.
El servidor de producción tiene memoria acotada y está compartido con la base de datos.

**Decisión.** El empaquetador nuevo sólo en desarrollo. El build de producción usa el viejo.

**Por qué.** El nuevo no termina en ese servidor: se queda sin memoria. Un build que no
termina no es un build lento, es un despliegue que no existe.

**Lo que cuesta.** Builds de minutos en vez de segundos. Es la decisión más fácil de revertir
de las nueve: el día que el servidor tenga más memoria, es cambiar una línea.
