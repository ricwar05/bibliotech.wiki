# Diagramas de flujo

Estos diagramas muestran, paso a paso, qué hace la aplicación en cada proceso y **todos los caminos de error**: datos inválidos, usuario o contraseña incorrectos y caída de la conexión a internet. Los textos entre comillas son los mensajes exactos que muestra la aplicación.

**Figuras:** óvalo = inicio o fin · rectángulo = acción · rombo = pregunta (Sí / No) · paralelogramo = mensaje en pantalla (los errores en rojo).

## 1. Iniciar sesión

Revisa la conexión al abrir la aplicación, los campos vacíos, si el usuario existe, si está activo y si la contraseña coincide. Según el rol, muestra el menú con o sin el botón Reportes.

![Flujo de inicio de sesión](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/diagrams/flow-login.png)

## 2. Guardar o eliminar un libro

Valida el ISBN, el título, el autor, el año y los ejemplares; no permite ISBN repetidos ni eliminar un libro que tiene ejemplares prestados.

![Flujo de libros](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/diagrams/flow-books.png)

## 3. Guardar o eliminar un socio

Valida el documento, el nombre, el correo y el teléfono; no permite documentos repetidos ni eliminar un socio con préstamos activos.

![Flujo de socios](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/diagrams/flow-members.png)

## 4. Registrar un préstamo

Revisa que se haya elegido un libro y un socio, que el socio no tenga préstamos vencidos y que haya ejemplares disponibles. El préstamo vence a los 14 días.

![Flujo de préstamo](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/diagrams/flow-loan.png)

## 5. Devolver un libro

Calcula si hay atraso y la multa: B/. 0.50 por día, con un máximo de B/. 10.00.

![Flujo de devolución](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/diagrams/flow-return.png)

## 6. Reportes (solo administrador)

Genera el reporte elegido y lo exporta a CSV; incluye los casos de reporte sin datos, exportar sin generar, exportación cancelada y error al guardar el archivo.

![Flujo de reportes](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/diagrams/flow-reports.png)

## 7. Se cae internet dentro de una pantalla

La aplicación no se cierra: muestra un mensaje, y al volver a abrir la pantalla se reconecta sola si la conexión regresó.

![Flujo de conexión](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/diagrams/flow-connection.png)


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


# Manual de usuario

Este manual explica cómo usar **BiblioTech Panamá**, pantalla por pantalla. Está pensado para las personas que atienden la biblioteca; no hace falta saber de programación.

## 1. ¿Quién usa el sistema?

| Rol | Qué puede hacer |
|---|---|
| **Bibliotecario** | Libros, socios, préstamos y devoluciones. |
| **Administrador** | Todo lo del bibliotecario y además **Reportes**. |

El usuario y la contraseña los entrega el administrador del sistema.

## 2. Iniciar sesión

![Pantalla de inicio de sesión](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/capturas/manual-login.png)

| Campo / botón | Para qué sirve | Reglas |
|---|---|---|
| Usuario | Su nombre de usuario | Obligatorio |
| Contraseña | Su contraseña (se ve con puntos) | Obligatoria |
| Ingresar | Entra al sistema | - |

**Mensajes que pueden salir:**

| Mensaje | Qué significa / qué hacer |
|---|---|
| "Por favor ingrese usuario y contraseña." | Dejó un campo vacío. |
| "Usuario o contraseña incorrectos." | El usuario no existe o la contraseña está mal. Por seguridad, el sistema no dice cuál de los dos. |
| "No se pudo conectar con el servidor. Revise su conexión a internet e intente de nuevo." | Se cayó internet al ingresar. Revise la conexión e intente otra vez. |

**Si al abrir la aplicación no hay internet**, sale esta pantalla. Cuando vuelva la conexión, presione **Reintentar**.

![Pantalla sin conexión](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/capturas/manual-sin-conexion.png)

## 3. Menú principal

![Menú principal](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/capturas/manual-menu.png)

| Botón | Qué hace |
|---|---|
| Gestión de Libros | Abre el catálogo de libros. |
| Gestión de Socios | Abre la lista de socios. |
| Gestión de Préstamos | Abre los préstamos activos, para prestar y devolver. |
| Reportes (solo administrador) | Abre los reportes. **El bibliotecario no ve este botón.** |
| Cerrar sesión | Sale y vuelve al inicio de sesión. |

## 4. Gestión de Libros

![Pantalla de libros](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/capturas/manual-libros.png)

A la izquierda está la **tabla de libros** (ISBN, título, autor, año, total y disponibles). A la derecha, el formulario **Datos del libro**.

| Campo | Reglas | Ejemplo válido | Ejemplo inválido |
|---|---|---|---|
| ISBN (10 o 13 dígitos) | Solo números: exactamente 10 o 13. Los guiones se quitan solos. No puede repetirse. No se cambia al editar. | 9789962000017 | 97899ABC0001 |
| Título | Obligatorio, máximo 200 caracteres. | Cien años de soledad | (vacío) |
| Autor | Obligatorio, máximo 150 caracteres. | Gabriel García Márquez | (vacío) |
| Año de publicación | Número entre 1450 y el año actual. | 1967 | 1200 |
| Ejemplares | Número entero, mínimo 1. Al editar, no puede ser menor que los ejemplares prestados. | 3 | 0 |

| Botón | Qué hace |
|---|---|
| Buscar (cuadro "Buscar por título o autor") | La tabla se filtra **mientras usted escribe**. |
| Nuevo | Limpia el formulario para registrar otro libro. |
| Guardar | Registra el libro nuevo o guarda los cambios del libro elegido. |
| Eliminar | Borra el libro elegido (pide confirmación). |
| Menú | Vuelve al menú principal. |

**Mensajes:** "Libro registrado", "Libro actualizado", "Libro eliminado", "Seleccione un libro de la tabla", "El ISBN debe tener 10 o 13 dígitos", "El título es obligatorio", "El autor es obligatorio", "El año debe estar entre 1450 y ...", "Ya existe un libro con el ISBN ...", "No se puede eliminar: hay ejemplares prestados", "Error con la base de datos. Intente de nuevo."

## 5. Gestión de Socios

![Pantalla de socios](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/capturas/manual-socios.png)

| Campo | Reglas | Ejemplo válido | Ejemplo inválido |
|---|---|---|---|
| Documento (cédula o pasaporte) | De 5 a 20 caracteres: letras, números o guiones. Las minúsculas se pasan a mayúsculas. No puede repetirse. | 8-123-456 · PE-333-333 | 8-123*45 |
| Nombre completo | Obligatorio, máximo 120 caracteres. | Ana Pérez | (vacío) |
| Correo (opcional) | Formato nombre@dominio.algo, máximo 120. No puede repetirse. | ana@correo.com | ://correo.com |
| Teléfono (opcional) | De 7 a 20 caracteres: números, espacios, + o guiones. | 6000-0001 | seis mil |
| Activo | Solo los socios activos pueden pedir préstamos. | ✓ | - |

Los botones **Buscar** (por nombre o documento), **Nuevo**, **Guardar**, **Eliminar** y **Menú** funcionan igual que en Libros.

**Mensajes:** "Socio registrado", "Socio actualizado", "Socio eliminado", "Seleccione un socio de la tabla", "El documento debe tener entre 5 y 20 caracteres (letras, números o guiones)", "El nombre es obligatorio", "El correo no tiene un formato válido", "El teléfono solo admite números, espacios, + y guiones", "Ya existe un socio con el documento ...", "No se puede eliminar: el socio tiene préstamos activos".

## 6. Gestión de Préstamos

![Pantalla de préstamos](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/capturas/manual-prestamos.png)

La tabla **Préstamos activos** muestra los libros que todavía no se han devuelto (N.º, libro, socio, fecha del préstamo y fecha de vencimiento). El cuadro **Buscar por libro o socio** filtra la tabla mientras se escribe.

**Cómo prestar un libro**

1. En **Libro**, elija el libro. Solo aparecen los que tienen ejemplares disponibles.
2. En **Socio**, elija el socio. Solo aparecen los socios activos.
3. Presione **Prestar**. Sale "Préstamo registrado. Vence el ...". El préstamo dura **14 días**.

**Cómo devolver un libro**

1. Haga clic en el préstamo en la tabla.
2. Presione **Devolver**.
3. Si llegó a tiempo: "Libro devuelto a tiempo, sin multa". Si llegó tarde: "Libro devuelto con multa de B/. ...".

**La multa:** B/. 0.50 por cada día de atraso, con un máximo de B/. 10.00.

**Mensajes:** "Elija un libro y un socio", "Seleccione un préstamo de la tabla", "El socio tiene un préstamo vencido sin devolver" (primero debe devolver el vencido), "No hay ejemplares disponibles de ...", "Error con la base de datos. Intente de nuevo."

## 7. Reportes (solo administrador)

![Pantalla de reportes](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/capturas/manual-reportes.png)

| Reporte | Qué muestra |
|---|---|
| Libros más prestados | Los 10 libros que más se han prestado: título, autor y veces prestado. |
| Préstamos vencidos | Préstamos que pasaron su fecha y no se han devuelto, con los días de atraso. |
| Socios con multas | Socios que han pagado multas: documento, nombre, préstamos con multa y total. |

**Cómo generar y exportar un reporte**

1. Elija el reporte en la lista y presione **Generar**. Abajo sale "... : N registros".
2. Presione **Exportar CSV**, elija la carpeta y presione **Guardar**. Sale "Reporte guardado en ...".
3. El archivo CSV se abre con Excel (columnas separadas por punto y coma, con tildes correctas).

**Mensajes:** "El reporte no tiene datos por ahora" (no es un error: todavía no hay datos de ese tipo), "Primero genere un reporte", "Exportación cancelada", "No se pudo guardar el archivo. Revise la carpeta elegida."

## 8. Si se cae internet

La aplicación **no se cierra**. Si una acción falla, sale "Error con la base de datos. Intente de nuevo.". Cuando vuelva la conexión, vaya al **Menú** y abra otra vez la pantalla: el sistema se reconecta solo.

## 9. Preguntas frecuentes

- **¿Por qué no aparece un socio al prestar?** Está inactivo. Actívelo en Gestión de Socios.
- **¿Por qué no aparece un libro al prestar?** No tiene ejemplares disponibles.
- **¿Por qué no puedo eliminar un libro?** Tiene ejemplares prestados. Primero deben devolverse.
- **¿Por qué no veo el botón Reportes?** Solo lo ve el administrador.
- **Olvidé mi contraseña.** Pídale al administrador del sistema que la restablezca.

## 10. Glosario

| Palabra | Significado |
|---|---|
| ISBN | Código de 10 o 13 números que identifica a un libro. |
| Ejemplar | Cada copia física de un libro. |
| Préstamo vencido | Préstamo que pasó su fecha de vencimiento y no se ha devuelto. |
| Multa | Cobro por devolver tarde: B/. 0.50 por día, máximo B/. 10.00. |
| CSV | Archivo de tabla que se abre con Excel. |

