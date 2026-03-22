# Conceptos Clave

## Índice

- [Conceptos Clave](#conceptos-clave)
  - [Índice](#índice)
  - [JVM (Java Virtual Machine)](#jvm-java-virtual-machine)
    - [Bytecode](#bytecode)
    - [JIT Compiler (Just-In-Time Compiler)](#jit-compiler-just-in-time-compiler)
  - [JDK vs JRE](#jdk-vs-jre)
  - [Tipado estático vs dinámico](#tipado-estático-vs-dinámico)
  - [Paradigma OOP](#paradigma-oop)
  - [CLI básica](#cli-básica)

## JVM (Java Virtual Machine)

La JVM es el corazón de Java. Es una **máquina virtual** que actúa como una capa de abstracción entre tu código y el sistema operativo.

El principio fundamental de Java es **"Write Once, Run Anywhere"**. Esto significa que vos escribís código una sola vez y se puede ejecutarse en cualquier sistema operativo (Windows, Linux, macOS) sin modificaciones, siempre que ese sistema tenga una JVM instalada.

**¿Cómo funciona el flujo?**

Cuando vos escribís código Java, pasa por dos etapas antes de ejecutarse:

1. Tu archivo `.java` es compilado por el compilador `javac` y se genera un archivo `.class`.

2. Ese archivo `.class` contiene **Bytecode**, que es lo que la JVM lee y ejecuta.


### Bytecode

El bytecode **no es código máquina** (el lenguaje binario que entiende tu CPU directamente) ni tampoco es el código fuente que vos escribís. Es un **lenguaje intermedio**.

Pensalo así: es un idioma que ningun CPU del mundo habla de forma nativa, pero que la JVM entiende perfectamente sin importar en qué sistema operativo esté corriendo.

Esto es lo que hace posible la portabilidad de Java. Tu `.class` con bytecode es el mismo en todas las plataformas; la JVM de cada sistema operativo se encarga de la traducción final.

### JIT Compiler (Just-In-Time Compiler)

La JVM no interpreta el bytecode línea por línea de forma nativa. Usa el **JIT Compiler**.

El JIT funciona así:

- Al inicio, la JVM **interpreta** el bytecode (más lento).
- A medida que detecta qué partes del código se ejecutan frecuentemente (hot spots), las **compila a código máquina nativo** en tiempo de ejecución.
- Esas partes compiladas se cachean y se ejecutan directamente en la CPU (mucho más rápido).

Esto hace que Java, a pésar de usar una VM, tenga un rendimiento muy cercano a lenguajes compilados nativamente como C++, especialmente en procesos de larga duración.

## JDK vs JRE

Esta confusión es muy común al arrancar.

**JRE - Java Runtime Environment** Es lo que necesitás para **ejecutar** aplicaciones **Java**. Contiene la JVM y las librerías estándar. Si sos un usuario final que solo quiere correr un programa Java, con el JRE alcanza.

**JDK - Java Development Kit** Es lo que necesitás para **desarrollar** aplicaciones Java. Contiene todo lo del JRE, más las herramientas de desarrollo: el compilador `javac`, el debugger, `javadoc`, y otras utilidades.

La regla es simple: **como desarrolador, siempre instalas el JDK**.

## Tipado estático vs dinámico

Java usa **tipado estático**. Esto significa que el tipo de cada variable se define en tiempo de compilación y no cambia.

En Java hacés esto:

```java
int edad = 25;

String nombre = "Ana";
```

No podés asignarle un String a una variable declarada como int. El compilador lo detecta antes de que el programa corra.

**Tipado dinámico** (como en Python o JavaScript) permite que una variable cambie de tipo en tiempo de ejecución.

```python
x = 10
x = "ahora soy un string" # Válido
```

**¿Qué implica el tipado estático en Java?**

- Los errores de tipado se detectan en **compilación**, no en producción.
- El código es más **predecible y seguro** en sistemas grandes.
- El IDE te puede dar mejor autocompletado y detección de errores.
- Requiere más verbosidad al escribir código.

## Paradigma OOP

Java es un lenguaje orientado a objetos de forma casi pura. Todo en Java vive dentro de una clase.

Los cuatro pilares que tenés que conocer:

**Encapsulamiento**: Consiste en ocultar el estado interno de un objeto y exponer solo lo necesario. Se logra con modificaciones de acceso (`private`, `public`, `protected`) y métodos getters/setters.

**Herencia**: Una clase puede extender otra, heredando sus atributos y métodos. Esto evita duplicación de código. En Java se usa la palabra clave `extends`.

**Polimorfismo**: Un objeto puede tomar múltiples formas. Una referencia del tipo padre puede apuntar a un objeto hijo, y el método que se ejecuta se resuelve en tiempo de ejecución. Esto permite escribir código más genérico y extensible.

**Abstracción**: Consiste en modelar solo las características relevantes de un concepto del mundo real, ignorando los detalles innecesarios. Se implementa con clases abstractas e interfaces.

## CLI básica

Los comandos que usás en el día a día desde la terminal:

**Compilar un archivo Java**:

```bash
javac MiClase.java
```

Esto genera el archivo `MiClase.class` con el bytecode.

**Ejecutar el programa**:

```bash
java MiClase
```

Nótese que no se pone la extensión `.class`, solo el nombre de la clase.

**Ver la versión instalada**:

```bash
java -version
javac -version
```

**Compilar múltiples archivos a la vez**:

```bash
javac *.java
```

**Especificar el classpath (ruta donde buscar clases)**:

```bash
java -cp . MiClase
```

El `.` indica que busque en el directorio actual.