<html>
<body>
<!--StartFragment-->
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

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h3><strong>JUnit-Assertions</strong></h3>
Methode | Beschreibung
-- | --
assertEquals(expected, actual) | Prüft, ob zwei Werte gleich sind.
assertNotEquals(unexpected, actual) | Prüft, ob zwei Werte ungleich sind.
assertTrue(condition) | Prüft, ob eine Bedingung wahr ist.
assertFalse(condition) | Prüft, ob eine Bedingung falsch ist.
assertNull(object) | Prüft, ob ein Objekt null ist.
assertNotNull(object) | Prüft, ob ein Objekt nicht null ist.
assertArrayEquals(expectedArray, actualArray) | Prüft, ob zwei Arrays inhaltlich identisch sind.
assertIterableEquals(expected, actual) | Vergleicht zwei Iterable-Objekte (z. B. Listen).
assertLinesMatch(expectedLines, actualLines) | Prüft, ob zwei Listen von Strings übereinstimmen (z. B. Zeilen einer Datei).
assertThrows(Exception.class, () -> {...}) | Prüft, ob eine Exception vom angegebenen Typ geworfen wird.
assertDoesNotThrow(() -> {...}) | Prüft, ob kein Fehler/keine Exception geworfen wird.
assertTimeout(Duration, () -> {...}) | Prüft, ob ein Test innerhalb eines Zeitlimits bleibt.
assertTimeoutPreemptively(Duration, () -> {...}) | Wie assertTimeout, bricht den Test aber bei Überschreitung des Limits sofort ab.

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->
Annotation | Beschreibung
-- | --
@ParameterizedTest | Markiert eine Methode als parametrisierten Test.
@ValueSource | Liefert primitive Werte (z. B. ints, Strings) als Parameter.
@CsvSource | Definiert Testdaten direkt im Code als CSV-Werte.
@CsvFileSource | Lädt Testdaten aus einer CSV-Datei.
@EnumSource | Nutzt Werte aus einer enum-Klasse als Testdaten.
@MethodSource | Nutzt eine Methode, die Testdaten dynamisch generiert.
@ArgumentsSource | Nutzt eine benutzerdefinierte Klasse, die Testdaten bereitstellt.

<!--EndFragment-->
</body>
</html>