El diagrama muestra **todas las clases, interfaces, enums y records** del sistema, en inglés y con los nombres exactos del código, organizadas por capas. Cada atributo y método lleva su modificador de acceso: `-` private, `+` public, `#` protected; lo estático va subrayado.

![Class diagram](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/diagrams/class-diagram.png)

## Capas

| Paquete | Qué contiene |
|---|---|
| `ui` | Controladores de las pantallas JavaFX (LoginController, MainMenuController, BookController, MemberController, LoanController, ReportController). |
| `service` | Reglas del negocio y validaciones (AuthService, BookService, MemberService, LoanService, ReportService). |
| `repository` | Interfaces de acceso a datos: dicen **qué** se puede pedir. |
| `repository.jdbc` | Implementaciones con JDBC y PreparedStatement: dicen **cómo** se consulta Supabase. |
| `domain` | Entidades (User, Book, Member, Loan) y los records de los reportes. |
| `strategy` | Cálculo de multas (FineStrategy, PerDayFineStrategy, CappedFineStrategy). |
| `report` | Exportación de reportes (ReportExporter, CsvReportExporter, PdfReportExporter, ReportExporterFactory, ReportFormat, ReportType). |
| `exception` | Errores propios del sistema: DomainException y sus hijas AuthenticationException, BusinessRuleException, DataAccessException y EntityNotFoundException. |
| `config` | Configuración y conexión (AppConfig, DatabaseConnection). |

## Patrones de diseño que se ven en el diagrama

| Patrón | Dónde |
|---|---|
| Singleton | `DatabaseConnection` (una sola conexión compartida). |
| Repository | Las interfaces de `repository` y sus clases `Jdbc…`. |
| Strategy | `FineStrategy` con `PerDayFineStrategy` y `CappedFineStrategy`. |
| Factory Method | `ReportExporterFactory` crea el exportador según `ReportFormat`. |

## Cómo leer las flechas

| Flecha | Significa |
|---|---|
| Punteada con triángulo vacío | implements (una clase implementa una interfaz) |
| Sólida con triángulo vacío | extends (herencia) |
| Sólida con punta abierta | association (una clase guarda a otra como atributo) |
| Punteada con punta abierta | dependency (una clase usa o crea a otra) |

