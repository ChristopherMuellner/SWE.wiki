### **Was sind Testfiles?**
Ein **Testfile** in der Programmierung ist eine separate Datei, die speziell dazu dient, die Funktionalität des Codes zu testen. Es enthält Testfälle, die überprüfen, ob die verschiedenen Komponenten einer Anwendung (z. B. Klassen, Methoden, oder Module) korrekt funktionieren.

In Java werden Testfiles häufig in Kombination mit **JUnit**, einem Framework für Unit-Tests, erstellt.

---

### **Wann ist es sinnvoll, ein Testfile zu erstellen?**
1. **Sicherstellen der Korrektheit des Codes:**
   - Testfiles sind sinnvoll, wenn du sicherstellen möchtest, dass deine Klasse oder Methode wie erwartet funktioniert.
   - Beispiel: Die Methode `isOverdue()` einer `Task`-Klasse sollte korrekt erkennen, ob eine Aufgabe überfällig ist.

2. **Vermeiden von Fehlern bei Änderungen:**
   - Testfiles sind besonders nützlich, wenn du bestehenden Code änderst oder erweiterst. Sie helfen, sicherzustellen, dass Änderungen keine anderen Teile des Codes beschädigen (Regressionstests).

3. **Wartbarkeit:**
   - Testfiles erleichtern die Wartung des Codes, da sie dokumentieren, wie der Code verwendet werden soll, und sicherstellen, dass neue Änderungen keine Fehler einführen.

4. **Komplexe Logik:**
   - Wenn eine Methode oder Klasse komplexe Logik enthält, ist ein Testfile besonders wichtig, um verschiedene Szenarien und Randfälle zu überprüfen.
   - Beispiel: Eine Methode, die Prioritäten sortiert, sollte auch bei leerer Eingabe oder doppelten Prioritäten korrekt arbeiten.

5. **Teamarbeit:**
   - In größeren Teams sind Testfiles unverzichtbar, um sicherzustellen, dass Änderungen von verschiedenen Entwicklern konsistent und fehlerfrei bleiben.

6. **Langfristige Projekte:**
   - Bei Projekten, die über längere Zeit gewartet werden müssen, helfen Testfiles dabei, Fehler schnell zu erkennen und zu beheben.

---

### **Inhalt eines Testfiles**
Ein Testfile enthält:
1. **Setup-Code**:
   - Initialisiert Objekte oder Daten, die für die Tests benötigt werden.
2. **Testmethoden**:
   - Jede Testmethode überprüft eine spezifische Funktionalität oder ein Szenario.
3. **Assertions**:
   - Vergleichen die erwarteten Ergebnisse mit den tatsächlichen Ergebnissen.

---

### **Beispiel eines Testfiles**
Angenommen, wir testen die Klasse `Task`:

#### **`TaskTest.java`**
```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;
import java.util.Date;

public class TaskTest {

    @Test
    public void testIsOverdue() {
        Task task = new Task("Test Task", new Date(System.currentTimeMillis() - 1000), Task.Priority.HIGH, "Work");
        assertTrue(task.isOverdue(), "Task should be overdue");
    }

    @Test
    public void testMarkAsDone() {
        Task task = new Task("Test Task", new Date(), Task.Priority.MEDIUM, "Work");
        task.markAsDone();
        assertTrue(task.isState(), "Task should be marked as done");
    }

    @Test
    public void testDescriptionNotNull() {
        Task task = new Task("Test Task", new Date(), Task.Priority.LOW, "Personal");
        assertNotNull(task.getDescription(), "Description should not be null");
    }
}
```

---

### **Arten von Tests in Testfiles**
1. **Unit-Tests**:
   - Testen einzelne Klassen oder Methoden isoliert.
   - Beispiel: Teste, ob die Methode `markAsDone()` korrekt funktioniert.

2. **Integrationstests**:
   - Überprüfen die Zusammenarbeit mehrerer Klassen oder Module.
   - Beispiel: Teste, ob der `TaskManager` mehrere `Task`-Objekte korrekt verwaltet.

3. **End-to-End-Tests**:
   - Testen die gesamte Anwendung oder einen größeren Workflow.
   - Beispiel: Teste, ob der Benutzer Aufgaben erstellen, bearbeiten und löschen kann.

---

### **Vorteile von Testfiles**
1. **Fehlerfrüherkennung**:
   - Probleme werden frühzeitig erkannt, was Zeit und Aufwand spart.
2. **Automatisierung**:
   - Testfiles können automatisch ausgeführt werden, um den Entwicklungsprozess zu beschleunigen.
3. **Dokumentation**:
   - Testfiles dienen als lebendige Dokumentation, wie der Code verwendet werden soll.





<html>
<body>
<!--StartFragment--><html><head></head><body><p>Hier ist eine <strong>Tabelle mit allen wichtigen JUnit-Annotations und Assertions</strong>, die du beim Schreiben und Ausführen von Tests brauchst:</p>
<hr>
<h3><strong>Annotations (JUnit 5)</strong></h3>

Annotation | Beschreibung
-- | --
@Test | Markiert eine Methode als Testmethode.
@BeforeEach | Führt die markierte Methode vor jedem Test aus (z. B. für Initialisierungen).
@AfterEach | Führt die markierte Methode nach jedem Test aus (z. B. für Aufräumarbeiten).
@BeforeAll | Führt die markierte Methode einmal vor allen Tests aus (z. B. Datenbankverbindung herstellen).
@AfterAll | Führt die markierte Methode einmal nach allen Tests aus (z. B. Datenbankverbindung schließen).
@Disabled | Deaktiviert einen Test, der aktuell nicht ausgeführt werden soll.
@DisplayName | Gibt dem Test einen benutzerdefinierten Namen für bessere Lesbarkeit im Test-Report.
@RepeatedTest(n) | Führt einen Test n-mal aus (z. B. für wiederholte Tests).
@ParameterizedTest | Markiert eine Methode als parametrisierten Test (Testdaten werden dynamisch übergeben).
@CsvSource | Liefert Daten für einen parametrisierten Test.
@CsvFileSource | Lädt Testdaten aus einer CSV-Datei für einen parametrisierten Test.
@ValueSource | Liefert eine einfache Liste von Testwerten für einen parametrisierten Test.
@TestInstance | Ändert den Lebenszyklus der Testklasse (pro Klasse oder pro Methode).
@Timeout | Erzwingt eine maximale Laufzeit für den Test.
@Tag | Markiert Tests mit Tags, um sie selektiv auszuführen (z. B. @Tag("slow")).
@Nested | Ermöglicht verschachtelte Testklassen (für bessere Organisation).


<hr>
<h3><strong>Beispiele für Annotations und Assertions</strong></h3>
<h4><strong>Test mit <code inline="">@BeforeEach</code> und <code inline="">@AfterEach</code></strong></h4>
<pre><code class="language-java">import org.junit.jupiter.api.*;

public class ExampleTest {

    @BeforeEach
    public void setUp() {
        System.out.println("Vor jedem Test...");
    }

    @Test
    public void testAddition() {
        int result = 2 + 3;
        Assertions.assertEquals(5, result);
    }

    @AfterEach
    public void tearDown() {
        System.out.println("Nach jedem Test...");
    }
}
</code></pre>
<h4><strong>Parameterized Test mit <code inline="">@CsvSource</code></strong></h4>
<pre><code class="language-java">import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

public class CalculatorTest {

    @ParameterizedTest
    @CsvSource({
        "2, 3, 5",
        "10, 5, 15",
        "7, 8, 15"
    })
    public void testAddition(int a, int b, int expected) {
        int result = a + b;
        Assertions.assertEquals(expected, result);
    }
}
</code></pre>
<hr>
<p>Falls du ein bestimmtes Beispiel brauchst, lass es mich wissen! 😊</p></body></html><!--EndFragment-->
</body>
</html>