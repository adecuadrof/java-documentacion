# Conceptos Básicos en Java

## Índice

- (Conceptos Básicos en Java)[#conceptos-básicos-en-java]
  - (Índice)[#índice]
  - (Estructura básica de un programa Java)[#estructura-básica-de-un-programa-java]
  - (Reglas de sintaxis fundamantales)[#reglas-de-sintaxis-fundamantales]
  - (Tipos de datos primitivos)[#tipos-de-datos-primitivos]
  - (Declaración y asignación de variables)[#declaración-y-asignación-de-variables]
  - (Convenciones de nomenclatura)[#convenciones-de-nomenclatura]
  - (Operadores básicos)[#operadores-básicos]
  - (Estructura de control)[#estructura-de-control]
  - (Clases Wrapper)[#clases-wrapper]
  - (OOP en profundidad)[#oop-en-profundidad]
    - (Encapsulación)[#encapsulación]
    - (Herencia)[#herencia]
    - (Polimorfismo)[#polimorfismo]
    - (Abstracción)[#abstracción]
  - (Manejo de memoria (stack vs heap))[#manejo-de-memoria-stack-vs-heap]
  - (Garbage Collection (conceptos básicos))[#garbage-collection-conceptos-básicos]

## Estructura básica de un programa Java

Todo programa Java vive dentro de una **clase**, y la ejecución siempre empieza por el método `main`. Esta es la estructura mínima:

```java
public class HolaMundo {

  public static void main(String[] args){
    System.out.println("¡Hola, Mundo!");
  }
}
```

Desglosando cada parte:

- `public class HolaMundo`: Define una clase pública llamada `HolaMundo`. El nombre del archivo debe coincidir exactamente: `HolaMundo.java`.

- `public static void main(String[] args)`: Es el punto de entrada del programa. La JVM lo busca para saber por dónde empezar.

- `System.out.println("¡Hola, Mundo!");`: Imprime el texto "¡Hola, Mundo!" en la consola.

## Reglas de sintaxis fundamantales

Estas son las reglas que Java aplica de forma estrica:

1. Cada sentencia termina con punto y coma `;`.
2. Java es **case-sensitive**, lo que significa que distingue entre mayúsculas y minúsculas. Ejemplo: `miVariable` y `mivariable` son diferentes.
3. Los bloques de código se delimitan con llaves `{ }`.
4. Los comentarios se escriben con `//` para comentarios de una sola línea y `/* ... */` para comentarios de varias líneas.
5. Los nombres de clases deben comenzar con mayúscula, mientras que los nombres de variables y métodos deben comenzar con minúscula (convención de nomenclatura camelCase).

## Tipos de datos primitivos

Java es un lenguaje **fuertemente tipado**, lo que significa que toda variable debe tener un tipo declarado. Los tipos primitivos son los más básicos:

- `byte`: 8 bits, rango de -128 a 127. Ejemplo de valor: `100`.
- `short`: 16 bits, rango de -32,768 a 32,767. Ejemplo de valor: `20000`.
- `int`: 32 bits, rango de -2,147,483,648 a 2,147,483,647. Ejemplo de valor: `100000`.
- `long`: 64 bits, rango de -9,223,372,036,854,775,808 a 9,223,372,036,854,775,807. Ejemplo de valor: `10000000000L`.
- `float`: 32 bits, número de punto flotante de precisión simple. Ejemplo de valor: `3.14f`.
- `double`: 64 bits, número de punto flotante de precisión doble. Ejemplo de valor: `3.141592653589793`.
- `char`: 16 bits, representa un solo carácter Unicode. Ejemplo de valor: `'A'`.
- `boolean`: 1 bit, representa un valor de verdad (`true` o `false`). Ejemplo de valor: `true`.

_Nota importante_:Los literales `long` llevan la letra `L` al final para diferenciarlos de los `int`, y los literales `float` llevan la letra `f` para diferenciarlos de los `double`.

## Declaración y asignación de variables

La sintaxis es: `tipo nombreVariable = valor;`

Ejemplos:

```java
int edad = 30;
double precio = 19.99;
char inicial = 'J';
boolean esEstudiante = true;
```

También podés declarar sin asignar, y asignar después:

```java
int numero; // Declaración sin asignación
numero = 42; // Asignación posterior
```

## Convenciones de nomenclatura

Java tiene convenciones ampliamente adoptadas que todo equipo profesional sigue:

- **Variables y métodos**: camelCase -> `miVariable`, `calcularSuma()`.
- **Clases**: PascalCase -> `MiClase`, `Calculadora`.
- **Constantes**: UPPER_SNAKE_CASE -> `PI`, `MAX_VALUE`.
- **Paquetes**: todo en minúsculas -> `com.miempresa.miproyecto`.

## Operadores básicos

Operadores aritmeticos: `+`, `-`, `*`, `/`, `%`
Operadores de comparación: `==`, `!=`, `<`, `>`, `<=`, `>=`
Operadores lógicos: `&&` (AND), `||` (OR), `!` (NOT)
Operadores de asignación: `=`, `+=`, `-=`, `*=`, `/=`, `%=`
Incremento y decremento: `++`, `--`

## Estructura de control

Condicional if-else:

```java
if (edad >= 18) {
  System.out.println("Eres mayor de edad.");
} else {
  System.out.println("Eres menor de edad.");
}
```

Switch-case:

```java
switch (dia) {
  case 1:
    System.out.println("Lunes");
    break;
  case 2:
    System.out.println("Martes");
    break;
  default:
    System.out.println("Día no válido");
}
```

Bucle for:

```java
for (int i = 0; i < 10; i++) {
  System.out.println(i);
}
```

Bucle while:

```java
int i = 0;
while (i < 10) {
  System.out.println(i);
  i++;
}
```

Bucle do-while:

```java
int i = 0;
do {
  System.out.println(i);
  i++;
} while (i < 10);
```

## Clases Wrapper

Java tiene dos categorías de tipo de datos: los **primitivos** y los **objetos**. El problema es que hay contextos en Java donde **no se pueden usar primitivos**, solo objetos. Por ejemplo, las colecciones como `ArrayList` solo se trabajan con objetos.

Las **clases Wrapper** son clases que envuelven un tipo primitivo dentro de un objeto, dándole capacidad adicionales: métodos, posibilidad de ser `null`, compatibilidad con colecciones, y más.

Cada primitivo tiene su clase Wrapper correspondiente:

| Tipo Primitivo   | Clase Wrapper   |
| ---------------- | --------------- |
| `byte`           | `Byte`          |
| `short`          | `Short`         |
| `int`            | `Integer`       |
| `long`           | `Long`          |
| `float`          | `Float`         |
| `double`         | `Double`        |
| `char`           | `Character`     |
| `boolean`        | `Boolean`       |
| ---------------- | --------------- |

A parte de esos primitivos también existe la clase `String`, que aunque no es un tipo primitivo, es tan fundamental que se trata como una categoría aparte.

### Autoboxing y Unboxing

Desde Java 5, la conversión entre primitivos y sus Wrapper es **automática**. Esto se llama:

- **Autoboxing**: Convertir un primitivo a su Wrapper automáticamente.

```java
Integer numero = 10; // Autoboxing: el int 10 se convierte automáticamente en un Integer
```

- **Unboxing**: Convertir un Wrapper a su primitivo automáticamente.

```java
Integer numeroWrapper = new Integer(20);
int numeroPrimitivo = numeroWrapper; // Unboxing: el Integer se convierte automáticamente en un int
```

Esto hace que el código sea más limpio, pero hay que tener cuidado: si el Wrapper es `null` y se intenta unboxear, se lanzará una `NullPointerException`.

### Clase Integer

Es la más usada de los Wrappers numéricos. Algunos métodos y constantes clave:

```java

// Constantes útiles

Integer.MAX_VALUE; // 2,147,483,647
Integer.MIN_VALUE; // -2,147,483,648

// Convertir String a int

int numero = Integer.parseInt("123"); // Devuelve el int 123

// Convertir int a String

String texto = Integer.toString(456); // Devuelve el String "456"

// Convertir a otras bases numéricas

String binario = Integer.toBinaryString(10); // Devuelve "1010"
String octal = Integer.toOctalString(10); // Devuelve "12"
String hexadecimal = Integer.toHexString(10); // Devuelve "a"

// Comparar dos Integer

Integer.compare(5, 10); // Devuelve un valor negativo porque 5 < 10
Integer.compare(10, 5); // Devuelve un valor positivo porque 10 >
```

### Clase Double y Float

Similar a `Integer` pero para números decimales:

```java
// Convertir String a double

double precio = Double.parseDouble("19.99"); // Devuelve el double 19.99

// Convertir double a String

String texto = Double.toString(3.14159); // Devuelve el String "3.14159"

// Constantes especiales

Double.POSITIVE_INFINITY; // Representa infinito positivo
Double.NEGATIVE_INFINITY; // Representa infinito negativo
Double.NaN; // Representa "Not a Number" (resultado de operaciones no definidas)
Double.MAX_VALUE; // 1.7976931348623157E308
Double.MIN_VALUE; // 4.9E-324

// Verificar si un valor es NaN o infinito
Double.isNaN(Double.NaN); // Devuelve true
Double.isInfinite(Double.POSITIVE_INFINITY); // Devuelve true
```

El caso de `NaN` es importante en operaciones matemáticas inválidas, como dividir 0.0 entre 0.0, lo que resulta en `NaN`. Es fundamental manejar estos casos para evitar errores en cálculos.

### Clase Boolean y Character

Envuelve el tipo `boolean` y `char` respectivamente, con métodos para convertir entre tipos y realizar operaciones comunes:

```java
// Convertir String a boolean

boolean resultado = Boolean.parseBoolean("true"); // Devuelve true
boolean resultado2 = Boolean.parseBoolean("false"); // Devuelve false
boolean resultado3 = Boolean.parseBoolean("TRUE"); // Devuelve true (ignora mayúsculas)
boolean resultado4 = Boolean.parseBoolean("yes"); // Devuelve false (solo "true" devuelve true)

// Constantes

Boolean.TRUE; // Devuelve true
Boolean.FALSE; // Devuelve false
```

Un punto importante: `Boolean.parseBoolean()` solo retorna `true` si el String es exactamente "true" (ignorando mayúsculas). Cualquier otro valor, incluso "yes" o "1", devolverá `false`. Esto puede ser una fuente común de errores si no se tiene cuidado al interpretar entradas de texto como booleanos.

```java
char letra = 'A';

Character.isLetter(letra); // Devuelve true
Character.isDigit(letra); // Devuelve false
Character.isWhitespace(' '); // Devuelve true
Character.isUpperCase(letra); // Devuelve true
Character.isLowerCase(letra); // Devuelve false

Character.toUpperCase('a'); // Devuelve 'A'
Character.toLowerCase('Z'); // Devuelve 'z'
```

Estos métodos son especialmente útiles cuando necesitás validar o transformar caracteres dentro de un String.

### Clase String

`String` es técnicamente un caso especial. No es un Wrapper de un primitivo, pero es la clase de texto más importante de Java y merece atención detallada.

**Características fundamentales**

- `String` es **inmutable**: una vez creado, su valor no puede cambiar. Cualquier operación que "modifique" un String en realidad crea un objeto nuevo.

- Se puede crear de dos formas:

```java
String a = "Hola"; // Literal de String, usa el String pool
String b = new String("Hola"); // Usando el constructor, crea un nuevo objeto en el heap
```

La primera forma es la recomendada y la más eficiente porque Java reutiliza los literales desde el String pool, mientras que la segunda forma siempre crea un nuevo objeto, incluso si el contenido es el mismo.

**Comparación de Strings**

Este es uno de los errores más comunes en Java:

```java
String a = "Hola";
String b = "Hola";

System.out.println(a == b); // Devuelve true, porque ambos apuntan al mismo objeto en el String pool
String c = new String("Hola");
System.out.println(a == c); // Devuelve false, porque c es un nuevo objeto en el heap
System.out.println(a.equals(c)); // Devuelve true, porque equals compara el contenido del String
```

Siempre usá `equals()` para comparar el contenido de los Strings, no `==`, a menos que quieras verificar si dos referencias apuntan al mismo objeto (lo cual es raro en la práctica). También existe `equalsIgnoreCase()` para comparar Strings sin importar mayúsculas o minúsculas.

**Métodos más importantes de String**

```java
String texto = " Hola Mundo ";

texto.length(); // Devuelve 12 (incluye espacios)
texto.trim(); // Devuelve "Hola Mundo" (elimina espacios al inicio y al final)
texto.toUpperCase(); // Devuelve " HOLA MUNDO "
texto.toLowerCase(); // Devuelve " hola mundo "
texto.contains("Mundo"); // Devuelve true
texto.startsWith(" Hola"); // Devuelve true
texto.endsWith("Mundo "); // Devuelve true
texto.replace("Mundo", "Java"); // Devuelve " Hola Java "
texto.substring(1, 5); // Devuelve "Hola" (desde índice 1 hasta 4)
texto.indexOf("Mundo"); // Devuelve 6 (índice donde empieza "Mundo")
texto.isEmpty(); // Devuelve false (no es una cadena vacía)
texto.isBlank(); // Devuelve false (no es una cadena vacía ni solo espacios)
texto.charAt(1); // Devuelve 'H' (carácter en el índice 1)
texto.split(" "); // Devuelve un array de Strings: ["", "Hola", "Mundo", ""]
```

**Concatenación eficiente con StringBuilder**

Como `String` es inmutable, hacer muchas concatenaciones con `+` puede ser ineficiente porque crea muchos objetos intermedios. Para concatenaciones en bucles o cuando se hacen muchas operaciones, es mejor usar `StringBuilder`:

```java
StringBuilder sb = new StringBuilder();
sb.append("Hola");
sb.append(" ");
sb.append("Mundo");
String resultado = sb.toString(); // Devuelve "Hola Mundo"
```

Cuando necesitás construir un String dentro de un bucle o con muchas partes, `StringBuilder` es mucho más eficiente que usar `+` repetidamente.

### Métodos valueOf y parse: diferencia clave

Todos los Wrappers tienen estos dos tipos de métodos y es importante distinguirlos:

- `parseXxx(String s)`: Convierte un String a un tipo primitivo. Si el String no es válido, lanza una excepción (`NumberFormatException` para números).
- `valueOf(String s)`: Convierte un String a un objeto Wrapper. Si el String no es válido, también lanza una excepción.

Ejemplo:

```java
int primitivo = Integer.parseInt("123"); // Devuelve el int 123
Integer wrapper = Integer.valueOf("123"); // Devuelve un Integer con valor 123
```

En la práctica, con autoboxin la diferencia es casi transparente, pero es importante entender que `parseXxx` devuelve un primitivo, mientras que `valueOf` devuelve un objeto Wrapper. Esto puede afectar el rendimiento y el comportamiento del código, especialmente en contextos donde se espera un tipo específico.

### ¿Cuándo usar Wrappers y cuándo usar primitivos?

Usá primitivos cuando:

- Estés haciendo operaciones matemáticas o lógicas intensivas, son más eficientes.
- No necesitás que el valor pueda ser `null`.

Usá Wrappers cuando:

- Trabajás con colecciones (como `ArrayList<Integer>`, `HashMap<String, Double>`, etc.).
- Necesitás que el valor pueda ser `null` para representar la ausencia de datos.
- Necesitás usar los métodos adicionales que ofrecen los Wrappers, como conversión de tipos o validación.
- Trabajás con genéricos.

## OOP en profundidad

La Programación Orientada a Objetos (OOP) es un paradigma de programación que se basa en el concepto de "objetos", que pueden contener datos y código para manipular esos datos. Java es un lenguaje orientado a objetos, y entender sus principios fundamentales es clave para escribir código efectivo y mantenible.

Existen cuatro pilares fundamentales de la OOP que todo programador Java debe dominar: `Encapsulación`, `Herencia`, `Polimorfismo` y `Abstracción`. Cada uno de estos conceptos juega un papel crucial en la forma en que diseñamos y estructuramos nuestro código.

### Encapsulación

**Concepto**

Encapsulación es el mecanismo por el cual un objeto protege su estado interno y expone únicamente lo que el mundo exterior necesita saber. La idea central es que los datos de un objeto no deberían ser manipulados directamente desde afuera: el objeto es el único responsable de su estado.

En Java esto se implementa combinando modificadores de acceso (`private`, `protected`, `public`, package-private) con métodos de acceso controlados (getters y setters), pero la encapsulación va mucho más allá de simplemente poner `private` y generar getters automáticos con el IDE. Eso es la forma más superficial y, en muchos casos, incorrecta de aplicarla.

**Modificadores de acceso**

`private` significa que ese atributo o método solo es visible dentro de la misma clase. Nadie de afuera puede tocarlo directamente.

`protected` significa que es visible dentro del mismo paquete y en subclases, aunque estén en otro paquete.

Sin modificador (package-private) significa que es visible solo dentro del mismo paquete.

`public` significa que es visible desde cualquier parte del programa.

La regla general en proyectos reales es: empezar siempre con el modificar más restrictivo posible y abrir visibilidad solo cuando haya una razón para hacerlo.

**Ejemplo realista: Sistema bancario**

Imaginá que estás trabajando en el backend de una aplicación bancaría. Tenés una clase `CuentaBancaria`. El saldo es el dato más sensible: si cualquier parte del código pudiera modificarlo directamente, bastaría un bug en cualquier lugar para corromper el estado financiero de un cliente.

```java
public class CuentaBancaria {

  private final String numeroCuenta;
  private final String titularDni;
  private double saldo;
  private boolean bloqueada;

  public CuentaBancaria(String numeroCuenta, String titularDni, double saldoInicial){
    if(saldoInicial < 0) {
      throw new IllegalArgumentException("El saldo inicial no puede ser negativo");
    }
    this.numeroCuenta = numeroCuenta;
    this.titularDni = titularDni;
    this.saldo = saldoInicial;
    this.bloqueada = false;
  }

  public void depositar(double monto) {
    if (bloqueada) {
      throw new IllegalStateException("La cuenta está bloqueada. No se pueden realizar operaciones.");
    }

    if (monto <= 0) {
      throw new IllegalArgumentException("El monto a depositar debe ser mayor que cero.");
    }

    this.saldo += monto;
  }

  public void extraer(double monto) {
    if (bloqueada) {
      throw new IllegalStateException("La cuenta está bloqueada. No se pueden realizar operaciones.");
    }

    if (monto <= 0) {
      throw new IllegalArgumentException("El monto a extraer debe ser mayor que cero.");
    }

    if (monto > saldo) {
      throw new IllegalArgumentException("Fondos insuficientes para realizar la extracción.");
    }

    this.saldo -= monto;
  }

  public double getSaldo() {
    return saldo;
  }

  public boolean estaBloqueada() {
    return bloqueada;
  }

  // Solo el sistema interno puede bloquear la cuenta, no el cliente ni otras partes del código
  void bloquear() {
    this.bloqueada = true;
  }

```

Observá varias decisiones de diseño importaantes acá:

`saldo` es `private` y no tiene setter. Si hubiera un `setSaldo(double monto)` público, cualquier clase podría escribir `cuenta.setSaldo(999999);` y no habria forma de auditar ni validar esa modificación. En cambio, al forzar el uso de los métodos `depositar` y `extraer`, el objeto tiene control total sobre cómo se modifica su estado, pudiendo validar cada operación, lanzar excepciones si algo no es correcto, y mantener la integridad de los datos.

`numeroCuenta` y `titularDni` son `final` además de `private`. Una vez creada la cuenta, esos datos no cambian. Eso es encapsulación + inmutabilidad trabajando juntas.

El método `bloquear()` es package-private (sin modificador). Esto significa que solo las clases dentro del mismo paquete, típicamente otras clases del módulo de cuentas o un servicio interno, pueden bloquear una cuenta. No es accesible desde capas externas como controladores HTTP.

El constructor valida el estado inicial. La encapsulación no solo protege contra modificaciones incorrectas: también garantiza que el objeto nazca en un estado válido.

**El anti-patrón más común**

En proyectos reales vas a encontrar mucho código así:

```java
public class Producto {
  public String nombre;
  public double precio;
  public int stock;
}
```

Esto es un desastre. Cualquier parte del sistema puede hacer `producto.precio = -50` o `producto.stock = -10` y no hay forma de evitarlo. No hay validación, no hay control, no hay encapsulación. Esto es un anti-patrón que se ve mucho en código junior o sin experiencia, y es la raíz de muchos bugs difíciles de rastrear.

**Encapsulación a nivel de módulo**

En proyectos empresariales con arquitectura en capas (por ejemplo, una API REST con capas de Controller, Service, Repository), la encapsulación también aplica a nivel de qué clases expone cada capa. Las entidades JPA, por ejemplo, no deberían exponerse directamente en los controllers: se encapsula el modelo interno y se expone un DTO (Data Transfer Object) hacia afuera. Eso es encapsulación a nivel arquitectónico.

### Herencia

**Concepto**

Herencia es el mecanismo por el cual una clase puede adquirir atributos y comportamientos de otra clase. La clase que hereda se llama subclase o clase hija. La clase de la que se hereda se llama superclase o clase padre. En Java la herencia se declara con la keyword `extends`.

Lo que la herencia modela es una relación "es un". Un `Perro` es un `Animal`. Un `EmpleadoTiempoCompleto` es un `Empleado`. Si no podés formular esa frase con naturalidad, probablemente la herencia no sea la herramienta correcta y debas considerar composición en su lugar.

Java solo soporta herencia simple: una clase solo puede extender a una sola clase padre. Puede implementar múltiples interfaces.

**La keyword `super`**

Dentro de una subclase, `super` te permite acceder a los miembros de la superclase. Se usa principalmente de dos formas: `super()` para llamar al constructor del padre, y `super.metodo()` para llamar a una implementación del padre cuando la has sobrescrito en la subclase.

**Ejemplo realista: Sistema de gestión de empleados**

Imaginá que trabajás en el módulo de RRHH de un sistema empresarial. Tenés distintos tipos de empleados con reglas de cálculo de salario diferentes.

```java
public abstract class Empleado {
  private final String legajo;
  private final String nombre;
  private final String apellido;
  private final LocalDate fechaIngreso;

  public Empleado(String legajo, String nombre, String apellido, LocalDate fechaIngreso) {
    this.legajo = legajo;
    this.nombre = nombre;
    this.apellido = apellido;
    this.fechaIngreso = fechaIngreso;
  }

  public String getLegajo() { return legajo; }
  public String getNombre() { return nombre; }
  public String getApellido() { return apellido; }
  public LocalDate getFechaIngreso() { return fechaIngreso; }

  public int getAniosAntiguedad() {
    return (int) ChronoUnit.YEARS.between(fechaIngreso, LocalDate.now());
  }

  // Cada tipo de empleado calcula su salario de forma distinta.

  public abstract double calcularSalario();

  public String generarResumen() {
    return String.format("Legajo: %s, | Nombre: %s %s, | Antigüedad: %d años, | Salario: $%.2f",
        legajo, nombre, apellido, getAniosAntiguedad(), calcularSalario());
  }
}
```

```java
public class EmpleadoTiempoCompleto extends Empleado {
  private double salarioBase;
  private double bonoPorAntiguedad; // Porcentaje adicional por año trabajado

  public EmpleadoTiempoCompleto(String legajo, String nombre, String apellido, LocalDate fechaIngreso, double salarioBase, double bonoPorAntiguedad) {
    super(legajo, nombre, apellido, fechaIngreso);
    this.salarioBase = salarioBase;
    this.bonoPorAntiguedad = bonoPorAntiguedad;
  }

  @Override
  public double calcularSalarioMensual() {
    double adicionalAntiguedad = salarioBase * (bonoPorAntiguedad / 100) * getAniosAntiguedad();
    return salarioBase + adicionalAntiguedad;
  }
}

public class EmpleadoPorHoras extends Empleado {
  private double valorHora;
  private int horasTrabajadasEnMes;

  public EmpleadoPorHoras(String legajo, String nombre, String apellido, LocalDate fechaIngreso, double valorHora, int horasTrabajadasEnMes) {
    super(legajo, nombre, apellido, fechaIngreso);
    this.valorHora = valorHora;
    this.horasTrabajadasEnMes = horasTrabajadasEnMes;
  }

  @Override
  public double calcularSalarioMensual() {
    return valorHora * horasTrabajadasEnMes;
  }

  public void registrarHoras(int horas) {
    if (horas < 0) throw new IllegalArgumentException("Las horas registradas no pueden ser negativas");
    this.horasTrabajadasEnMes += horas;
}

public class Gerente extends EmpleadoTiempoCompleto {
  private double bonoGerencial;
  private int cantidadPersonasACargo;

  public Gerente(String legajo, String nombre, String apellido, LocalDate fechaIngreso, double salarioBase, double bonoPorAntiguedad, double bonoGerencial, int cantidadPersonasACargo) {
    super(legajo, nombre, apellido, fechaIngreso, salarioBase, bonoPorAntiguedad);
    this.bonoGerencial = bonoGerencial;
    this.cantidadPersonasACargo = cantidadPersonasACargo;
  }

  @Override
  public double calcularSalarioMensual() {
    double salarioBase = super.calcularSalarioMensual();
    double adicionalEquipo = cantidadPersonasACargo * 500;
    return salarioBase + bonoGerencial + adicionalEquipo;
  }
}
```

Acá tenés una jerarquía de tres niveles: `Empleado` -> `EmpleadoTiempoCompleto` -> `Gerente`. El `Gerente` reutiliza el cálculo de salario del `EmpleadoTiempoCompleto` y le agrega su propio bono gerencial y un adicional por la cantidad de personas a cargo. Esto es herencia en acción: el `Gerente` es un `EmpleadoTiempoCompleto`, que a su vez es un `Empleado`. Cada clase se especializa y agrega su propia lógica, pero también reutiliza lo que ya está definido en las clases padre.

**La keyword `final` en herencia**

Si marcás una clase como `final`, nadie puede extenderla. Si marcás un método como `final`, nadie puede sobrescribirlo. Esto se usa cuando querés garantizar que cierto comportamiento no sea alterado por subclases. En proyectos reales, las clases de utilidades o de configuración crítica suelen ser `final` para evitar que alguien las extienda y rompa su funcionamiento.

```java
public final class CalculadorImpuestos {
  // Nadie puede extender esta clase y alterar la lógica impositiva.
}
```

**Cuándo NO usar herencia**

Este es el punto que distingue a un desarrollador junior de uno senior. La herencia es poderosa pero crea acoplamiento fuerte. Si la clase padre cambia, todas las subclases se ven afectadas. El principio que hay que tener en mentes es "preferí composición sobre herencia" cuando la relación entre clases es "tiene un" en lugar de "es un". Por ejemplo, un `Coche` no es un `Motor`, pero un `Coche` tiene un `Motor`. En ese caso, es mejor usar composición (un atributo de tipo `Motor` dentro de la clase `Coche`) en lugar de herencia.

### Polimorfismo

**Concepto**

Polimorfismo significa "muchas formas". Es la capacidad de un objeto de ser tratado como una instancia de su tipo padre, mientras que en tiempo de ejecución el comportamiento real corresponde al tipo concreto del objeto. Es, en términos simples, lo que permite escribir código que trabaja con abstracciones en lugar de trabajar con tipos concretos.

En Java existe polimorfismo en dos momentos distintos del ciclo de vida del programa.

Polimorfismo en tiempo de compilación, también llamado sobrecarga de métodos u overloading. Es cuando una misma clase tiene varios métodos con el mismo nombre pero distintos parámetros. El compilador decide cuál usar en base a la firma del método.

Polimorfismo en tiempo de ejecución, también llamado sobreescritura de métodos y overriding. Es cuando una subclase redefine un método de su superclase, y en tiempo de ejercución la JVM decide qué implementación ejecutar según el tipo real del objeto. Este es el polimorfismo verdaderamente poderoso en OOP.

**Overloading (sobrecarga)**

```java
public class ServicioNotificaciones {
  public void enviarNotificacion(String mensaje){
    // Envía al canal por defecto
    System.out.println("Enviando notificación: " + mensaje);
  }

  public void enviarNotificacion(String mensaje, String destinatario){
    // Envía a un usuario específico.
    System.out.println("Enviando notificación a " + destinatario + ": " + mensaje);
  }

  public void enviarNotificacion(String mensaje, List<String> destinatarios){
    // Envía a una lista de usuarios.
    destinatarios.forEach(destinatario -> System.out.println("Enviando notificación a " + destinatario + ": " + mensaje));
  }

  public void enviarNotificacion(String mensaje, String destinatario, NivelUrgencia urgencia){
    // Envía a un usuario específico con un nivel de urgencia.
    System.out.println("[" + urgencia + "] Enviando notificación a " + destinatario + ": " + mensaje);
  }
}
```

El compilador sabe qué método llamar mirando los argumentos que pasás. Esto no requiere herencia: es polimorfismo dentro de una misma clase.

**Override (sobrescritura)**

Retomando el ejemplo de empleados, el polimorfismo en tiempo de ejecución es lo que permite esto:

```java
public class SistemaNominas {
  public void procesarNominaDelMes(List<Empleado> empleados) {
    double totalNomina = 0;

    for(Empleado empleado : empleados) {
      double salario = empleado.calcularSalarioMensual(); // Aquí se ejecuta el método correcto según el tipo real del empleado
      totalNomina += salario;
      System.out.println(empleado.generarResumen());
    }

    System.out.printf("Total nómina del mes: $%.2f%n", totalNomina);
  }
}
```

Fijate lo que está pasando acá. El método `procesarNominaDelMes` recibe una lista de `Empleado`. No sabe ni le importa si cada elemento es un `EmpleadoTiempoCompleto`, un `EmpleadoPorHoras` o un `Gerente`. Simplemente llama a `calcularSalarioMensual()` y la JVM, en tiempo de ejecución, invoca la implementación correcta para cada objeto.

Esto significa que si mañana la empresa agrega un nuevo tipo, `EmpleadoContratista`, con su propia lógica de cálculo, el método `procesarNominaDelMes` no necesita cambiar absolumante nada. Eso es el Open/Closed Principle (uno de los principios SOLID) en acción, y el polimorfismo es el mecanismo que lo hace posible.

**Ejemplo con interfaces: polimorfismo en arquitecturas reales**

En proyectos empresariales modernos, el polimorfismo más frecuente no viene de la herencia de clases sino de la implementación de interfaces. Imaginá un sistema de pagos que debe soportar múltiples medios de pago.

```java
public interface ProcesadorDePago {
  ResultadoPago procesar(OrdenDePago orden);
  boolean soportaMoneda(String codigoMoneda);
}
```

```java
public class ProcesadorMercadoPago implements ProcesadorDePago {
  @Override
  public ResultadoPago procesar(OrdenDePago orden){
    // Lógica específica de integración con la API de MercadoPago
    System.out.println("Procesando pago vía MercadoPago: $" + orden.getMonto());
    return new ResultadoPago(true, "MP-" + UUID.randomUUID());
  }

  @Override
  public boolean soportaMoneda(String codigoMoneda){
    return List.of("ARS", "BRL", "MXN", "CLP", "UYU", "USD").contains(codigoMoneda);
  }
}

public class ProcesadorStripe implements ProcesadorDePago {
  @Override
  public ResultadoPago procesar(OrdenDePago orden){
    // Lógica específica de integración con la API de Stripe
    System.out.println("Procesando pago vía Stripe: $" + orden.getMonto());
    return new ResultadoPago(true, "ST-" + UUID.randomUUID());
  }

  @Override
  public boolean soportaMoneda(String codigoMoneda){
    return List.of("USD", "EUR", "GBP", "JPY").contains(codigoMoneda);
  }
}
```

```java
public class ServicioDePago {

  private final List<ProcesadorDePago> procesadores;

  public ServicioDePago(List<ProcesadorDePago> procesadores) {
    this.procesadores = procesadores;
  }

  public ResultadoPago ejecutarPago(OrdenDePago orden){
    return procesadores.stream()
        .filter(p -> p.soportaMoneda(orden.getMoneda()))
        .findFirst()
        .orElseThrow(() -> new IllegalStateException("No hay procesadores disponibles para la moneda " + orden.getMoneda()))
        .procesar(orden);
  }
}
```

`ServicioDePago` trabaja completamente con la abstracción `ProcesadorDePago`. Si el equipo de negocios mañana decide agregar soporte para PayPal, simplemente creás `ProcesadorPayPal` que implemente `ProcesadorDePago`, lo registrás en la lista, y el servicio funciona sin ningún cambio. Este patrón, combinado con frameworks como Spring, es el corazón de cómo se construyen aplicaciones empresariales flexibles y mantenibles.

**El operador `instanceof` y el casting**

A veces necesitás saber el tipo concreto de un objeto. Esto se hace con `instanceof`, aunque su uso excesivo suele ser señal de un diseño que podría mejorarse con mejor uso del polimorfismo.

```java
public void procesarEmpleado(Empleado empleado) {
    if (empleado instanceof Gerente gerente) { // Pattern matching desde Java 16
        System.out.println("Es gerente, personas a cargo: " + gerente.getCantidadPersonasACargo());
    } else if (empleado instanceof EmpleadoPorHoras emp) {
        System.out.println("Trabaja por horas.");
    }
}
```

En Java moderno (16+) podés hacer pattern matching directamente en el `instanceof`, que hace el cast automáticamente a la variable declarada.

### Abstracción

**Concepto**

Abstracción es el proceso de modelar solo los aspectos relevantes de un concepto del mundo real, ocultando los detalles de implementación. Es decir, definir qué hace algo sin especificar cómo lo hace. En Java esto se materializa principalmente con dos mecanismos: clases abstractas e interfaces.

La abstracción y la encapsulación trabajan juntas pero son distintas. La encapsulación oculta el estado interno de un objeto. La abstracción oculta la complejidad de la implementación y expone solo contratos de comportamiento.

**Clases abstractas**

Una clase abstracta es una clase que no puede instanciarse directamente. Puede tener métodos abstractos (sin implementación, que las subclases están obligadas a implementar) y métodos concretos (con implementación compartida por todas las subclases). Se declara con la keyword `abstract`.

Cuándo usar una clase abstracta en lugar de una interfaz: cuando tenés un conjunto de clases que comparten estado (atributos) y comportamiento común, y querés forzar a las subclases a implementar ciertos métodos. La clase abstracta representa un concepto incompleto que solo cobra sentido cuando se especializa.

```java
public abstract class ReporteEmpresarial {
  private final String titulo;
  private final LocalDate fechaGeneracion;
  private final String generadoPor;

  public ReporteEmpresarial(String titulo, String generadoPor){
    this.titulo = titulo;
    this.fechaGeneracion = LocalDate.now();
    this.generadoPor = generadoPor;
  }

  // Template Method Pattern: define el esqueleto del algoritmo
  public final String generar(){
    StringBuilder sb = new StringBuilder();
    sb.append(generarEncabezado());
    sb.append("\n");
    sb.append(generarCuerpo()); // <- cada subclase define esto
    sb.append("\n");
    sb.append(generarPieDePagina());
    return sb.toString();
  }

  private String generarEncabezado() {
    return String.format("=== %s ===\nFecha: %s | Generado por: %s\n",
            titulo, fechaGeneracion, generadoPor);
  }

  private String generarPieDePagina() {
    return "\n--- Fin del reporte ---";
  }

  // Esto es lo que cada tipo de reporte debe definir

  protected abstract String generarCuerpo();

  public String getTitulo() { return titulo; }
  public LocalDate getFechaGeneracion() { return fechaGeneracion; }
}
```

```java
public class ReporteVentasMensuales extends ReporteEmpresarial {
  private final List<Venta> ventas;

  public ReporteVentasMensuales(String generadoPor, List<Venta> ventas) {
    super("Reporte de Ventas Mensuales", generadoPor);
    this.ventas = ventas;
  }

  @Override
  protected String generarCuerpo() {
    double total = ventas.streamm().mapToDouble(Venta::getMonto).sum();
    StringBuilder sb = new StringBuilder();
    sb.append("Detalle de ventas:\n");
    ventas.forEach(v -> sb.append(String.format(" - %s: $%.2f%n", v.getProducto(), v.getMonto())));
    sb.append(String.format("\nTotal del mes: $%.2f", total));
    return sb.toString();
  }
}

public class ReporteAuditoriaSistema extends ReporteEmpresarial {

    private final List<EventoAuditoria> eventos;

    public ReporteAuditoriaSistema(String generadoPor, List<EventoAuditoria> eventos) {
        super("Reporte de Auditoría del Sistema", generadoPor);
        this.eventos = eventos;
    }

    @Override
    protected String generarCuerpo() {
        long errores = eventos.stream().filter(e -> e.getNivel() == NivelEvento.ERROR).count();
        StringBuilder sb = new StringBuilder();
        sb.append(String.format("Total eventos: %d | Errores: %d%n%n", eventos.size(), errores));
        eventos.forEach(e -> sb.append(String.format("[%s] %s - %s%n",
                e.getNivel(), e.getFecha(), e.getDescripcion())));
        return sb.toString();
    }
}
```
Este es el Template Method Pattern: la clase abstracta define el esqueleto del algoritmo (el método `generar()` es `final`, nadie puede romper la estructura del reporte) y delega los pasos variables a las subclases. Es uno de los patrones de diseño más usados en proyectos reales precisamente porque combina herencia y abstracción de forma elegante.

**Interfaces**

Una interfaz define un contrato puro: establece qué métodos debe tener cualquier clase que la implemente, sin decir nada sobre el estado interno ni compartir implementación (salvo los métodos `default` y `static` introducidos en Java 8, que son la excepción).

## Manejo de memoria (stack vs heap)

## Garbage Collection (conceptos básicos)
