# TRISMASH — Guía técnica y de arquitectura del proyecto

Versión: 2026-12-01

> **Nota para el agente de desarrollo.** Este documento es la referencia oficial del proyecto: contexto, reglas de negocio, stack, arquitectura y convenciones. Síguelo al generar o modificar código. Donde diga "propuesta" o "pendiente", usa la propuesta como valor por defecto salvo que el equipo indique otra cosa. No tomes decisiones de arquitectura por tu cuenta (cambiar el stack, romper las fronteras entre módulos, agregar dependencias grandes): plantéalas al equipo antes.

## 1. Contexto y objetivo

Vamos a construir un sistema web que centralice la operación diaria de TRISMASH: pedidos, caja, inventario, trabajadores, productos y reportes. Este documento explica qué queremos lograr, con qué tecnologías y cómo vamos a organizar el código y el trabajo entre los dos desarrolladores.

**El problema hoy.** La información del negocio está repartida en registros separados, mensajes y anotaciones manuales. Eso dificulta saber qué pasó en cada jornada, detectar diferencias de dinero y llevar un historial confiable.

**Lo que queremos lograr.**

- Tener en un solo lugar el flujo completo: ventas → pedidos → caja → gastos → inventario → trabajadores → cierres → informes.
- Facilitar el trabajo diario del personal (registrar pedidos, ver su estado, cerrar la caja).
- Darle al administrador una visión clara de cada jornada y un historial ordenado.
- Que el sistema funcione desde computadora, tablet o celular, con permisos según el rol de cada usuario.

**Cómo vamos a trabajar.** Primero desarrollamos y probamos todo en localhost. Cuando la primera versión esté estable, la alojamos en un dominio propio con HTTPS. Por eso desde el inicio cuidamos la configuración por entornos, Docker y las migraciones de base de datos.

## 2. Alcance de la primera versión

La versión 1 cubre solo lo necesario para la operación diaria; todo lo demás queda para después y no debe frenar el arranque.

**Incluido en la versión 1**

- Cuentas de usuario con roles: administrador, caja y cocina.
- Catálogo de productos, categorías y precios.
- Pedidos y comandas numeradas, con total calculado automáticamente.
- Formas de pago: efectivo, QR y pago mixto; marca de pedidos de PedidosYa.
- Estados de la comanda y vista de pedidos en curso para caja y cocina.
- Jornada de caja: fondo fijo, gastos, cierre y conteo de efectivo.
- Conteo de inventario inicial y final por jornada.
- Informe diario (botón "Enviar informe") e informes mensuales.
- Gestión de trabajadores, horarios, asistencia, descuentos y pagos.

**Fuera de la versión 1 (se evaluará después)**

- Facturación.
- Relación producto → ingredientes y cálculo automático del consumo esperado.
- Estadísticas y análisis de ventas más avanzados, historial avanzado.
- Notificaciones.
- Funcionamiento sin conexión a Internet.
- Integraciones con otros servicios.

**Qué no se va a hacer.** No se registrará el precio que maneja PedidosYa ni se importarán sus precios: el sistema solo marca que el pedido vino de esa plataforma y lo cuenta.

## 3. Usuarios, roles y permisos

El sistema tiene tres roles; cada uno ve y hace solo lo que necesita. Los permisos se validan siempre en el servidor, nunca solo escondiendo botones en la pantalla.

| Rol | Puede hacer | Restricciones |
| --- | --- | --- |
| Administrador | Acceso completo: usuarios, trabajadores, productos y precios, reportes, ventas, gastos, inventario, cierres, diferencias de dinero e historial | Entra a cualquier hora, sin depender del horario de caja |
| Caja | Registrar pedidos y comandas (mesa, delivery, PedidosYa), formas de pago, ver pedidos en curso, registrar gastos, cerrar la jornada, contar efectivo e inventario, agregar observaciones | Solo puede ingresar dentro del horario permitido |
| Cocina | Ver las comandas registradas por caja y cambiar su estado | No ve caja, precios ni reportes |

**Estados de una comanda:** creado → en preparación → listo → entregado. Así caja sabe qué comanda está lista y a qué pedido corresponde.

## 4. Reglas de negocio clave

Estas reglas definen el comportamiento del sistema y son las que más pruebas necesitan. Si algo no está claro, se consulta con el administrador de TRISMASH antes de programarlo.

**Jornada de caja**

- La jornada empieza automáticamente a las 17:00; caja puede ingresar antes, dentro del horario permitido, para prepararse.
- Hacia las 22:05 comienza el cierre. La jornada no termina por llegar la hora: termina cuando se completa el proceso de cierre.
- El administrador puede entrar a cualquier hora.

**Fondo fijo y gastos**

- La caja parte con un fondo de referencia de Bs. 200. No es una venta.
- Cada gasto se registra con monto y observación (ejemplo: "Envío de tocino — Bs. 20").
- Un gasto bien registrado no es un faltante: la caja puede terminar con Bs. 180 y estar correcta. Después se puede hacer una reposición del fondo hasta Bs. 200.

**Pedidos**

- Cada pedido tiene número de comanda, productos, cantidades, precio de cada producto, total, tipo (mesa, delivery o PedidosYa), forma de pago y observaciones.
- El precio de cada producto se copia al detalle del pedido, para que un cambio de precio posterior no altere las ventas pasadas.
- Formas de pago: efectivo, QR o mixto. En el pago mixto se registra cuánto fue en efectivo y cuánto por QR, para que los reportes los separen.

**Cierre de jornada**

Caja revisa ventas (total, efectivo, QR, cantidad de pedidos y de PedidosYa) y gastos, cuenta el efectivo físico y registra el inventario final. El sistema calcula el efectivo esperado y lo compara con el contado:

```text
Efectivo esperado = Fondo inicial + Ventas en efectivo - Gastos
```

Si hay diferencia, queda registrada para que el administrador la revise. Al terminar, caja usa el botón "Enviar informe".

**Inventario**

- Se controlan insumos principales: panes, bolitas de carne, queso (en gramos), tocino (en gramos), papas, bebidas y otros.
- En la versión 1 solo se registran el conteo inicial y el final de cada jornada.
- Más adelante se podrá vincular cada producto del menú con sus ingredientes para calcular el consumo esperado y detectar desperdicios.

## 5. Stack tecnológico

Usamos tecnologías maduras y muy documentadas, pensadas para que dos personas puedan mantener el sistema sin complicaciones. Las versiones marcadas como "propuesta" se confirman al crear el proyecto.

| Capa | Tecnología | Para qué la usamos |
| --- | --- | --- |
| Lenguaje backend | Java (propuesta: 21 LTS) | Lenguaje principal del servidor |
| Framework backend | Spring Boot 3.x | API REST, configuración, inyección de dependencias |
| Persistencia | Spring Data JPA + Hibernate | Acceso a la base de datos mediante entidades y repositorios |
| Base de datos | PostgreSQL | Datos transaccionales: pedidos, caja, inventario, trabajadores |
| Migraciones | Flyway | Versionar el esquema de la base de datos en scripts SQL |
| Seguridad | Spring Security + JWT | Login, roles (ADMIN, CAJA, COCINA) y horario de acceso de caja |
| Validación | Bean Validation (Jakarta) | Validar datos de entrada en los DTOs |
| Modularidad | Spring Modulith (y/o ArchUnit) | Verificar que los módulos respetan sus fronteras |
| Documentación de la API | springdoc-openapi (Swagger UI) | Contrato de la API entre backend y frontend |
| Construcción | Maven (propuesta) | Dependencias, compilación y ejecución de tests |
| Pruebas backend | JUnit 5, Mockito, AssertJ, Spring Boot Test, Testcontainers | Tests unitarios y de integración |
| Frontend | React + Vite + TypeScript, o Angular (pendiente de decidir) | Interfaz web responsive (computadora, tablet, celular) |
| Pruebas frontend | Vitest + Testing Library (React) o Jest/Karma (Angular) | Tests de componentes y lógica |
| Contenedores | Docker + Docker Compose | Mismo entorno para los dos devs y para producción |
| Control de versiones | Git + GitHub o GitLab | Ramas, pull requests y revisión de código |
| Integración continua | GitHub Actions o GitLab CI | Compilar y correr tests en cada pull request |
| Proxy y HTTPS | Nginx o Caddy | Servir frontend y API bajo un dominio con HTTPS |

**Por qué esta combinación.** Java + Spring Boot + PostgreSQL maneja bien transacciones y consistencia, que son críticas en caja y cierres. La estructura de Spring Boot favorece un código ordenado, y Docker evita el clásico "en mi computadora sí funciona".

## 6. Arquitectura: monolito modular

Construimos una sola aplicación (un monolito) dividida en módulos por dominio del negocio, y dentro de cada módulo aplicamos capas estilo MVC. Esta es la decisión de arquitectura más importante del proyecto.

**Por qué un monolito modular**

- Somos dos desarrolladores y un solo local: un único despliegue es más simple de probar, desplegar y respaldar que varios servicios.
- Los microservicios agregarían complejidad (red, versiones, despliegues) que hoy no necesitamos.
- Si un módulo crece mucho, sus fronteras claras permiten separarlo después.

**Package by feature, no por rol ni por tipo de clase**

- Cada módulo representa un dominio (pedidos, caja, inventario...), no un rol. No hacemos "un MVC para administrador y otro para caja": los roles cruzan los dominios (pedidos los usan caja, cocina y administrador) y separar por rol duplica la lógica.
- Los roles se resuelven con Spring Security (qué endpoints puede llamar cada rol), no con la estructura de carpetas.
- Tampoco agrupamos todo el proyecto en carpetas globales `controllers/`, `services/`, `repositories/`: eso mezcla dominios distintos y no marca fronteras.

**Capas dentro de cada módulo (el "MVC")**

Como el backend es una API REST, la V de MVC la pone el frontend. En el backend cada módulo tiene estas capas:

| Capa | Contenido | Responsabilidad |
| --- | --- | --- |
| `web` | Controllers REST y DTOs de entrada/salida | Recibir la petición, validar el formato, delegar al service y devolver la respuesta. Sin lógica de negocio |
| `service` | Casos de uso | Reglas de negocio, transacciones, coordinación entre repositorios y otros módulos |
| `repository` | Interfaces de Spring Data JPA | Consultas a la base de datos |
| `domain` | Entidades, enums, excepciones del dominio | Modelo del negocio (Pedido, DetallePedido, EstadoPedido...) |
| API pública | Una interfaz (por ejemplo `PedidosApi`) | Lo único que otros módulos pueden usar de este módulo |

Una petición recorre: **Frontend → Controller → Service → Repository → PostgreSQL**, y la respuesta vuelve por el mismo camino. Las entidades JPA nunca salen del módulo: el controller devuelve DTOs.

**Reglas que hacen que sea modular de verdad**

1. Un módulo no usa el repository ni las entidades de otro. Si caja necesita datos de pedidos, los pide a través de una interfaz pública.
2. Las dependencias van en un solo sentido. Si aparece una dependencia circular, algo está mal dividido.
3. Entre módulos se relaciona por ID, no por entidad JPA: `Pedido` guarda `productoId`, no un `@ManyToOne` a `Producto`. Dentro del mismo módulo sí se usan relaciones normales.
4. Para desacoplar acciones se usan eventos de Spring (`ApplicationEventPublisher`). Por ejemplo, al cerrar la jornada caja publica `JornadaCerradaEvent`.
5. Las reglas se hacen cumplir con herramientas (Spring Modulith o ArchUnit) en los tests, no solo con buena voluntad.

**Dependencias entre módulos**

Caja es el módulo central: define la jornada, y pedidos e inventario la consultan. Cada flecha va del módulo que usa al módulo usado.

```mermaid
flowchart TD
    reportes --> pedidos
    reportes --> inventario
    reportes --> trabajadores
    reportes --> caja
    reportes --> catalogo
    pedidos --> catalogo
    pedidos --> caja
    inventario --> caja
    trabajadores --> auth
    caja --> auth
```

Lista equivalente en texto (A → B significa "A usa a B"):

- `pedidos` → `catalogo`, `caja`
- `inventario` → `caja`
- `trabajadores` → `auth`
- `caja` → `auth`
- `reportes` → `pedidos`, `inventario`, `trabajadores`, `caja`, `catalogo` (solo lectura, por sus APIs)
- Todos los módulos pueden usar `shared`.
- Nadie depende de `reportes`.

## 7. Módulos del sistema

Son ocho módulos: uno compartido y siete de negocio. Cada uno tiene un responsable principal (ver sección 15) y una API pública acordada entre los dos.

| Módulo | Responsabilidad | Depende de |
| --- | --- | --- |
| `shared` | Configuración, manejo de errores, utilidades (dinero, fechas), base de seguridad | Nadie |
| `auth` | Login, JWT, usuarios, roles, validación del horario de acceso de caja | `shared` |
| `catalogo` | Productos, categorías, precios, activar/desactivar productos | `shared` |
| `caja` | Jornada, fondo fijo, gastos, reposición, cierre, conteo de efectivo, informe diario | `shared`, `auth` (usuario responsable) |
| `pedidos` | Comandas, detalle, estados, mesa/delivery/PedidosYa, formas de pago | `catalogo`, `caja` (jornada abierta) |
| `inventario` | Insumos, conteo inicial y final por jornada | `caja` (jornada) |
| `trabajadores` | Datos, horarios, asistencia, tardanzas, descuentos, pagos | `shared`, `auth` |
| `reportes` | Informes diarios y mensuales, solo lectura | Todos los módulos de negocio, a través de sus APIs |

**Cómo evitamos el ciclo caja ↔ pedidos.** Al cerrar, caja necesita el total de ventas y el estado del inventario, pero esos datos viven en otros módulos. Para no depender de ellos, caja define interfaces (por ejemplo `VentasDeJornada` e `InventarioDeJornada`) que `pedidos` e `inventario` implementan. Así la flecha de dependencia siempre apunta hacia caja.

**Comunicación entre módulos**

- Consultas síncronas: se llama a la interfaz pública del otro módulo (`CatalogoApi`, `CajaApi`...).
- Hechos que otros pueden escuchar: eventos de Spring (`JornadaCerradaEvent`, `PedidoEntregadoEvent`...).
- Nunca: acceder a tablas o repositories de otro módulo, ni compartir entidades JPA.

## 8. Estructura del proyecto

Un solo repositorio (monorepo) con backend y frontend por separado, más los archivos de Docker y la documentación. Así los dos vemos todo el sistema y un cambio de API y su pantalla pueden ir en el mismo pull request.

**Raíz del repositorio**

```text
trismash/
├── backend/              → proyecto Spring Boot (Maven)
├── frontend/             → aplicación web (React o Angular)
├── docker/               → Dockerfiles y configuración de Nginx/Caddy
├── docs/                 → este documento, decisiones, diagramas
├── docker-compose.yml    → PostgreSQL + backend + frontend para desarrollo
├── .env.example          → variables de entorno de ejemplo (sin secretos)
├── .gitignore
└── README.md             → cómo levantar el proyecto en 5 minutos
```

**Backend: package by feature**

```text
backend/src/main/java/com/trismash/
├── TrismashApplication.java
├── shared/                    → config, excepciones, utilidades, seguridad base
├── auth/
├── catalogo/
├── pedidos/
│   ├── web/                   → PedidoController, PedidoRequest, PedidoResponse
│   ├── service/               → PedidoService (reglas de negocio)
│   ├── repository/            → PedidoRepository (Spring Data JPA)
│   ├── domain/                → Pedido, DetallePedido, EstadoPedido
│   └── PedidosApi.java        → interfaz pública del módulo
├── caja/
├── inventario/
├── trabajadores/
└── reportes/

backend/src/main/resources/
├── application.yml            → configuración común
├── application-dev.yml        → localhost
├── application-prod.yml       → producción
└── db/migration/              → scripts Flyway (V<fecha>__descripcion.sql)

backend/src/test/java/com/trismash/   → mismos paquetes que main, con sus tests
```

El nombre del paquete base (`com.trismash`) es una propuesta; se confirma al crear el proyecto. Cada módulo repite la misma estructura interna (`web`, `service`, `repository`, `domain`) para que cualquiera de los dos se oriente rápido en el código del otro.

**Frontend: la misma idea por feature**

```text
frontend/src/
├── core/ (o shared/)          → autenticación, interceptor HTTP, layout, guards de rol
├── features/
│   ├── pedidos/               → pantallas, componentes, servicios y rutas de pedidos
│   ├── caja/
│   ├── cocina/
│   ├── inventario/
│   ├── trabajadores/
│   ├── catalogo/
│   └── reportes/
└── main / app                 → arranque y rutas principales
```

Las rutas se protegen con guards según el rol. Recordar: esto solo mejora la experiencia; la seguridad real está en el backend.

## 9. Base de datos

PostgreSQL es la única fuente de verdad. El esquema se versiona con Flyway y cada módulo es dueño de sus propias tablas.

**Tablas principales por módulo (borrador)**

| Módulo | Tablas |
| --- | --- |
| `auth` | `usuario` (con su rol: ADMIN, CAJA o COCINA) |
| `catalogo` | `categoria`, `producto` |
| `caja` | `jornada`, `gasto`, `reposicion_fondo`, `cierre_caja`, `informe_diario` |
| `pedidos` | `pedido`, `detalle_pedido`, `pago_pedido` (permite el pago mixto) |
| `inventario` | `insumo`, `conteo_inventario` (cantidad inicial y final por jornada) |
| `trabajadores` | `trabajador`, `horario_trabajador`, `asistencia`, `descuento`, `pago_trabajador` |
| `reportes` | Sin tablas propias: consultas o vistas de lectura |

El modelo definitivo (columnas, tipos, índices) se diseña antes de programar cada módulo y se revisa entre los dos.

**Reglas de la base de datos**

- **Dinero:** `NUMERIC(12,2)` en PostgreSQL y `BigDecimal` en Java. Nunca `double` ni `float`.
- **Historial de precios:** `detalle_pedido` guarda el precio unitario del momento de la venta, copiado desde el producto.
- **Fechas y horas:** columnas `TIMESTAMPTZ`. La zona horaria del negocio es `America/La_Paz` (UTC-4) y se configura en Spring, en PostgreSQL y en el contenedor. Los servidores suelen estar en UTC; sin esto, el horario de caja (17:00 a 22:05) se desfasa 4 horas.
- **Nombres:** tablas y columnas en `snake_case`, en singular, en español. Las claves primarias son `id` (identidad o UUID, decisión pendiente).
- **Borrado lógico:** productos y trabajadores no se borran; se desactivan (`activo = false`) para no romper el historial.
- **Integridad:** claves foráneas entre tablas, restricciones `NOT NULL`, `CHECK` (por ejemplo montos mayores o iguales a 0) y `UNIQUE` donde corresponda. Entre módulos se permiten claves foráneas en la base de datos, pero en Java se guarda solo el ID.
- **Transacciones:** registrar un pedido con sus detalles y pagos, y el cierre de caja, ocurren dentro de una transacción (`@Transactional` en el service).

**Migraciones con Flyway**

- Los cambios de esquema van siempre en scripts SQL dentro de `db/migration`; nadie modifica la base "a mano".
- Nombre con fecha y hora para evitar choques entre los dos: `V202612011630__crear_tabla_pedido.sql`.
- Una migración ya subida a la rama principal no se edita; los cambios se hacen con una migración nueva.
- Hibernate se configura con `ddl-auto: validate`: verifica el esquema, no lo crea ni lo cambia.

## 10. Seguridad

El sistema maneja dinero y datos de trabajadores, así que la seguridad se diseña desde el inicio y se valida siempre en el servidor.

**Autenticación**

- Login con usuario y contraseña. Las contraseñas se guardan con hash BCrypt, nunca en texto plano.
- Al iniciar sesión el backend entrega un JWT de corta duración; el frontend lo envía en cada petición.
- Dónde guardar el token en el navegador (cookie `HttpOnly` o almacenamiento del navegador) queda como decisión pendiente (sección 17).

**Autorización por rol**

- Spring Security con tres roles: `ADMIN`, `CAJA` y `COCINA`.
- Cada endpoint declara qué roles lo pueden llamar (por ruta o con `@PreAuthorize`). Un usuario que llame una URL que no le corresponde recibe 403, aunque conozca la dirección.
- Cocina solo accede a las comandas y a su cambio de estado; caja a pedidos, gastos, cierre e inventario; administrador a todo.

**Horario de acceso de caja**

- Un filtro de seguridad en el backend revisa, en cada petición del rol `CAJA`, que la hora actual esté dentro del horario permitido (zona `America/La_Paz`).
- El horario no se escribe fijo en el código: se guarda como configuración (hora de inicio de acceso, inicio de jornada 17:00, inicio de cierre 22:05).
- El administrador no tiene esta restricción.
- Caso a definir: si a la hora de corte el cierre no está completo, caja debe poder terminarlo (sección 17).

**Buenas prácticas obligatorias**

- Las entidades JPA nunca se devuelven directamente; se usan DTOs.
- Todo dato de entrada se valida (Bean Validation) en el controller y se vuelve a verificar en el service cuando es una regla de negocio.
- Consultas solo con JPA o parámetros; nunca concatenar texto en SQL.
- Secretos (clave del JWT, contraseña de la base de datos) solo en variables de entorno, nunca en Git.
- CORS limitado a los orígenes del frontend; HTTPS obligatorio en producción.
- Auditoría básica: las acciones sensibles (gastos, cierres, cambios de precio, ajustes) guardan quién y cuándo.
- Los logs no incluyen contraseñas, tokens ni datos personales innecesarios.

## 11. Pruebas (testing)

Las reglas de dinero, caja y horarios no pueden depender de "probar a mano". Cada regla de negocio lleva pruebas automáticas, y los tests corren en cada pull request. Seguimos la idea de una pirámide: muchos tests unitarios rápidos, algunos de integración y pocos de punta a punta.

| Tipo | Herramientas | Qué prueba | Comando |
| --- | --- | --- | --- |
| Unitarias (backend) | JUnit 5, Mockito, AssertJ | Una clase aislada, sin Spring ni base de datos: reglas de los services | `mvn test` |
| Integración de datos | `@DataJpaTest` + Testcontainers (PostgreSQL real) | Repositories, consultas, migraciones de Flyway | `mvn verify` |
| Integración web | `@WebMvcTest` o `@SpringBootTest` + MockMvc | Controllers, validaciones, respuestas HTTP y permisos por rol (403 si no corresponde) | `mvn verify` |
| Arquitectura | Spring Modulith `verify()` y/o ArchUnit | Fronteras entre módulos, sin ciclos, controllers sin acceso a repositories de otros módulos | `mvn test` |
| Frontend | Vitest/Jest + Testing Library | Componentes, formularios, guards de rol | `npm test` |
| Punta a punta (opcional, después) | Playwright o Cypress | Flujos completos: tomar un pedido, cerrar caja | Manual o en CI |

**Qué debe tener pruebas unitarias sí o sí**

- Cálculo del total de un pedido y de sus subtotales.
- Pago mixto: la suma de efectivo y QR debe ser igual al total.
- Transiciones de estado de la comanda: válidas e inválidas (por ejemplo, de "creado" a "entregado" sin pasar por "listo").
- Cierre de caja: efectivo esperado, diferencia, gastos que no cuentan como faltante, reposición del fondo.
- Horario de acceso de caja: dentro, fuera, y justo en el límite.
- Descuentos por tardanza y salidas anticipadas de trabajadores.
- Permisos por rol en los endpoints.

**Convenciones**

- Estructura Given / When / Then (preparar, ejecutar, verificar), un comportamiento por test.
- Nombres que se lean como una frase: `calcularTotal_conVariosProductos_sumaLosSubtotales`.
- Clases `*Test` para unitarias y `*IT` para integración.
- PostgreSQL real con Testcontainers, no H2: así probamos lo mismo que corre en producción.
- Nunca usar la hora del sistema directamente (`LocalDateTime.now()`): se inyecta un `Clock` para poder fijar la hora en los tests del horario y de la jornada.
- Los montos se comparan con `compareTo` o con AssertJ para `BigDecimal`, no con `equals` (que distingue 10.0 de 10.00).
- Los tests no dependen del orden ni de datos que dejó otro test.

**Ejemplo ilustrativo de un test unitario**

```java
@Test
void calcularTotal_conVariosProductos_sumaLosSubtotales() {
    // given
    var detalles = List.of(
        new DetallePedido("Hamburguesa", 2, new BigDecimal("25.00")),
        new DetallePedido("Papas", 1, new BigDecimal("10.00")));

    // when
    BigDecimal total = calculadora.calcularTotal(detalles);

    // then
    assertThat(total).isEqualByComparingTo("60.00");
}
```

**Reglas del equipo**

- Todo cambio que toque lógica de negocio incluye sus tests en el mismo pull request.
- No se hace merge si los tests fallan. Un bug corregido empieza con un test que lo reproduce.
- JaCoCo mide la cobertura; como referencia, apuntamos a una cobertura alta en los services (propuesta: 80 % o más), sin perseguir el número a costa de tests inútiles.

## 12. Git y flujo de trabajo

Trabajamos con Git en un repositorio remoto (propuesta: GitHub) y con un flujo simple: una rama principal siempre estable y ramas cortas por cada tarea. Nadie sube cambios directamente a `main`.

**Ramas**

- `main`: siempre compila, pasa los tests y podría desplegarse. Está protegida: solo se cambia con pull request aprobado y tests en verde.
- Ramas de trabajo, cortas (idealmente de uno a tres días), con el patrón `tipo/modulo-descripcion`:
    - `feature/pedidos-crear-comanda`
    - `fix/caja-diferencia-de-efectivo`
    - `chore/docker-compose-inicial`
    - `docs/arquitectura`

**Mensajes de commit (Conventional Commits)**

```text
feat(pedidos): calcular total del pedido con pago mixto
fix(caja): no tomar los gastos registrados como faltante
test(caja): cubrir diferencia de efectivo en el cierre
refactor(catalogo): mover validación de precio al service
docs: agregar guía de arquitectura
chore: actualizar dependencias de Spring Boot
```

Tipos: `feat`, `fix`, `test`, `refactor`, `docs`, `chore`. Entre paréntesis va el módulo. Commits pequeños, con un solo propósito, y un mensaje que explique qué cambia.

**Ciclo de una tarea**

1. Actualizar: `git switch main` y `git pull`.
2. Crear la rama: `git switch -c feature/pedidos-crear-comanda`.
3. Programar en commits pequeños, con sus tests.
4. Subir la rama: `git push -u origin feature/pedidos-crear-comanda`.
5. Abrir el pull request hacia `main` con una descripción clara.
6. El otro desarrollador lo revisa; se corrigen los comentarios.
7. Cuando la integración continua está en verde y hay aprobación, se hace merge (squash) y se borra la rama.

**Pull requests**

- Pequeños y enfocados: una funcionalidad o corrección, idealmente de menos de 400 líneas.
- Descripción con qué se hizo, por qué y cómo probarlo; si cambia pantallas, una captura.
- Checklist antes de pedir revisión: compila, tests en verde, sin código comentado ni `System.out.println`, migración Flyway incluida si cambió la base de datos, sin secretos.
- Quien revisa mira: reglas de negocio, fronteras entre módulos, nombres claros, tests suficientes, seguridad (permisos por rol) y manejo de dinero con `BigDecimal`.
- La revisión es entre los dos: ningún cambio entra sin que el otro lo haya visto.

**Buenas prácticas**

- Antes de abrir el pull request, traer los cambios recientes de `main` (`git pull --rebase origin main` o merge de `main` en la rama) y resolver conflictos en local.
- No hacer `push --force` sobre ramas que el otro esté usando; nunca sobre `main`.
- Avisar al otro cuando se vaya a tocar `shared/` o una API pública de un módulo, porque afecta a ambos.
- `.gitignore` desde el primer commit: `target/`, `node_modules/`, `.env`, carpetas del IDE. Nunca subir claves, contraseñas ni `.env`; solo `.env.example`.
- Etiquetar versiones estables (`v0.1.0`, `v0.2.0`...) para saber qué está desplegado.

## 13. Docker y entornos

Docker nos da el mismo entorno en la computadora de cada desarrollador y en el servidor, y levanta toda la aplicación con un comando. Evita el clásico "en mi computadora sí funciona".

**Cómo trabajamos en desarrollo (localhost)**

- PostgreSQL corre en Docker.
- El backend se ejecuta desde el IDE o con `mvn spring-boot:run`, con el perfil `dev`.
- El frontend se ejecuta con su servidor de desarrollo (`npm run dev` o `ng serve`) para tener recarga automática.
- Para probar la aplicación completa, como en producción, se levanta todo con Docker Compose.

**docker-compose.yml de desarrollo (solo base de datos)**

```yaml
services:
  db:
    image: postgres:16
    container_name: trismash-db
    environment:
      POSTGRES_DB: trismash
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      TZ: America/La_Paz
    ports:
      - "5432:5432"
    volumes:
      - trismash-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d trismash"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  trismash-data:
```

Las variables `DB_USER` y `DB_PASSWORD` salen del archivo `.env` local, que no se sube a Git. En el repositorio va solo `.env.example`.

**Dockerfile del backend (build en dos etapas)**

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn -q dependency:go-offline
COPY src ./src
RUN mvn -q -DskipTests package

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
ENV TZ=America/La_Paz
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

La primera etapa compila; la segunda solo contiene el JRE y el `.jar`, así la imagen final es pequeña. El frontend sigue la misma idea: una etapa compila con Node y otra sirve los archivos estáticos con Nginx.

**Variables de entorno principales**

| Variable | Ejemplo | Uso |
| --- | --- | --- |
| `SPRING_PROFILES_ACTIVE` | `dev` o `prod` | Elige el archivo de configuración |
| `DB_URL` | `jdbc:postgresql://localhost:5432/trismash` | Conexión a la base de datos |
| `DB_USER` / `DB_PASSWORD` | definidos en `.env` | Credenciales de la base de datos |
| `JWT_SECRET` | cadena larga y aleatoria | Firma de los tokens |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5173` | Orígenes permitidos del frontend |
| `TZ` | `America/La_Paz` | Zona horaria del contenedor |

**Comandos útiles**

```text
docker compose up -d          # levantar los servicios en segundo plano
docker compose ps             # ver qué está corriendo
docker compose logs -f db     # seguir los logs de la base de datos
docker compose down           # detener (conserva los datos)
docker compose down -v        # detener y BORRAR los datos de la base
```

**Reglas**

- Ninguna URL, clave o contraseña va escrita en el código: todo entra por variables de entorno y perfiles de Spring (`application-dev.yml` y `application-prod.yml`).
- Un mismo código corre en localhost y en el dominio, cambiando solo la configuración.
- Las imágenes de producción se construyen desde el repositorio, no se modifican a mano dentro del contenedor.

## 14. Despliegue en un dominio

Primero todo funciona en localhost; cuando la primera versión esté estable, la publicamos en un servidor propio con un dominio y HTTPS. Si desde el inicio usamos Docker, variables de entorno y migraciones, el paso a producción es repetir lo que ya hacemos en local.

**Dónde alojarlo**

| Opción | Ventajas | Desventajas |
| --- | --- | --- |
| VPS pequeño (Hetzner, DigitalOcean, Contabo u otro) con Docker Compose | Económico, control total, un solo servidor para todo | Nosotros administramos el servidor, las actualizaciones y los respaldos |
| Plataforma administrada (Railway, Render, Fly.io) | Despliegue más simple, menos mantenimiento | El costo sube al tener backend y base de datos siempre activos, menos control |

Para un solo local, la recomendación es un VPS con Docker Compose. La decisión final se toma antes de la fase de despliegue (sección 17).

**Cómo queda en producción**

```text
Internet → Caddy o Nginx (puertos 80 y 443, HTTPS)
             ├── /      → frontend (archivos estáticos)
             └── /api   → backend Spring Boot (puerto 8080, solo red interna)
                              └── PostgreSQL (solo red interna, sin puerto público)
```

- Frontend y API bajo el mismo dominio (`midominio.com` y `midominio.com/api`): evita problemas de CORS.
- Certificado HTTPS gratuito con Let's Encrypt; Caddy lo renueva automáticamente.
- El DNS del dominio apunta (registro A) a la IP del servidor.
- PostgreSQL nunca se expone a Internet: solo el backend la alcanza, dentro de la red de Docker.

**Seguridad del servidor**

- Firewall que deje abiertos solo SSH, 80 y 443.
- Acceso por llave SSH, sin contraseña, y sin usar el usuario root para operar.
- Actualizaciones del sistema periódicas.
- Contraseñas y claves de producción distintas de las de desarrollo, guardadas solo en el servidor.

**Respaldos (obligatorios)**

La base de datos es el historial de ventas, cierres y pagos del negocio; perderla es el peor escenario.

- Respaldo diario automático con `pg_dump`, programado con `cron`, guardado fuera del servidor.
- Retención propuesta: 7 respaldos diarios y 4 semanales.
- Probar la restauración en otra máquina al menos una vez al mes: un respaldo que no se ha probado no es un respaldo.
- Hacer un respaldo antes de cada despliegue que incluya migraciones.

**Cómo publicamos una versión**

1. Merge a `main` con tests en verde y etiqueta de versión (`v0.1.0`).
2. Construir las imágenes de Docker (backend y frontend) desde esa etiqueta.
3. En el servidor: respaldar, descargar las imágenes nuevas y reiniciar con `docker compose up -d`. Flyway aplica las migraciones al arrancar.
4. Verificar el endpoint de salud (Spring Boot Actuator) y probar un flujo básico.
5. Si algo falla: volver a la etiqueta anterior de la imagen y, si hizo falta, restaurar el respaldo.

**Monitoreo mínimo:** endpoint `/actuator/health`, logs con `docker compose logs`, y un chequeo externo de disponibilidad (por ejemplo UptimeRobot) que avise si el sitio cae.

## 15. Reparto de trabajo y plan por fases

Nos repartimos por módulos, no por capas. Si uno hace todo el backend y el otro todo el frontend, el segundo espera al primero y se generan cuellos de botella. Cada persona es responsable de sus módulos completos: base de datos, API y pantallas.

**Propuesta de reparto (a ajustar entre los dos)**

| | Módulos | Observación |
| --- | --- | --- |
| Dev A | `auth`, `catalogo`, `pedidos` y la vista de cocina | Depende de la jornada de `caja`; se usa la interfaz acordada |
| Dev B | `caja`, `inventario`, `trabajadores` | `caja` es el módulo central; sus interfaces públicas se definen primero |
| Ambos | `shared`, infraestructura (Docker, CI), `reportes` | Cambios en `shared/` se avisan y se revisan entre los dos |

**Cómo evitamos bloquearnos**

- Antes de programar, acordamos la API pública de cada módulo (las interfaces como `CajaApi` y `CatalogoApi`) y el contrato REST con el frontend (OpenAPI). Con eso cada uno avanza sin esperar al otro.
- Mientras un módulo del otro no existe, se trabaja contra la interfaz con datos de prueba (un mock o un stub).
- Todo pasa por pull request y lo revisa el otro: así los dos conocemos todo el sistema.
- Un tablero simple de tareas (GitHub Projects o Trello) con columnas Pendiente, En curso, En revisión y Hecho.
- Reunión corta de sincronización (diaria o cada dos días) para avisar qué se toca y qué se necesita del otro.

**Definición de "terminado"**

- [ ] Cumple la regla de negocio acordada.
- [ ] Tiene tests unitarios y, si toca la base de datos o la seguridad, de integración.
- [ ] Incluye la migración de Flyway, si cambió el esquema.
- [ ] La API está documentada (OpenAPI/Swagger).
- [ ] Pasó la revisión del otro desarrollador y la integración continua.
- [ ] Se probó levantando todo con Docker Compose.

**Fases**

El orden busca tener algo usable lo antes posible. Cada fase termina con un criterio claro.

1. **Fase 0 — Preparación.** Repositorio, esqueleto de Spring Boot con los módulos vacíos, Flyway, Docker Compose con PostgreSQL, frontend base, integración continua, test de arquitectura y README. *Listo cuando:* los dos levantan el proyecto con un comando y el pipeline corre en verde.
2. **Fase 1 — Fundamentos.** Login, roles, horario de acceso de caja y catálogo de productos con precios. Se acuerdan las APIs públicas entre módulos. *Listo cuando:* un administrador crea usuarios y productos, y cada rol solo ve lo suyo.
3. **Fase 2 — Operación diaria.** Apertura de jornada, pedidos y comandas, formas de pago, PedidosYa, estados y vista de cocina y de pedidos en curso. *Listo cuando:* se puede tomar un pedido, prepararlo y entregarlo de punta a punta.
4. **Fase 3 — Cierre de jornada.** Gastos, fondo fijo, reposición, cierre con efectivo esperado vs. contado, conteo de inventario e informe diario. *Listo cuando:* una jornada completa se cierra y el administrador ve su informe.
5. **Fase 4 — Administración.** Trabajadores, horarios, asistencia, descuentos y pagos, e informes mensuales. *Listo cuando:* el administrador consulta un mes completo.
6. **Fase 5 — Prueba real y publicación.** Prueba con el personal de TRISMASH, ajustes, despliegue en el dominio y respaldos automáticos. *Listo cuando:* el sistema corre en producción con respaldos verificados.

Las fechas se definen después de la Fase 0, cuando sepamos cuánto tiempo real tenemos cada uno.

## 16. Convenciones de código y buenas prácticas

Queremos que el código de uno lo pueda leer y modificar el otro sin explicación. Estas convenciones se pueden ajustar entre los dos, pero una vez acordadas se respetan.

**Backend (Java y Spring Boot)**

- **Capas:** el controller solo recibe, valida el formato y delega; la lógica de negocio y las transacciones (`@Transactional`) viven en el service; el repository solo hace consultas.
- **DTOs:** de entrada y de salida, como `record` de Java. Las entidades JPA no salen del módulo.
- **Nombres:** clases en `PascalCase`, métodos y variables en `camelCase`, constantes en `MAYUSCULAS_CON_GUION_BAJO`. Para el lenguaje del negocio usamos español (`Pedido`, `Jornada`, `cierreDeCaja`) y para lo técnico, inglés (`Service`, `Controller`, `Repository`). Propuesta: confirmarla en la sección 17.
- **Código limpio:** métodos cortos con una sola responsabilidad, sin números mágicos (constantes o configuración), sin código comentado y sin `System.out.println` (se usa SLF4J para los logs).
- **Inyección de dependencias** por constructor, no por campo.
- **Errores:** excepciones propias del dominio (por ejemplo `JornadaCerradaException`) y un manejador global (`@RestControllerAdvice`) que devuelve siempre el mismo formato de error.
- **Dinero:** siempre `BigDecimal` con escala 2 y `RoundingMode.HALF_UP`, a través de una utilidad única en `shared/`.
- **Fechas:** se inyecta un `Clock`; la zona del negocio es `America/La_Paz`.
- **Dependencias nuevas:** se conversan antes de agregarlas al `pom.xml`.

**API REST**

- URLs en plural y en minúsculas: `/api/pedidos`, `/api/pedidos/{id}`, `/api/caja/jornadas`.
- Métodos HTTP con su significado: `GET` consulta, `POST` crea, `PUT`/`PATCH` modifica, `DELETE` elimina o desactiva.
- Códigos de respuesta: 200 y 201 si salió bien, 400 por datos inválidos, 401 sin sesión, 403 sin permiso, 404 no existe, 409 conflicto con una regla de negocio (por ejemplo cerrar una jornada ya cerrada).
- JSON en `camelCase`, fechas en formato ISO-8601, listas largas con paginación.
- Cada endpoint queda documentado en Swagger (springdoc).

**Frontend**

- TypeScript en modo estricto.
- Componentes pequeños; el acceso a la API en servicios separados; la lógica de negocio importante vive en el backend, no en las pantallas.
- Formularios con validación visible para el usuario, aunque el servidor siempre valida de nuevo.
- Pantallas pensadas primero para celular y tablet (diseño responsive), porque caja y cocina pueden usarlas así.
- ESLint y Prettier para un formato único.

**Formato y calidad**

- `.editorconfig` en la raíz para que los dos IDE usen la misma indentación y codificación.
- Un formateador automático en el backend (por ejemplo Spotless) y ESLint/Prettier en el frontend, revisados también en la integración continua.
- Los pull requests no mezclan cambios de formato con cambios de lógica.

**Documentación**

- El `README.md` explica cómo levantar el proyecto desde cero en pocos minutos.
- Las decisiones importantes de arquitectura se anotan en `docs/decisiones/`, una nota corta por decisión (qué se decidió y por qué), para no discutir lo mismo dos veces.
- Los comentarios explican el porqué de algo no obvio, no repiten lo que dice el código.

## 17. Decisiones pendientes y riesgos

Hay decisiones que debemos tomar antes de empezar, o a medida que avancen las fases, y riesgos que conviene tener presentes desde ahora.

**Decisiones pendientes**

| Decisión | Opciones | Propuesta | Cuándo |
| --- | --- | --- | --- |
| Frontend | React + Vite + TypeScript o Angular | Angular si preferimos estructura parecida a Spring; React si pesa más la comunidad y la demanda del mercado | Antes de la Fase 0 |
| Java y construcción | Java 21 LTS, Maven o Gradle | Java 21 y Maven | Antes de la Fase 0 |
| Repositorio remoto | GitHub o GitLab | GitHub con ramas protegidas | Antes de la Fase 0 |
| Idioma del código | Todo en inglés o dominio en español | Dominio en español, términos técnicos en inglés | Antes de la Fase 0 |
| Identificadores | `id` numérico autoincremental o UUID | Numérico, salvo que haya motivo para UUID | Fase 1 |
| Dónde guardar el JWT | Cookie `HttpOnly` o almacenamiento del navegador | Cookie `HttpOnly` (frontend y API bajo el mismo dominio) | Fase 1 |
| Horario de acceso de caja | Hora exacta de inicio de acceso; qué pasa si el cierre no está completo a la hora de corte | Que caja pueda terminar el cierre pendiente aunque pase el horario | Con el administrador, antes de la Fase 1 |
| Numeración de comandas | Reinicia cada jornada o es continua | Reinicia cada jornada | Con el administrador, antes de la Fase 2 |
| Pago mixto | Cómo se registra la distribución | La suma de efectivo y QR debe igualar el total | Fase 2 |
| Descuentos a trabajadores | Reglas por tardanza y salida anticipada | Definirlas según cómo se paga hoy en TRISMASH | Con el administrador, antes de la Fase 4 |
| Hosting y dominio | VPS o plataforma administrada; compra del dominio | VPS con Docker Compose | Antes de la Fase 5 |

**Riesgos**

| Riesgo | Mitigación |
| --- | --- |
| El alcance crece y la versión 1 no termina | Mantener la lista de la sección 2; lo nuevo entra como versión 2 |
| Los módulos se enredan y aparecen dependencias circulares | Test de arquitectura (Modulith o ArchUnit) en la integración continua y revisión de pull requests |
| Errores en dinero o redondeos | `BigDecimal` en todo el sistema, utilidad única y tests de las reglas de caja |
| Desfase de horario por la zona horaria del servidor | `TZ=America/La_Paz` configurada, `Clock` inyectado y tests de horario |
| Pérdida de datos | Respaldos diarios fuera del servidor y restauración probada |
| Se cae Internet en el local | La versión 1 necesita conexión; acordar con TRISMASH un procedimiento manual temporal (anotar en papel y registrar después). El modo sin conexión queda para una versión futura |
| Conflictos entre los dos desarrolladores | Dividir por módulos, migraciones con fecha y hora, pull requests cortos, avisar al tocar `shared/` |
| El personal no adopta el sistema | Pantallas simples y rápidas, prueba con el personal real en la Fase 5 y ajustes según su opinión |
| Cambian las reglas del negocio | Confirmar las reglas con el administrador antes de programarlas y dejarlas escritas en `docs/` |
