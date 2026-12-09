Esta guía explica cómo instalar, configurar y ejecutar **BiblioTech Panamá** en una computadora nueva.
 
## 1. Requisitos
 
| Herramienta | Versión | Para qué | Cómo comprobarla |
|---|---|---|---|
| JDK (Java) | **21** (probado con Eclipse Temurin 21.0.13). **No usar Java 25**: las pruebas no arrancan | Compilar y ejecutar la aplicación | `java -version` y `mvn -v` (debe decir `Java version: 21`) |
| Apache Maven | **3.9.16** | Descargar librerías, compilar, probar y ejecutar | `mvn -v` |
| Git | Cualquiera reciente | Descargar el código | `git --version` |
| Cuenta de Supabase | — | Base de datos PostgreSQL en la nube | supabase.com |

> Si en la computadora hay más de un Java instalado, la variable de entorno `JAVA_HOME` debe apuntar a la carpeta del JDK 21 (por ejemplo `C:\Program Files\Eclipse Adoptium\jdk-21.0.13.10002-hotspot`). Maven usa el Java de `JAVA_HOME`.
 
## 2. Librerías (pom.xml)
 
Maven las descarga solo la primera vez que se compila.
 
| Librería | Versión | Para qué sirve |
|---|---|---|
| `org.openjfx:javafx-controls` | 21.0.5 | Pantallas, tablas, botones y campos |
| `org.openjfx:javafx-fxml` | 21.0.5 | Cargar las vistas `.fxml` |
| `org.postgresql:postgresql` | 42.7.4 | Driver JDBC para conectarse a Supabase |
| `org.mindrot:jbcrypt` | 0.4 | Hash y verificación de contraseñas |
| `org.junit.jupiter:junit-jupiter` | 5.11.3 | Pruebas automáticas (solo en pruebas) |
 
| Plugin | Versión | Para qué sirve |
|---|---|---|
| `maven-compiler-plugin` | 3.13.0 | Compila con Java 21 (`release 21`) |
| `maven-surefire-plugin` | 3.5.2 | Ejecuta las pruebas con `mvn test` |
| `javafx-maven-plugin` | 0.0.8 | Ejecuta la aplicación con `mvn javafx:run` (clase principal `pa.bibliotech.App`) |
 
## 3. Configurar Supabase
 
1. Entrar a **supabase.com** → **New project**. Elegir un nombre, una contraseña segura para la base de datos y la región.
2. **Región elegida: us-east-1 (Este de EE. UU., Norte de Virginia).** Se eligió porque es la región disponible más cercana a Panamá: menos distancia significa menos demora (latencia) en cada consulta, y la aplicación se siente más rápida.
3. Abrir **SQL Editor** → **New query** y ejecutar, en este orden:
   1. `database/01_schema.sql` (crea las 4 tablas con sus reglas)
   2. `database/02_seed.sql` (carga libros, socios y los usuarios iniciales de prueba)
4. Ir a **Connect** → **Session pooler** y copiar el host, el puerto y el usuario.
 
> Se usa el **Session pooler** (puerto 5432) y no la conexión directa porque la conexión directa de Supabase usa IPv6, y muchas redes de casa u oficina solo tienen IPv4.
 
## 4. Descargar y configurar el proyecto
 
```
git clone https://github.com/ricwar05/bibliotech.git
cd bibliotech
```
 
Copiar el archivo de ejemplo **en la raíz del proyecto** (junto a `pom.xml`):
 
```
copy application.properties.example application.properties
```
 
Abrir `application.properties` y completar los 3 datos con los del Session pooler:
 
```
db.url=jdbc:postgresql://aws-0-REGION.pooler.supabase.com:5432/postgres?sslmode=require
db.user=postgres.TU_PROJECT_REF
db.password=TU_CONTRASEÑA
```
 
> `application.properties` está en `.gitignore`: **nunca se sube a GitHub**, porque tiene la contraseña de la base de datos.
 
## 5. Compilar, probar y ejecutar
 
| Comando | Qué hace | Resultado esperado |
|---|---|---|
| `mvn clean test` | Compila y ejecuta las 20 pruebas | `Tests run: 20, Failures: 0` y `BUILD SUCCESS` |
| `mvn clean javafx:run` | Compila y abre la aplicación | Pantalla de inicio de sesión |
 
El usuario administrador inicial lo entrega el responsable del sistema por un canal privado.
 
## 6. Estructura del proyecto
 
```
bibliotech/
├── pom.xml                         configuración de Maven
├── application.properties.example  plantilla de configuración
├── database/                       01_schema.sql y 02_seed.sql
├── docs/                           diagramas, capturas y reportes de ejemplo
└── src/
    ├── main/java/pa/bibliotech/    código (ui, service, repository, domain…)
    ├── main/resources/pa/bibliotech/ui/   vistas .fxml
    └── test/java/pa/bibliotech/    pruebas JUnit
```
 
## 7. Errores conocidos y su solución
 
| Error | Causa | Solución |
|---|---|---|
| `'mvn' no se reconoce como un comando` | Maven no está instalado o no está en el PATH | Instalar Maven y agregar su carpeta `bin` a la variable PATH; abrir una terminal nueva. |
| `release version 21 not supported` | Se está usando un JDK anterior a 21 | Instalar el JDK 21 y revisar con `java -version`. |
| `No se encontró application.properties en la carpeta del proyecto` | Falta el archivo o está en otra carpeta | Copiar `application.properties.example` como `application.properties` en la raíz, junto a `pom.xml`. |
| `Falta la clave en application.properties: db.url` | El archivo existe, pero le falta un dato | Completar `db.url`, `db.user` y `db.password`. |
| La app abre la pantalla "Sin conexión" | No hay internet, o la URL, el usuario o la contraseña están mal | Revisar la conexión y los 3 datos; usar el **Session pooler**, no la conexión directa. |
| `Location is not set` al abrir una pantalla | Un archivo `.fxml` quedó en `src/main/java` | Los `.fxml` van en `src/main/resources/pa/bibliotech/ui`. |
| `package org.junit... does not exist` | Una prueba quedó en `src/main/java` | Las pruebas van en `src/test/java`. |
| Las tildes se ven mal al abrir el CSV en Excel | Excel no detecta UTF-8 | Ya resuelto: el exportador escribe una marca BOM al inicio del archivo. |
| La multa salía con un día de diferencia | La fecha del servidor está en UTC y no en hora de Panamá | Ya resuelto: las fechas se calculan en Java con `LocalDate.now()`. |
| Al hacer `git pull` se abre un editor (vim) | Git pide un mensaje para el merge | Usar `git pull --no-edit`. |
| Una imagen no se ve en la Wiki | Windows escondió la extensión y el archivo quedó como `nombre.png.png` | Activar "Extensiones de nombre de archivo" en el Explorador y revisar el nombre con `git status`. |
| `TestEngine with ID 'junit-jupiter' failed to discover tests` | Se está usando un Java distinto de 21 (por ejemplo Java 25) | Instalar el JDK 21 y hacer que `JAVA_HOME` apunte a él; revisar con `mvn -v` que diga `Java version: 21`. |
 