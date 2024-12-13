### **Was sind Annotations in Java?**
Annotations (zu Deutsch: **Annotationen**) sind Metadaten, die zusätzlichen Informationen zu Java-Code hinzufügen, ohne das Verhalten des Programms direkt zu verändern. Sie bieten eine Möglichkeit, zusätzliche Informationen über Klassen, Methoden, Felder und andere Code-Elemente bereitzustellen, die von verschiedenen Frameworks oder Tools genutzt werden können.

### **Warum werden Annotations verwendet?**
- **Metadaten bereitstellen**: Sie fügen dem Code nützliche Informationen hinzu, die aber nicht Teil der normalen Logik sind.
- **Frameworks und Tools unterstützen**: Sie werden häufig von Frameworks wie Spring, Hibernate und JUnit verwendet, um bestimmte Aktionen zu steuern (z.B. für Dependency Injection oder Testmethoden).
- **Code lesbarer und wartbarer machen**: Sie helfen dabei, zusätzlichen Code zu reduzieren und machen die Absicht des Codes klarer.

### **Wie funktionieren Annotations?**
Eine Annotation in Java wird mit dem `@`-Symbol deklariert, gefolgt vom Namen der Annotation. Sie können auch **Elemente** und **Werte** in Annotations angeben. Annotations sind selbst keine ausführbaren Programmelemente – sie beeinflussen das Verhalten nur, wenn sie von einem Framework oder einer API zur Laufzeit oder Kompilierung verarbeitet werden.

### **Syntax der Annotation**
```java
// Eine einfache Annotation
@interface MyAnnotation { }
```

Verwendung der Annotation:
```java
@MyAnnotation
public class MyClass {
    // Code hier
}
```

### **Beispiele für Annotations in Java**

1. **`@Override`**:
   - Zeigt an, dass eine Methode eine Methode der Elternklasse überschreibt. Es hilft dabei, Fehler zu vermeiden, wenn du versuchst, eine Methode zu überschreiben, die nicht existiert.
   - Beispiel:
     ```java
     @Override
     public String toString() {
         return "This is my custom toString method.";
     }
     ```
   - **Vorteil**: Kompiler gibt einen Fehler aus, wenn du versuchst, eine Methode zu überschreiben, die nicht existiert.

2. **`@Deprecated`**:
   - Kennzeichnet eine Methode, Klasse oder ein Feld als veraltet. Entwickler werden gewarnt, dass dieses Element in zukünftigen Versionen entfernt werden könnte.
   - Beispiel:
     ```java
     @Deprecated
     public void oldMethod() {
         System.out.println("This method is deprecated.");
     }
     ```
   - **Vorteil**: Kompiler gibt eine Warnung aus, wenn du versuchst, eine veraltete Methode zu verwenden.

3. **`@SuppressWarnings`**:
   - Verhindert die Ausgabe von bestimmten Kompilierungswarnungen.
   - Beispiel:
     ```java
     @SuppressWarnings("unchecked")
     public void someMethod() {
         List list = new ArrayList();
     }
     ```
   - **Vorteil**: Unterdrückt spezifische Warnungen, wenn du weißt, dass sie nicht relevant sind.

4. **`@Test` (JUnit)**:
   - Wird verwendet, um Testmethoden in JUnit zu kennzeichnen.
   - Beispiel:
     ```java
     @Test
     public void testMethod() {
         assertEquals(5, 2 + 3);
     }
     ```
   - **Vorteil**: JUnit erkennt die Methode als Test und führt sie beim Testen aus.

### **Eigene Annotations erstellen**
Du kannst eigene Annotationen definieren, um sie in deinem Projekt zu verwenden.

**Erstellen einer eigenen Annotation:**
```java
public @interface MyCustomAnnotation {
    String value() default "default value";
}
```

Verwendung der Annotation:
```java
@MyCustomAnnotation(value = "Hello")
public class MyClass {
    // Code hier
}
```

### **Elemente in Annotations**
Anmerkungen können auch **Elemente** enthalten. Diese Elemente können Standardwerte haben und müssen beim Anwenden der Annotation angegeben werden, wenn sie keine Standardwerte besitzen.

Beispiel:
```java
public @interface MyAnnotation {
    String name();  // Pflicht
    int age() default 30;  // Optional mit Standardwert
}
```

Verwendung:
```java
@MyAnnotation(name = "John")
public class Person {
    // Code hier
}
```

### **Arten von Annotations**
1. **Marker-Annotationen**: Diese haben keine Elemente und dienen nur dazu, eine Bedeutung zu markieren. Beispiel: `@Override`, `@Deprecated`.
2. **Single-Element-Annotationen**: Diese haben nur ein Element und können ohne das Schlüsselwort `name =` verwendet werden. Beispiel:
   ```java
   public @interface MyAnnotation {
       String value();
   }
   ```
   Verwendung:
   ```java
   @MyAnnotation("Hello")
   public class MyClass {
       // Code hier
   }
   ```
3. **Normal-Annotationen**: Diese können mehrere Elemente enthalten. Beispiel: `@MyAnnotation(name = "John", age = 25)`.

### **Retention von Annotations**
Anmerkungen haben eine **Retention Policy**, die angibt, wie lange sie verfügbar sind. Die wichtigsten Retention-Optionen sind:
- **`SOURCE`**: Die Annotation wird nur zur Kompilierzeit beibehalten (nicht im Bytecode).
- **`CLASS`**: Die Annotation wird in den Bytecode aufgenommen, aber zur Laufzeit nicht verfügbar.
- **`RUNTIME`**: Die Annotation wird im Bytecode gespeichert und ist zur Laufzeit verfügbar.

Beispiel für `@Retention`:
```java
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Retention(RetentionPolicy.RUNTIME)
public @interface MyAnnotation {
    String value();
}
```

### **Verarbeiten von Annotations zur Laufzeit**
Durch Reflektion kannst du Annotations zur Laufzeit auslesen und darauf reagieren. Beispiel:
```java
import java.lang.annotation.Annotation;
import java.lang.reflect.Method;

public class AnnotationProcessor {
    public static void main(String[] args) throws Exception {
        Method method = MyClass.class.getMethod("someMethod");

        if (method.isAnnotationPresent(MyCustomAnnotation.class)) {
            MyCustomAnnotation annotation = method.getAnnotation(MyCustomAnnotation.class);
            System.out.println("Annotation value: " + annotation.value());
        }
    }
}
```

---

### **Fazit**
Annotations sind eine sehr leistungsfähige Funktion in Java, die es ermöglicht, den Code zu kommentieren, zu strukturieren und durch Tools oder Frameworks zu verarbeiten. Sie sind besonders nützlich, um Code sauberer, wartbarer und für Frameworks wie Spring, JUnit oder Hibernate verständlicher zu machen. Sie bieten eine flexible Möglichkeit, mit Metadaten zu arbeiten, ohne die Logik des Codes zu beeinflussen.