# Diagrama de casos de uso

El diagrama muestra **quién usa el sistema** (actores) y **qué puede hacer** cada uno (casos de uso). Está en inglés, con los mismos nombres que usa el proyecto.

![Use case diagram](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/diagrams/_use-case-diagram.png)

## Actores

| Actor | Quién es |
|---|---|
| Librarian | El bibliotecario: atiende a los socios, administra libros, socios y préstamos. |
| Administrator | Hace todo lo del bibliotecario y además genera reportes (por eso hereda de Librarian). |
| Supabase | Sistema externo: la base de datos en la nube donde se guarda todo. |

## Casos de uso

| Caso de uso | Actor | Qué hace | Qué pasa si falla |
|---|---|---|---|
| Log in | Librarian, Administrator | Entra al sistema con usuario y contraseña | "Usuario o contraseña incorrectos." o mensaje de falta de conexión |
| Log out | Librarian, Administrator | Cierra la sesión y vuelve al inicio | – |
| Manage books | Librarian | Registra, edita y elimina libros | Mensaje con el dato inválido; no elimina libros prestados |
| Manage members | Librarian | Registra, edita y elimina socios | Mensaje con el dato inválido; no elimina socios con préstamos activos |
| Search records | Librarian | Filtra las tablas mientras se escribe | – |
| Register loan | Librarian | Presta un libro a un socio por 14 días | No presta si el socio tiene un préstamo vencido o no hay ejemplares |
| Return loan | Librarian | Registra la devolución | Si hay atraso, cobra la multa |
| Generate report | Administrator | Muestra uno de los 3 reportes | "El reporte no tiene datos por ahora" |
| Export report to CSV | Administrator | Guarda el reporte en un archivo CSV | "Exportación cancelada" o "No se pudo guardar el archivo..." |

## Relaciones

- **«include»** (siempre ocurre como parte del caso): Register loan incluye *Check member status* y *Check book availability*; Return loan incluye *Calculate fine*.
- **«extend»** (ocurre solo a veces): *Export report to CSV* extiende *Generate report*; *Show connection error* extiende *Log in* y los casos que usan la base de datos.