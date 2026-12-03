# TRISMASH — Instrucciones para el agente

## Qué es este proyecto

Sistema web de gestión para TRISMASH: pedidos y comandas, caja (jornada, gastos, cierre), inventario, trabajadores, productos y reportes. Es un **monolito modular** con Java + Spring Boot, PostgreSQL, Flyway, Docker y Git. El frontend (React o Angular) está pendiente de decidir. Trabajamos dos desarrolladores; uno de ellos está aprendiendo.

## Documento de referencia

La guía completa (reglas de negocio, stack, arquitectura, pruebas, Git, Docker, despliegue, decisiones pendientes) está aquí. Léela y síguela:

@./docs/TRISMASH-arquitectura.md

## Reglas que siempre debes respetar

**Arquitectura**

- Package by feature: `com.trismash.<modulo>`, y dentro de cada módulo `web`, `service`, `repository`, `domain` más una API pública (interfaz, por ejemplo `CatalogoApi`).
- Módulos: `shared`, `auth`, `catalogo`, `caja`, `pedidos`, `inventario`, `trabajadores`, `reportes`.
- Un módulo nunca usa el repository ni las entidades JPA de otro. Se comunica solo por su API pública o por eventos de Spring, y se relaciona por ID.
- Dependencias permitidas (A → B significa "A usa a B"): `pedidos` → `catalogo`, `caja`; `inventario` → `caja`; `caja` → `auth`; `trabajadores` → `auth`; `reportes` → todos (solo lectura). Todos pueden usar `shared`. Nadie depende de `reportes`. Sin ciclos.
- El controller solo recibe, valida el formato y delega. Las reglas de negocio y `@Transactional` viven en el service. Los DTOs son `record` y las entidades JPA nunca salen del módulo.

**Datos y dinero**

- Dinero: `BigDecimal` en Java y `NUMERIC(12,2)` en PostgreSQL. Nunca `double` ni `float`.
- Todo cambio de base de datos es una migración Flyway: `V<aaaaMMddHHmm>__descripcion.sql`. No se editan las ya subidas. Hibernate con `ddl-auto: validate`.
- Fechas con `TIMESTAMPTZ`, zona `America/La_Paz`, e inyectando un `Clock` (nunca `LocalDateTime.now()` directo).
- Nada se borra: productos, categorías y trabajadores se desactivan (`activo = false`).
- El precio de cada producto se copia a `detalle_pedido` al vender.

**Seguridad**

- Los permisos se validan en el servidor. Roles: `ADMIN`, `CAJA`, `COCINA`.
- El horario de acceso de caja se valida en el backend y es configurable, no está escrito fijo.
- Secretos y credenciales solo en variables de entorno. Nunca en el código, en logs ni en Git (`.env` no se sube; solo `.env.example`).

**Código**

- Nombres del negocio en español (`Pedido`, `Jornada`), términos técnicos en inglés (`Service`, `Controller`).
- Inyección por constructor, logs con SLF4J (sin `System.out.println`), sin código comentado, sin números mágicos.
- Errores con excepciones de dominio y un `@RestControllerAdvice`. API REST con URLs en plural y códigos HTTP correctos (400, 401, 403, 404, 409).

**Pruebas**

- Toda regla de negocio lleva test unitario (JUnit 5, Mockito, AssertJ). Clases `*Test` (unitarias) y `*IT` (integración).
- Integración con PostgreSQL real (Testcontainers), no H2.
- Los montos `BigDecimal` se comparan con `isEqualByComparingTo`, no con `equals`.

**Git**

- Ramas `tipo/modulo-descripcion` y commits con Conventional Commits (`feat(pedidos): ...`).
- Nada directo a `main`; pull requests pequeños y revisados por el otro desarrollador.
- No hagas commit ni push a menos que te lo pida.

## Cómo quiero que trabajes

- Responde siempre en español.
- Antes de implementar algo no trivial, propón un plan breve y espera mi confirmación.
- Si una regla de negocio no está clara en la guía, pregúntame. No la inventes.
- Haz cambios pequeños y enfocados. No refactorices ni toques archivos fuera de lo pedido.
- No agregues dependencias ni cambies el stack sin preguntarme.
- Si lo que pido contradice la guía, avísame antes de hacerlo.
- Al terminar cada tarea, dime qué archivos cambiaste y cómo probarlo (el comando exacto).
- Si estoy aprendiendo, explica el porqué en pocas líneas y no pegues bloques enormes de código sin explicación.

## Comandos habituales

Ajustar cuando exista el proyecto.

```text
docker compose up -d                                          # levantar PostgreSQL
mvn spring-boot:run -Dspring-boot.run.profiles=dev            # backend en localhost
mvn test                                                      # tests unitarios y de arquitectura
mvn verify                                                    # incluye tests de integración
npm run dev                                                   # frontend (si es React con Vite)
npm test                                                      # tests del frontend
```

## Decisiones aún abiertas

No las asumas; pregúntame si una tarea depende de ellas: framework del frontend (React o Angular), Java 21 + Maven (propuesta), GitHub o GitLab, dónde guardar el JWT, horario exacto de acceso de caja, numeración de comandas y reglas de descuento a trabajadores. El detalle está en la sección 17 de la guía.

## Estado actual del proyecto

Fase actual: 0 (preparación). Actualizar esta línea al avanzar de fase.
