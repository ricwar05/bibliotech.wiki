# BiblioTech Panamá

**BiblioTech Panamá** es una aplicación de escritorio para administrar una biblioteca: el catálogo de libros, los socios, los préstamos y las devoluciones. Calcula las multas por atraso de forma automática y genera reportes que se pueden exportar a Excel.

![Menú principal](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/capturas/menu-admin-con-reporte.png)

## Funcionalidades principales

- **Inicio de sesión con roles:** administrador y bibliotecario. Las contraseñas se guardan cifradas con BCrypt.
- **Catálogo de libros:** registrar, editar, eliminar y buscar libros, con validación de ISBN, año y copias.
- **Socios:** registrar, editar y buscar socios, con validación de documento y correo.
- **Préstamos y devoluciones:** controla las copias disponibles, no presta a socios con préstamos vencidos y calcula la multa al devolver (B/. 0.50 por día de atraso, con un máximo de B/. 10.00).
- **Búsqueda instantánea:** las tablas se filtran mientras se escribe.
- **Reportes (solo administrador):** libros más prestados, préstamos vencidos y socios con multas, exportables a CSV.
- **Tolerancia a fallas de conexión:** si se cae internet, la aplicación avisa y se reconecta sola cuando vuelve la conexión.

## Tecnologías

| Tecnología | Versión | Uso |
|---|---|---|
| Java | 21 | Lenguaje principal |
| JavaFX | 21.0.5 | Interfaz gráfica |
| Maven | 3.9+ | Compilación y dependencias |
| Supabase (PostgreSQL) | — | Base de datos en la nube |
| JDBC (driver PostgreSQL) | 42.7.4 | Conexión a la base de datos |
| jBCrypt | 0.4 | Cifrado de contraseñas |
| JUnit 5 | 5.11.3 | Pruebas automáticas |

## Arquitectura en una línea

La aplicación está organizada en capas: **interfaz (JavaFX) → servicios (reglas del negocio) → repositorios (acceso a datos) → Supabase**. Usa los patrones Singleton, Repository, Strategy y Factory Method. El detalle está en la página [Arquitectura](Arquitectura).

## Equipo

| Integrante | Rol | Aportes principales |
|---|---|---|
| Ricardo Guerra | Líder del proyecto | Organización en Jira y GitHub, conexión y reconexión a la base de datos, pantalla de reportes, arquitectura y manual de configuración |
| Nelson Guerra | Desarrollador | Repositorios y consultas SQL de reportes, modelo de datos, diagrama de clases y plan de pruebas |
| Pedro Martínez | Desarrollador | Búsqueda instantánea, validaciones, pruebas automáticas, diagramas de flujo, casos de uso y manual de usuario |

## Cómo usar esta Wiki

Usa el **índice de la derecha** para moverte entre las páginas:

- **Para entender el sistema:** Arquitectura, Modelo de datos y los diagramas (clases, casos de uso, secuencia y flujo).
- **Para instalarlo y ejecutarlo:** Manual de configuración.
- **Para usarlo:** Manual de usuario.
- **Para ver cómo se probó:** Plan de pruebas.