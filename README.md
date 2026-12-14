# JM FIT APP

Aplicación web que administra un **gimnasio** y una **tienda de suplementos** desde un mismo sistema: clientes, planes y pagos, rutinas de entrenamiento, seguimiento de progreso, pedidos y reportes, con permisos distintos según el tipo de usuario.

Proyecto académico en equipo (octubre – diciembre de 2026): 5 personas, 7 sprints semanales, historias de usuario y *pull requests* con revisión de código.

## Qué hace

- **Planes y pagos:** vigencia, prórroga, abonos, liquidación y reversos; los pagos no se editan, se corrigen con un reverso para que el historial siempre cuadre.
- **Entrenamiento:** ejercicios, rutinas estándar y personalizadas (días, bloques, triseries, circuitos, dropsets), sesiones diarias y checklist.
- **Progreso:** medidas, métricas y fotos de progreso que el administrador revisa antes de publicarlas.
- **Tienda:** catálogo, descuentos, carrito y pedidos con comprobante; se puede comprar sin cuenta y consultar el pedido con un número y un código.
- **Quejas y notificaciones:** seguimiento de quejas y avisos dentro de la app.
- **Indicadores y reportes:** dashboard del superadministrador, reportes de ingresos y de entrenamientos.

## Roles

| Rol | Qué puede hacer |
|---|---|
| Superadministrador | Gestiona planes, pagos, pedidos, fotos, quejas y ve los indicadores |
| Entrenador | Atiende a sus clientes: rutinas, progreso y galería de fotos |
| Cliente interno | Entrena con su rutina, sube fotos, ve su plan, pedidos y avisos |
| Cliente externo | Compra en la tienda sin registrarse y consulta su pedido |

## Aspectos técnicos destacados

- **API REST** con autenticación **JWT** y permisos por rol.
- **Base de datos versionada con Flyway**: cada cambio del esquema es una migración revisable.
- **Reglas de negocio también en la base de datos** (vistas y *triggers*), por ejemplo los estados de cada plan y la inmutabilidad de los pagos.
- **Privacidad de datos:** consentimientos por tipo (datos personales, de salud, fotos privadas y públicas) con historial y posibilidad de revocarlos, en línea con la Ley 1581 de protección de datos de Colombia.
- **Fotos protegidas:** validación del formato por contenido, eliminación de metadatos EXIF y entrega mediante URL firmadas.
- **Pruebas automáticas** en backend y frontend.

## Tecnologías

| Capa | Tecnologías |
|---|---|
| Backend | Java 21, Spring Boot 4, Spring Security (JWT), Flyway |
| Base de datos | PostgreSQL |
| Frontend | Vue 3, TypeScript, Pinia |
| Pruebas | JUnit, Mockito, Vitest |

## Estructura del repositorio

```
backend/    API REST (Maven)
frontend/   Aplicación Vue 3
```

## Cómo ejecutarlo

Requisitos: JDK 21, Maven, Node.js (LTS) y PostgreSQL.

1. Crea la base de datos `jmfit_db` y configura la conexión en `backend/src/main/resources/application.yml`. Las tablas se crean al arrancar (migraciones de Flyway).
2. Backend, desde `backend/`:
   ```bash
   mvn spring-boot:run
   ```
3. Frontend, desde `frontend/`:
   ```bash
   npm install
   npm run dev
   ```

Pruebas: `mvn test` (backend) y `npm run test` (frontend).

## Equipo

Juan Ahumada · Sofía Barrera · Sebastián Rivera · Andrés Cadena · Álvaro Lucumi

## Limitaciones y próximos pasos

- Los pagos los registra manualmente el administrador; el siguiente paso sería integrar una pasarela de pagos.
- Las imágenes se guardan en almacenamiento local; el siguiente paso sería migrarlas a la nube.
