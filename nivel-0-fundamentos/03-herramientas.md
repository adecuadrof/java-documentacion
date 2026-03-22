# Herramientas del entorno de desarrollo Java

## Índice

- [Herramientas del entorno de desarrollo Java](#herramientas-del-entorno-de-desarrollo-java)
  - [Índice](#índice)
  - [IDE - Entorno de Desarrollo Integrado](#ide---entorno-de-desarrollo-integrado)
    - [IntelliJ IDEA - El estándar de la industria](#intellij-idea---el-estándar-de-la-industria)
      - [Intalación de IntelliJ IDEA](#intalación-de-intellij-idea)
      - [Configuraciones esenciales al arrancar IntelliJ](#configuraciones-esenciales-al-arrancar-intellij)
    - [Eclipse - La alternativa histórica](#eclipse---la-alternativa-histórica)
    - [VS Code - El caso especial](#vs-code---el-caso-especial)
  - [SDKMAN - Gestión de versiones de Java](#sdkman---gestión-de-versiones-de-java)
    - [Instalación de SDKMAN](#instalación-de-sdkman)
    - [Comandos esenciales de SDKMAN](#comandos-esenciales-de-sdkman)
    - [El archivo .sdkmanrc](#el-archivo-sdkmanrc)
  - [Git - Control de versiones](#git---control-de-versiones)
    - [Conceptos fundamentales](#conceptos-fundamentales)
    - [Comandos Git esenciales](#comandos-git-esenciales)
    - [Archivo .gitignore](#archivo-gitignore)
    - [Convenciones de mensajes de commit](#convenciones-de-mensajes-de-commit)
    - [Flujo de trabajo con ramas](#flujo-de-trabajo-con-ramas)
  - [Otras herramientas del ecosistema](#otras-herramientas-del-ecosistema)

## IDE - Entorno de Desarrollo Integrado

Un IDE no es un lujo, es una necesidad en Java. A diferencia de lenguajes como Python donde podés ser productivo con un editor de texto simple, Java es un lenguaje verboso con un sistema de tipos complejos. Un buen IDE te da navegación de código, detección de errores en tiempo real, refactoring automático y debugging integrado.

### IntelliJ IDEA - El estándar de la industria

IntelliJ IDEA de JetBrains es el IDE más usado en el ecosistema Java profesional hoy en día. Existen en dos ediciones.

**Community Edition**: Es gratuita y open source. Soporta Java, Kotlin, Groovy y Maven/Grandle. Para el 80% del desarrollo backend es suficiente.

**Ultimate Edition**: Es pago. Agrega soporte para frameworks como Spring, base de datos integradas, herramientas de profiling y soporte para desarrollo web con JavaScript/TypeScript. En el mundo empresarial es lo más común porque las empresas pagan las licencias.

#### Intalación de IntelliJ IDEA

La forma más limpia en cualquier sistema operativo es usar JetBrains Toolbox. Es una aplicación que gestiona todos los IDEs de JetBrains, te permite instalar, actualizar y mantener múltiples versiones de IntelliJ sin complicaciones. Lo descargarás desde [JetBrains Toolbox](https://www.jetbrains.com/toolbox-app/).

En Linux también podés instalarlo vía Snap:

```bash
sudo snap install intellij-idea-community --classic
```

#### Configuraciones esenciales al arrancar IntelliJ

Lo primero que hacés cuando abrís IntelliJ por primera vez es configurar el SDK del proyecto. Vas a `File -> Project Structure -> SDKs` y apuntarás al directorio de tu JDK instalado. IntelliJ generalmente lo detecta automáticamente si JAVA_HOME está bien configurado.

El encoding del proyecto debe ser UTF-8 siempre. Lo configurás en `File -> Settings -> Editor -> File Encodings` y asegurate de que tanto Global como Project Encoding estén en UTF-8.

Los atajos de teclado que tenés que aprender desde el rpimer día son los siguientes:

- `Shift + Shift`: Abre la búsqueda universal, buscás cualquier archivo, clase, acción o configuración.
- `Ctrl + N`: Busca clases por nombre.
- `Ctrl + Shift + F`: Busca texto en todo el proyecto.
- `Alt + Enter`: Muestra acciones rápidas para corregir errores o mejorar el código.
- `Ctrl + Alt + L`: Formatea el código según las reglas de estilo configuradas.
- `Shift + F10`: Ejecuta la aplicación o tests.
- `Shift + F9`: Inicia el modo debug.

### Eclipse - La alternativa histórica

Eclipse fue el IDE dominante durante más de una década antes de que IntelliJ tomara ese lugar. Hoy en día sigue siendo muy usado en empresas grandes que llevan muchos años con el mismo stack y no migraron.

Es gratuito y open source. Su mayor debilidad comparado con IntelliJ es la experiencia de usuario: es más lento, la interfaz es menos intuitiva y el sistema de plugins puede ser complejo de gestionar. Si entrás a un proyecto que usa Eclipse, lo usás. Si tenés libertad de elección, usás IntelliJ.

### VS Code - El caso especial

VS Code es un editor de código, no un IDE completo. Para java necesitas instalar la extensión **Extension Pack for Java** de Microsoft, que básicamente embebe funcionalidad de Eclipse Language Server.

Para proyectos Java simples o microservicios pequeños funciona bien. Para proyectos empresariales grandes con mucha navegación de código, herencia compleja y refactoring frecuente, IntelliJ le gana ampliamente.

VS Code tiene sentido cuando trabajás en un proyecto poliglota donde también escribís TypeScript, Python o Go, y querés tener todo en un solo editor.

## SDKMAN - Gestión de versiones de Java

SDKMAN es una herramienta de línea de comandos para gestionar múltiples versiones de Java y otras herramientas relacionadas. Es especialmente útil si trabajás en proyectos que requieren diferentes versiones de Java o si querés probar nuevas versiones sin afectar tu entorno global.

**¿Por qué necesitás un gestor de versiones?**

En el mundo real vas a trabajar en múltiples proyectos simultáneamente. Un proyecto legacy puede estar en Java 11, tu proyecto principal en Java 17 y un proyecto nuevo en Java 21. Sin un gestor de versiones, cambiar entre ellos implica modificar variables de entorno manualmente cada vez. Con SDKMAN, es un comando.

SDKMAN es el equivalente en Java a lo que `nvm` para Node.js o `pyenv` para Python. Te permite instalar, listar y cambiar entre versiones de Java con comandos simples.

### Instalación de SDKMAN

```bash
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

Esto funciona en Linux y macOS. En Windows necesitás WSL (Windows Subsystem for Linux) o Git Bash para usarlo.

### Comandos esenciales de SDKMAN

Para listar todas las versiones disponibles de Java:

```bash
sdk list java
```

La salida te muestra todas las distribuciones disponibles con su identificador. Las columnas importantes son el vendor (Tem para Temurin, amzn para Corretto, etc.), la versión y el identificador que usás para instalar.

Para instalar una versión específica:

```bash
sdk install java 17.0.2-tem
```

Para cambiar la versión activa en la sesiónm actual de terminal:

```bash
sdk use java 17.0.2-tem
```

Este cambio es temporal, solo dura la sesión actual de terminal.

Para cambiar la versión por defecto de forma permanente:

```bash
sdk default java 17.0.2-tem
```

Para ver qué versiones tenés instaladas

```bash
sdk list java | grep installed
```

Para ver qué versión está activa actualmente:

```bash
sdk current java
```

**SDKMAN no es solo para Java**


Esto es algo que muchos no saben. SDKMAN gestiona todo el ecosistema JVM. Podés instalar Maven, Gradle, Kotlin, Scala, Spring Boot CLI y muchas otras herramientas con el mismo comando `sdk install`.

Por ejemplo, para instalar Maven:

```bash
sdk install maven
```

Esto hace que SDKMAN sea la única herramienta que necesitás para gestionar tu entorno JVM completo.

### El archivo .sdkmanrc

Este archivo es muy importante para trabajar en equipo. Podés crear un archivo `.sdkmanrc` en la raíz de tu proyecto con el siguiente contenido:

```
java=17.0.2-tem
maven=3.8.4
```

Cuando cualquier desarrollador del equipo entra al directorio del proyecto y ejecuta `sdk env`, SDKMAN automáticamente cambia a las versiones de Java y Maven especificadas en el archivo. Esto asegura que todos estén usando el mismo entorno sin necesidad de configurar nada manualmente.
El archivo `.sdkmanrc` se puede versionar en git, lo que garantiza consistencia en el entorno de desarrollo para todo el equipo.

También podés configurar SDKMAN para que haga esto automáticamente sin necesidad de ejecutar `sdk env` cada vez, agregando `sdkman_auto_env=true` al archivo `~/.sdkman/etc/config`. Con esto, cada vez que entres a un directorio con un `.sdkmanrc`, SDKMAN cambiará automáticamente a las versiones especificadas. Esto es especialmente útil para evitar errores de versión al cambiar entre proyectos.

## Git - Control de versiones

Git no es específico de Java, pero es absolutamente imprescindible en cualquier proyecto de software profesional. Acá vemos lo que necesitás saber en el contexto de un proyecto Java.

### Conceptos fundamentales

- **Repositorio**: Es el directorio donde Git trackea los cambios de tu proyecto. Internamente es una carpeta `.git` en la raíz del proyecto que contiene toda la historia.

- **Working directory**: Es el estado actual de tus archivos en disco, lo que ves en tu explorador de archivos.

- **Staging area**: También llamado index, es una zona intermedia donde preparás los cambios que van a entrar en el próximo commit. Este concepto es el que más confunde a quienes vienen de otros sistemas de control de versiones como SVN.

- **Commit**: Es una fotografía del estado del proyecto en un momento dado. Cada commit tiene un hash único, un autor, una fecha y un mensaje descriptivo.

- **Brach**: Es una línea de desarrollo independiente. La rama principal suele llamarse `main` (antes se llamaba `master`), y las ramas de desarrollo se crean a partir de ella para trabajar en nuevas funcionalidades o arreglos sin afectar el código estable.

### Comandos Git esenciales

Inicializar un repositorio nuevo:

```bash
git init
```

Clonar un repositorio existente:

```bash
git clone https://github.com/usuario/proyecto.git
```

Ver el estado actual de los archivos:

```bash
git status
```

Agregar archivos al staging area:

```bash
git add src/main/java/com/miempresa/MiClase.java
git add .  # Agrega todos los cambios
```

El punto en `git add .` es un atajo para agregar todos los archivos modificados, nuevos o eliminados al staging area. Es muy útil para no tener que escribir cada archivo individualmente, pero tené cuidado de revisar qué cambios estás agregando antes de hacer el commit.

Hacer un commit:

```bash
git commit -m "Agrega nueva funcionalidad X"
```

Ver el historial de commits:

```bash
git log
git log --oneline # Muestra un resumen de cada commit en una línea
```

Subir cambios al repositorio remoto:

```bash
git push origin main
```

Traer cambios del repositorio remoto:

```bash
git pull origin main
```

Crear una rama nueva y moverse a ella:

```bash
git checkout -b feature/nueva-funcionalidad
```

Fusionar una rama en la rama actual:

```bash
git merge feature/nueva-funcionalidad
```

### Archivo .gitignore

El archivo le dice a Git qué archivos y directorios debe ignorar. En un proyecto Java hay cosas que nunca deben subirse al repositorio.

Un `.gitignore` básico para un proyecto Java se ve así:

```.gitignore
# Archivos de compilación

*.class
*.jar
*.war
*.ear

# Directorios de salida

target/
build/
out/

# Archivos de IntelliJ IDEA

.idea/
*.iml
*.iws

# Archivos de Eclipse

.project
.classpath
.settings/

# Archivos de VS Code

.vscode/

# Logs

*.log

# Archivos del sistema operativo

.DS_Store
Thumbs.db
```

La regla general es que todo lo que se puede regenerar automáticamente no se versiona. Los `.class` se regeneran compilando. La carpeta `target/` la regenera Maven. La carpeta `.idea/` la regenera IntelliJ. Los archivos de configuración específicos de cada desarrollador no deben compartirse.

Lo que sí se versiona es el código fuente, los archivos de configuración del proyecto (`pom.xml`, `build.gradle`), los archivos de recursos (`src/main/resources`) y cualquier otro archivo que sea parte del proyecto en sí.

### Convenciones de mensajes de commit

Los mensajes de commit son comunicación con tu equipo futuro, incluyendo vos mismo dentro de seis meses. Un buen mensaje explica el por qué, no el qué (el qué lo ves en el diff).

La convención más adoptada en la industria hoy se llama Conventional Commits. Tiene un formato específico:

```
tipo(alcance): descripción corta en imperativo

Cuerpo opcional explicando el por qué del cambio.
```

Los tipos más comunes son `feat` para nuevas funcionalidad, `fix` para correción de bugs, `refactor` para cambios de código que no agregan funcionalidad ni corrigen bugs, `docs` para documentación, `test` para agregar o modificar test y `chore` para tareas de mantenimiento.

Ejemplos de buenos mensajes:

```
feat(auth): agrega endpoint de login con JWT
fix(cart): corrige cálculo de total con descuentos
refactor(order): simplifica lógica de validación de stock
```

### Flujo de trabajo con ramas

En equipos profesionales no se trabaja directamente sobre `main`. El flujo básico es el siguiente.

Partís de `main` actualizado, creás una rama para tu tarea, desarrollás y commiteás en esa rama, luego abrís un **Pull Request** (en GitHub) o **Merge Request** (en GitLab) para que un compañaro revise tu código, y recién después de la revisión se fusiona a `main`.

Este flujo garantiza que `main` siempre tiene código revisado y funcional.

## Otras herramientas del ecosistema

**Maven y Gradle**

Son herramientas de **build y gestión de dependencias**. En lugar de descargar JARs de librerías manualmente y agregarlos al classpath, declarás las dependencias en un archivo de configuración (`pom.xml`) y la herramienta las descarga y gestiona automáticamente.

Maven usa un archivo `pom.xml` con una estructura XML, mientras que Gradle usa un archivo `build.gradle` con una sintaxis basada en Groovy o Kotlin. Ambos son ampliamente usados, aunque Gradle es más popular en proyectos nuevos por su flexibilidad y mejor rendimiento.

**Postman**

Para desarrollo de APIs REST, Postman es la herramienta estándar para probar endpoints manualmente. Te permite enviar request HTTP con diferentes métodos, headers y bodies, y ver las respuestas de forma ordenada.

**Docker**

En el mundo moderno, las aplicaciones Java se distribuyen como contenedores Docker. No es necesario que lo domines al principio, pero es importante que sepas que existe y que forma parte del flujo de trabajo de cualquier equipo moderno.





