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

