# Diagrama de secuencia

El diagrama muestra, **de principio a fin**, cómo colaboran los objetos del sistema cuando un usuario **inicia sesión y registra un préstamo**. Está en inglés, con los nombres exactos de las clases y métodos del código. Los textos entre comillas (en rojo) son los mensajes que ve el usuario, tal como aparecen en la aplicación.

![Sequence diagram](https://raw.githubusercontent.com/ricwar05/bibliotech/develop/docs/diagrams/sequence-diagram.png)

## Participantes

| Participante | Capa | Papel en el recorrido |
|---|---|---|
| Librarian | Usuario | Escribe sus datos, abre la pantalla y presta el libro. |
| LoginController, MainMenuController, LoanController | ui | Reciben los clics y muestran los mensajes. |
| App | — | Arma cada pantalla y le entrega sus dependencias. |
| AuthService, LoanService | service | Aplican las reglas del negocio. |
| UserRepository, MemberRepository, LoanRepository, BookRepository | repository | Son los únicos que hablan con la base de datos. |
| Supabase | Base de datos | Guarda y devuelve los datos (PostgreSQL). |

## El recorrido

1. **Inicio de sesión.** `LoginController` revisa que los campos no estén vacíos y llama a `AuthService.authenticate()`. El servicio busca el usuario con `UserRepository.findByUsername()` y compara la contraseña con `BCrypt.checkpw()`.
   - Si se cae la conexión: `DataAccessException` → "No se pudo conectar con el servidor…".
   - Si el usuario no existe, está inactivo o la contraseña está mal: `Optional.empty()` → "Usuario o contraseña incorrectos." (el mismo mensaje en los tres casos, por seguridad).
   - Si todo está bien: `App` muestra el menú; el botón Reportes solo aparece si el rol es ADMIN.
2. **Abrir préstamos.** El clic en "Gestión de Préstamos" llega a `App`, que crea `LoanController`.
3. **Registrar el préstamo.** `LoanService.registerLoan()` busca al socio, revisa que no tenga préstamos vencidos y busca el libro.
   - Socio con préstamo vencido o libro sin ejemplares: `BusinessRuleException` con su mensaje.
   - Todo válido: dentro de **una transacción** guarda el préstamo (`INSERT loans`), descuenta un ejemplar (`UPDATE books`) y hace `commit()`.
   - Si la base falla a mitad de camino: `rollback()` deshace todo y el usuario ve "Error con la base de datos. Intente de nuevo.".

## Cómo leer el diagrama

| Elemento | Significa |
|---|---|
| Flecha sólida | Llamada a un método |
| Flecha punteada | Respuesta o excepción que regresa |
| Flecha que vuelve a la misma línea | El objeto hace algo él mismo |
| Recuadro **alt** | Caminos alternativos: se cumple solo uno, según la condición entre corchetes |

