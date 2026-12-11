---
title: "96 - Test Unitarios"
description: "Pruebas unitarias en Java con JUnit 5: configuración y uso en VS Code e IntelliJ."
---

Automatiza las pruebas de tus clases con JUnit 5 en VS Code e IntelliJ 🧪

---

## 🧪 ¿Qué son?

Las pruebas unitarias de software son una técnica de testing que se utiliza para **evaluar** individualmente las partes más pequeñas y aisladas de un programa de software, llamadas **unidades**. Estas unidades suelen ser funciones, métodos o clases. El objetivo principal de las pruebas unitarias es asegurarse de que cada unidad funcione correctamente de manera independiente antes de integrarlas en el sistema completo. Esto ayuda a detectar y corregir errores tempranos en el proceso de desarrollo de software, lo que mejora la calidad y la confiabilidad del software en general.

Hasta ahora se han probado a mano los programas que se han hecho. Si algo falla es necesario corregirlo y volver a ejecutar la prueba introduciendo manualmente los datos de nuevo.

Mediante las herramientas específicamente diseñadas para tests unitarios este proceso se automatiza y simplifica.

---

## ⚙️ JUnit

[JUnit](https://junit.org/junit5/) es un framework de Java para realizar este tipo de pruebas.

Veamos cómo funciona.

## 💻 Usando VS Code

Referenciamos a [esta página de la propia documentación de Visual Studio Code](https://code.visualstudio.com/docs/java/java-testing)

### Instalar JUnit para pruebas de Java en Visual Studio Code

![[vscode-junit-portada.png]]

Lo primero que hacemos para instalar JUnit en Visual Studio Code es instalar la extensión de Java Pack. Encuéntrala en: [https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)

![[vscode-extension-java-pack.png]]

El próximo paso es crear un nuevo proyecto, que para realizar las primeras pruebas simplemente debe contener una clase Greet (Saludo):

![[vscode-proyecto-greet.png]]

Después se debe construir la clase de prueba para esta clase Greet, generando otro archivo que se llamará “GreetTest.java”:

![[vscode-clase-greettest.png]]

Se puede ver en la imagen anterior cómo se agregan las pruebas de una manera muy sencilla mediante una anotación y un assert.
En este caso, la prueba va a fallar debido a que el assert tiene un “Hello” que se va a comparar con un “Hi!”, se puede ver el resultado al correr la prueba: pulsando sobre la parte izquierda de VSC el matraz, buscando el archivo y ejecutando desde la barra lateral.

![[vscode-test-fallido.png]]

Efectivamente se puede ver cómo el test no pasa… sin embargo se va a corregir el texto para probarlo nuevamente.

![[vscode-test-correcto.png]]

---

## 🧠 Usando IntelliJ

Se crea un nuevo proyecto:

![[intellij-nuevo-proyecto.png]]

Se debe crear un **directorio** llamado `test` que es donde se va a guardar cada uno de los tests que se van a lanzar.

![[intellij-directorio-test.png]]

Y ahora se indica a IntelliJ que ahí es donde van a residir los tests. Esto se realiza pulsando el botón derecho sobre el mismo y se selecciona la opción `Mark Directory as => Test Sources Root`.

![[intellij-mark-directory-test-root.png]]

Ahora se crea la clase `Suma` y un método llamado `suma` que recibe dos parámetros.

![[intellij-clase-suma.png]]

A continuación, se pulsa con el botón secundario en el nombre de la clase `Suma` y se elige la opción `Show context actions`.

![[intellij-show-context-actions.png]]

Y se selecciona la opción `Create Test`.

![[intellij-create-test.png]]

En el caso de que no encuentre la librería JUnit 5, se puede pulsar sobre el botón **Fix**.

Este es el código generado:

```java
import static org.junit.jupiter.api.Assertions.*;

class SumaTest {

    @org.junit.jupiter.api.Test
    void suma() {
        
    }
}
```

La parte que interesa es el método `suma`, que es el anotado como `Test` y es donde se deben escribir los tests unitarios.

Por ejemplo,

```java
import static org.junit.jupiter.api.Assertions.*;

class SumaTest {

    @org.junit.jupiter.api.Test
    void suma() {
        //Esto significa que el resultado de llamar a Suma.suma(5, 6) es 11.
        //Si devolviera otro resultado, la prueba ha fallado
        assertEquals(11, Suma.suma(5, 6));
    }
}
```

Se observa que han aparecido dos iconos verdes en el lateral izquierdo del Test:

![[intellij-test-icons.png]]

El primero de ellos permite lanzar todas las pruebas que existen en el Test, mientras que el segundo botón solo prueba el Test `suma`. Se debe tener en cuenta que puede haber más de una función de test.

Si todo va bien al finalizar el Test, aparecerá el resultado del mismo en el panel `Run` de la parte inferior de la pantalla.

![[intellij-test-ok.png]]

Como se puede ver, el Test ha sido exitoso.

Ahora se va a modificar el método `Suma.suma` para hacerlo mal a propósito:

```java
public class Suma {
    public static int suma(int a, int b){
        return a - b;
    }
}
```

Si se vuelve a ejecutar el test:

![[intellij-test-fallido.png]]

Ahora indica que ha salido mal y además muestra cuál era el resultado esperado y el que ha devuelto el método `Suma.suma`.

![[intellij-test-detalle-fallo.png]]

---

## ✅ Resumen en 3 frases

1. Una **prueba unitaria** comprueba una unidad aislada (método, función o clase) y automatiza las comprobaciones que antes se hacían a mano.
2. **JUnit 5** es el framework de referencia en Java: en VS Code se integra con Extension Pack for Java y en IntelliJ se genera el test desde la propia clase.
3. Un test es un método anotado con `@Test` que compara el resultado real con el esperado mediante `assertEquals`.