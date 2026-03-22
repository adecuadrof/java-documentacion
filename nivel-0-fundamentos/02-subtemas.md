# Subtemas

## Índice

- [Subtemas](#subtemas)
  - [Índice](#índice)
  - [Instalación y uso de JDK 17/21](#instalación-y-uso-de-jdk-1721)
    - [Distribuciones del JDK](#distribuciones-del-jdk)
    - [Instalación](#instalación)
    - [Configuración de variables de entorno](#configuración-de-variables-de-entorno)
  - [Compilación manual (`javac`, `java`)](#compilación-manual-javac-java)
  - [Estructura de proyecto básica](#estructura-de-proyecto-básica)
  - [Estructura de proyecto con herramientas de build](#estructura-de-proyecto-con-herramientas-de-build)


## Instalación y uso de JDK 17/21

Antes de instalar, tenés que entender por qué importa la versión.

Java tiene un ciclo de releases cada 6 meses, pero no todas las versiones son iguales. Existen versiones LTS (Long Term Support), que reciben soporte y parches de seguridad por varios años, y versiones de corto plazo que solo se mantienen hasta el siguiente release.

**JDK 17** es LTS, lanzado en septiembre de 2021. Durante años fue el estándar de la industria y todavía hoy encontrás la mayoría de proyectos empresariales corriendo sobre esta versión.

**JDK 21** es LTS, lanzado en septiembre de 2023. Es la versión LTS más reciente y la recomendada para proyectos nuevos. Introduce mejoras importantes como Virtual Threads (Project Loom), Record Patterns y mejoras al switch expression.

**La regla práctica**: si entrás a un proyecto existente, usás la versión que usa el proyecto. Si arrancás algo nuevo, usás JDK 21.

### Distribuciones del JDK

Acá viene algo que no te explican al principio y genera confusión: Java es una especificación abierta, por lo tanto existen múltiples distribuciones del JDK. No hay una sola.

**Oracle JDK** es la distribución oficial de Oracle. Requiere licencia para uso comercial en producción a partir de Java 17.

**Eclipse Temurin (antes AdoptOpenJDK)** es la distribución open source más usada en la industria. Es gratuita, tiene soporte LTS y es la que recomiendo para la mayoría de los casos.

**Amazon Corretto** es la distribución de AWS, también gratuita y open source. Es la que usás cuando deployás en infraestructura de Amazon.

**GraalVM** es una distribución especial que permite compilar Java a código nativo (ahead-of-time compilation), eliminando la necesidad de JVM en runtime. Se usa en contextos específicos de performance.

### Instalación

**En Linux (Ubuntu/Debian)**

El gestor de versiones recomendado en Linux es **SDKMAN**. Te permite instalar y cambiar entre versiones de Java con un solo comando.

Primero instalás SDKMAN:

```bash
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

Luego instalás el JDK:

```bash
sdk install java 21.0.3-term
```

El sufijo `-term` indica Temurin. Podés listar todas las versiones disponibles con `sdk list java`.

**En macOS**

La opción más limpia es usar **Homebrew**:

```bash
brew install --cask temurin@21
```

También podés usar SDKMAN en macOS exactamente igual que en Linux.

**En Windows**

Descargás el instalador MSI directamente desde `adoptium.net`, seleccionás JDK 21, Temurin, y Windows x64. El instalador te guía paso a paso y configura las variables de entorno automáticamente si marcás esa opción durante la instalación.

### Configuración de variables de entorno

Este paso es crítico. Sin las variables bien configuradas, los comandos `java` y `javac` no van a funcionar desde la terminal.

**JAVA_HOME** es una variable de entorno que apunta al directorio raíz de tu instalación del JDK. Muchas herramientas del ecosistema Java (Maven, Gradle, servidores de aplicaciones) dependen de esta variable para encontrar el JDK.

**PATH** es la variable que le dice al sistema operativo en qué directorios buscar ejecutables cuando escribís un comando en la terminal. Necesitás agregar el directorio `bin` de tu JDK al PATH.

En Linux/macOS, agregás esto a tu archivo `~/.bashrc` o `~/.zshrc`:

```bash
export JAVA_HOME=$HOME/.sdkman/candidates/java/current
export PATH=$JAVA_HOME/bin:$PATH
```

Si usaste SDKMAN, él maneja esto automáticamente. Si instalaste manualmente, necesitás hacerlo vos.

Para verificar que todo quedó bien configurado:

```bash
java -version
javac -version
echo $JAVA_HOME
```
Los tres comandos tienen que responder sin errores. Si `javac` no se encuentra, el PATH está mal configurado.

## Compilación manual (`javac`, `java`)

Antes de usar cualquier IDE o herramienta de build, tenés que entender cómo funciona la compilación a mano. Esto te da claridad sobre lo que las herramientas hacen pro vos detrás de escena.

**El flujo básico**

Supongamos que tenés este archivo `Hola.java`:

```java

public class Hola {
  
  public static void main(String[] args){
    System.out.println("Hola, mundo");
  }
}
```

Primero compilás:

```bash
javac Hola.java
```

Este comando invoca el compilador Java. Si no hay errores de sintaxis ni de tipos, genera un archivo `Hola.class` en el mismo directorio. Este archivo contiene el bytecode.

Luego ejecutás:

```bash
java Hola
```

Este comando invoca la JVM y le pide que ejecute la clase `Hola`. Importante no escribís `java Hola.class`, escribís solo el nombre de la clase sin extensión.

**Regla fundamental del nombre del archivo**

En Java existe una regla estricta: **el nombre del archivo** `.java` **debe coincidir exactamente con el nombre de la clase pública que contiene**, incluyendo mayúsculas y minúsculas. Si tu clase se llama `MiPrograma`, el archivo debe llamarse `MiPrograma.java`. Violar esta regla genera error de compilación.

**Compilar múltiples archivos**

Cuando tu proyecto tiene más de un archivo.

```bash
javac Archivo1.java Archivo2.java Archivo3.java
```

O para compilar todos los `.java` del directorio actual:

```bash
javac *.java
```

**El classpath**

Cuando tus clases están distribuidas en varios directorios, necesitás decirle a la JVM dónde buscarlas usando el flag `-cp` (classpath):

```bash
java -cp ruta/a/clases MiClase
```
El classpath es una lista de directorios y archivos JAR separados por `:` en Linux/macOS y por `;` en Windows.

**Especificar directorio de salida para los .class**

Por defecto, `javac` pone los `.class` en el mismo lugar que los `.java`. Podés especificar otro directorio con `-d`:

```bash
javac -d out/ src/MiClase.java
```

Esto compila `MiClase.java` y pone el `.class` resultante dentro de la carpeta `out/`.

## Estructura de proyecto básica

Una estructura bien organizada desde el principio es la diferencia entre un proyecto mantenible y un proyecto caótico. Java tiene convenciones muy establecidas que toda la industria sigue.

**Estructura mínima de un proyecto Java**

```txt
mi-proyecto/
│
├── src/
│   └── com/
│       └── empresa/
│           └── Main.java
│
├── out/
│
└── README.md
```

**src/** contiene todo el código fuente `.java`. Nunca mezcles código fuente con los `.class` compilados.

**out/** (o `bin/` o `target/` según la convención de la herramienta) es donde van los archivos `.class` compilados. Esta carpeta no se versiona en git, se agrega al `.gitignore`.

**Paquetes y estructura de directorios**

En Java, los **paquetes** son la forma de organizar y namespacing las clases. Un paquete se declara al inicio del archivo:

```java
package com.empresa.modulo;
```

La convención universal es usar el dominio de tu empresa/organización invertido como raíz del paquete. Esto garantiza unicidad global.

Lo crítico es que **la estructura de dirección debe reflejar exactamente la estructura de paquetes**. Si tu clase declara `package com.empresa.modulo`, entonces el archivo debe estar en `src/com/empresa/modulo/NombreClase.java`. El compilador y la JVM dependen de esta correspondencia para encontrar las clases.

**Compilar un proyecto con estructura de paquetes**

Con la estructura de directorios correcta:

```bash
javac -d out/ src/com/empresa/Main.java
```

Para ejecutarlo, especificás el nombre completamente calificado de la clase (fully qualified name), que incluye el paquete:

```bash
java -cp out/ com.empresa.Main
```

## Estructura de proyecto con herramientas de build

Cuando el siguiente paso incorporas Maven o Gradle, la estructura estándar cambia levemente y se vuelve más completa:

```txt
mi-proyecto/
│
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/
│   │           └── empresa/
│   │               └── Main.java
│   └── test/
│       └── java/
│           └── com/
│               └── empresa/
│                   └── MainTest.java
│
├── target/          ← generado por Maven, va en .gitignore
├── pom.xml          ← archivo de configuración de Maven
└── README.md
```

Esta separación entre `main` y `test` es una convención que existe por una razón clara: el código de tests no debe llegar al artefacto final que deployás en producción.