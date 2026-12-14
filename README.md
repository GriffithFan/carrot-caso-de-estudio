# Carrot — caso de estudio

Sistema de gestión de operaciones de campo para el despliegue y mantenimiento de redes
en escuelas de varias provincias argentinas. Está en producción, lo usan unos treinta y
cinco técnicos todos los días, y de sus números sale lo que se factura.

Por confidencialidad no se nombra al cliente ni al fabricante de los equipos.

**El código es privado.** Esto es el problema que resuelve, las decisiones que tomé, lo que
costó cada una y lo que haría distinto. Sin código y sin datos de la operación.

Autor: Ulises Lazarte · [perfil](https://github.com/GriffithFan) ·
[portfolio](https://portfolio-mocha-three-38.vercel.app)

---

## El problema

Una contratista instala y mantiene redes en escuelas. El trabajo entra por el CRM del
cliente como **incidencias** — una orden de trabajo atada a un predio —, lo ejecutan
técnicos repartidos en cientos de kilómetros, y se cobra **por predio terminado y
conforme**.

Antes de Carrot eso se seguía con planillas. El problema de fondo no era falta de datos:
era que vivían en lugares distintos y nadie podía responder *"¿esto se puede facturar?"*
sin cruzar tres archivos a mano. Cada respuesta era una reconstrucción manual, y cada
reconstrucción manual es una discusión con el cliente esperando a ocurrir.

Carrot es el lugar donde ese estado vive una sola vez.

## Las restricciones que definieron el diseño

Casi todas las decisiones interesantes salieron de cuatro límites que no elegí:

1. **No hay acceso de API al CRM del cliente.** Los datos que la operación necesita están
   ahí y los tenemos permitidos para leer, pero sólo a través de la interfaz web. No hay
   integración que pedir: hay que ir a buscarlos.
2. **Un solo servidor, con memoria acotada**, compartido con la base de datos y con otro
   sistema. No hay un clúster al que escalarle horizontalmente.
3. **Los usuarios están en la calle.** Celular, conexión mala, guantes puestos. La interfaz
   no puede asumir una laptop.
4. **De los datos sale la plata.** Un predio contado dos veces es una factura mal emitida.
   Un técnico desasignado por error es alguien que no cobra un trabajo que hizo. Eso fija
   dónde hay que poner los controles: en las reglas, no en la pantalla.

## Qué hace

| Área | Qué resuelve |
| --- | --- |
| **Tareas** | El estado de cada predio: quién lo tiene, en qué etapa está, qué cronograma está activo |
| **Reparto de trabajo** | Asignación por cercanía geográfica y capacidad, no por división administrativa |
| **Evidencias** | Fotos y formularios de campo asociados al predio, revisables desde la oficina |
| **Actas** | Generación del documento de conformidad a partir de los datos del predio |
| **Facturación** | Qué se puede cobrar esta semana, con la atribución de quién hizo el trabajo |
| **Stock** | Inventario de equipos por número de serie, contrastado contra lo que el fabricante ve instalado |
| **Métricas** | Ranking de conformidad, evolución semanal, motivos de rechazo |
| **Auditoría** | Quién cambió qué y cuándo, en todas las escrituras |

## Magnitudes

| | |
| --- | --- |
| Código | ~99.300 líneas de TypeScript/TSX |
| Rutas de API | 195 |
| Pantallas | 48 |
| Entidades del modelo | 59 |
| Módulos de reglas de negocio | 169 |
| Archivos de prueba | 48 |
| Predios administrados | ~3.900 |
| Técnicos de campo activos | ~35 |

## Cómo está armado

```
  Navegador / celular
  React · Tailwind · react-query · react-table · Leaflet
                │ HTTPS
  nginx
  TLS, archivos subidos, proxy a la aplicación
                │
  Next.js (App Router), en un contenedor
  ├─ middleware ──── verifica el token y corta lo no autorizado
  ├─ app/api/** ──── 195 handlers: validan entrada, resuelven
  │                  permiso, delegan la regla
  ├─ lib/ ────────── las reglas del negocio, puras y con pruebas
  └─ cliente de base con la extensión de auditoría
                │
  PostgreSQL
                │
  ┌─────────────┴─────────────┐
  Procesos de Python          Servicios externos
  lanzados por la app         API del fabricante, CRM del
  (extracción, documentos)    cliente, padrones oficiales
```

La regla de dependencias es una sola: **`lib/` no importa nada de `app/`.** Una regla de
negocio no sabe que existe HTTP. Es lo que permite probarla sin levantar un servidor ni
una base, y es la razón por la que las 48 pruebas corren en segundos.

### Control de acceso: cuatro preguntas distintas

No hay un único "¿puede?". Confundir estos cuatro planos fue el origen de la mitad de los
problemas de permisos que tuve:

| Plano | Pregunta |
| --- | --- |
| **Rol** | ¿Es administrador, mesa de ayuda o técnico? |
| **Sección** | ¿Puede entrar a Stock, a Facturación? |
| **Carpeta** | ¿Puede ver este grupo de predios? |
| **Alcance** | ¿A qué personas abarca lo que ve? |

Con dos invariantes aprendidas a los golpes: **el permiso se resuelve en el servidor**, y
**una excepción por persona le gana al rol, incluso a un administrador**.

## Las decisiones, con su costo

Cada una está desarrollada en [`decisiones.md`](decisiones.md), con el contexto, las
alternativas que descarté y lo que me cuesta hoy. En resumen:

| # | Decisión | El costo que acepté |
| --- | --- | --- |
| 1 | Leer el CRM del cliente por su interfaz web, no por API | Un navegador en el servidor, y la integración se rompe si cambia la pantalla |
| 2 | Un predio es *código + incidencia*, no sólo el código | Toda consulta por código tiene que desambiguar; nunca va directo |
| 3 | Los permisos se resuelven en el servidor, no en el menú | Cada ruta vuelve a preguntar, aunque el menú ya haya decidido |
| 4 | Auditoría automática por extensión del cliente de base | Se registra todo, incluso lo que no me interesa |
| 5 | Las reglas de negocio viven puras, separadas de HTTP | Una capa más de indirección en cada handler |
| 6 | Una sola imagen de contenedor, con Python y navegador adentro | Imagen grande y builds lentos, a cambio de no inventar un protocolo interno |
| 7 | Sincronizar el esquema en vez de migraciones versionadas | No tengo historial del esquema ni *rollback* automático |
| 8 | Los archivos que recibe el cliente se emiten en Windows-1252 | Un módulo propio de codificación por el que pasan ocho exportaciones |
| 9 | Empaquetador viejo y más lento para el build de producción | Builds de minutos en vez de segundos, a cambio de que el build entre |

## Lo que más me enseñó

**Los errores caros son silenciosos.** Los que me costaron tiempo de verdad no tiraron
ninguna excepción:

- Un filtro por provincia que dejaba pasar 449 de 461 registros, porque la provincia estaba
  cargada en dos grafías y una tenía tilde. El filtro "funcionaba". Desde entonces
  normalizo sin diacríticos y valido contra un segundo criterio independiente.
- Asumir que el código del predio era único. Identificaba el lugar, no el trabajo: dos
  incidencias distintas sobre el mismo predio compartían registro y se pisaban. El supuesto
  no era absurdo, era de cuando entraba poco trabajo: aguantó hasta que subió el volumen y
  el mismo predio empezó a volver. Cambiar la identidad de una entidad con años de datos
  encima es la migración más cara que hice.
- Un documento que se nombraba sólo con el número de predio: dos trabajos del mismo predio
  compartían archivo y regenerar uno borraba el otro. Cuarenta y nueve casos, y nadie se dio
  cuenta hasta que se buscó uno viejo.

**Medir antes de optimizar.** Una pantalla iba lenta y el diagnóstico obvio era el servidor.
Lo medí: eran 2,16 MB de JavaScript y 900 filas renderizadas de una. El servidor no tenía
nada que ver. Las soluciones que había imaginado —más memoria, más caché— no habrían
cambiado nada.

**Un sistema que decide plata necesita poder explicarse.** La auditoría automática no la
puse por prolijidad: la puse porque cuando una limpieza desasignó técnicos por error y el
ranking perdió el crédito de su trabajo, la única forma de devolvérselo fue leer el
registro de cambios. Sin eso, la alternativa era la memoria de alguien.

**Las reglas de negocio no son código de apoyo, son el producto.** Si un predio cuenta como
conforme esta semana, si un trabajo cumple la condición para cobrarse, si alguien ve a
quién: eso es lo que hace el sistema. Aislarlo de HTTP no fue purismo, fue la única manera
de poder probarlo.

## Lo que haría distinto

- **Empezar por la identidad de las entidades.** Dos de los tres errores caros de arriba
  son el mismo error: asumir que un identificador del dominio identifica lo que yo creía.
- **Paginar en el servidor desde el primer día** en todo lo que sea una lista. Es barato al
  principio y caro de retrofitear.
- **No duplicar una pantalla "mientras tanto".** Hay dos vistas que nacieron como copia una
  de la otra y hoy son dos archivos de ~2.900 líneas que hay que tocar de a dos.
- **Escribir las decisiones cuando se toman.** Las reconstruí meses después. Varias me
  costó justificar por qué eran lo correcto, aunque lo fueran.

## Deudas conocidas

Las dejo listadas porque un caso de estudio sin deudas no es honesto:

| Qué | Por qué todavía no |
| --- | --- |
| Dos vistas duplicadas de ~2.900 líneas | Unificarlas toca la pantalla más usada; se hace con tiempo, no entre dos pedidos |
| Inventario sin paginación en servidor | Manda el inventario entero al navegador; funciona a 3.300 equipos, no escala |
| Segundo factor para administradores | Pendiente de seguridad asumido, con fecha |
| El respaldo cifrado vive en el mismo disco | Cubre borrado accidental, no pérdida del servidor |

## Stack

**Aplicación:** TypeScript · Next.js (App Router) · React · Prisma · PostgreSQL
**Interfaz:** Tailwind CSS · react-query · react-table · Recharts · Leaflet
**Automatización:** Python · Selenium · generación de documentos Word
**Infraestructura:** Docker · nginx · GitHub Actions · respaldos y monitoreo propios

---

## Nota sobre datos y capturas

Este repositorio no incluye capturas de pantalla ni exportaciones. Todas las que tengo
muestran nombres de escuelas, de técnicos y códigos de predio reales, y no corresponde
publicarlas. Los números de magnitud son agregados y no identifican a nadie.

Puedo mostrar el sistema funcionando en una llamada, con datos de prueba.
