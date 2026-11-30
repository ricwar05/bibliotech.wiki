El sistema es una aplicación de escritorio en **Java 21 + JavaFX** que guarda sus datos en **Supabase (PostgreSQL en la nube)**. El código está organizado en **capas**: cada capa tiene una sola responsabilidad y solo conoce a la capa de abajo, por medio de interfaces.
 
## Capas
 
```mermaid
flowchart TD
    UI["ui · Pantallas JavaFX<br/>LoginController, BookController, LoanController, ReportController…"]
    SV["service · Reglas del negocio<br/>AuthService, BookService, MemberService, LoanService, ReportService"]
    RP["repository · Interfaces<br/>UserRepository, BookRepository, MemberRepository, LoanRepository, ReportRepository"]
    JD["repository.jdbc · SQL con PreparedStatement<br/>JdbcUserRepository, JdbcBookRepository…"]
    DB[("Supabase · PostgreSQL")]
    CF["config · AppConfig + DatabaseConnection (Singleton)"]
    UI --> SV --> RP
    JD -. implements .-> RP
    JD --> DB
    JD --> CF
```
 
| Paquete | Responsabilidad | Regla |
|---|---|---|
| `ui` | Recibir clics, leer los campos y mostrar mensajes. | No tiene SQL ni reglas del negocio. |
| `service` | Validaciones y reglas: ISBN, documento, préstamos vencidos, multas, transacciones. | Solo conoce interfaces de `repository`. |
| `repository` | Interfaces: dicen **qué** datos se pueden pedir. | Sin detalles de base de datos. |
| `repository.jdbc` | Implementaciones: dicen **cómo** se consulta Supabase. | Único lugar con SQL; siempre `PreparedStatement`. |
| `domain` | Entidades (`User`, `Book`, `Member`, `Loan`) y records de reportes. | Sin dependencias de JavaFX ni JDBC. |
| `strategy` | Cálculo de multas. | Intercambiable sin tocar `LoanService`. |
| `report` | Exportación de reportes (CSV). | Se crea con una fábrica. |
| `exception` | Errores propios (`DomainException` y sus hijas). | La pantalla los convierte en mensajes amables. |
| `config` | Lectura de `application.properties` y conexión única. | Las credenciales nunca están en el código. |
 
La clase `App` es el **punto de arranque**: crea los repositorios JDBC, se los pasa a los servicios por constructor y arma cada pantalla. Es la única que conoce las clases concretas.
 
## Patrones de diseño
 
| Patrón | Clases | Para qué |
|---|---|---|
| Singleton | `DatabaseConnection` | Una sola conexión compartida; si se cae, `getConnection()` abre una nueva. |
| Repository | `BookRepository` + `JdbcBookRepository` (y las demás) | Separar las reglas del negocio del SQL. |
| Strategy | `FineStrategy`, `PerDayFineStrategy`, `CappedFineStrategy` | Cambiar la forma de calcular multas sin modificar el servicio. Hoy: B/. 0.50 por día con tope de B/. 10.00. |
| Factory Method | `ReportExporterFactory` + `ReportFormat` | Crear el exportador correcto (CSV) según el formato pedido. |
 
## Principios SOLID
 
| Principio | Dónde se ve |
|---|---|
| S · Responsabilidad única | `LoanController` (pantalla), `LoanService` (reglas) y `JdbcLoanRepository` (SQL) son clases distintas. |
| O · Abierto/cerrado | Una nueva forma de multa es una nueva clase de `FineStrategy`; `LoanService` no cambia. |
| L · Sustitución de Liskov | `PerDayFineStrategy` y `CappedFineStrategy` funcionan en cualquier lugar donde se pide `FineStrategy`. |
| I · Segregación de interfaces | Un repositorio por entidad: `LoanRepository` solo tiene operaciones de préstamos. |
| D · Inversión de dependencias | Los servicios reciben interfaces por constructor; solo `App` crea las clases concretas. |
 
## Decisiones técnicas
 
- **Transacciones:** registrar un préstamo guarda el préstamo y descuenta un ejemplar dentro de una misma transacción (`setAutoCommit(false)` → `commit()`); si algo falla, `rollback()` deshace todo.
- **Reconexión:** `DatabaseConnection` revisa la conexión con `isValid(3)` antes de usarla y abre una nueva si se cayó. Si no hay internet, la aplicación muestra un mensaje y no se cierra.
- **Seguridad:** contraseñas con hash BCrypt; todas las consultas con `PreparedStatement` (evita inyección SQL); credenciales fuera del repositorio.
- **Fechas:** los días de atraso y las multas se calculan en Java con `LocalDate`, no con la fecha del servidor, para evitar diferencias de zona horaria.
- **Pruebas:** 20 pruebas JUnit 5 sobre la lógica (multas, préstamos, validaciones, reportes), usando repositorios falsos en memoria, sin necesidad de internet.
 
## Diagramas relacionados
 
- [Diagrama de clases](Diagrama-de-clases)
- [Diagrama de secuencia](Diagrama-de-secuencia)
- [Modelo de datos](Modelo-de-datos)
 