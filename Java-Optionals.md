Die Optional<T>-Klasse in Java (seit Java 8) ist ein Container, der entweder ein nicht-null Wert vom Typ T oder nichts (leer) enthält. Sie dient dazu, null zu vermeiden und sicher mit optionalen Werten umzugehen.

### Grundidee
Anstatt null zurückzugeben, gibst du ein Optional<T> zurück – der Aufrufer muss dann explizit prüfen, ob ein Wert vorhanden ist.

### Wichtige Methoden:

```java
Optional<String> opt = Optional.of("Hallo"); // Wert vorhanden
Optional<String> leer = Optional.empty();    // Kein Wert
Optional<String> evtlLeer = Optional.ofNullable(möglicherWert);
```

Prüfen:

```java
if (opt.isPresent()) {
    System.out.println(opt.get()); // get() nur verwenden, wenn sicher!
}
```

eleganter mit:

```java
opt.ifPresent(wert -> System.out.println(wert));
```


Standardwert festlegen:

```java
String s = evtlLeer.orElse("Standardwert");
```


Fehlermeldung bei Leere:

```java
String s = evtlLeer.orElseThrow(() -> new RuntimeException("Kein Wert"));
```

Verwendungsidee:

```java
public Optional<User> findeUserNachId(int id) {
    User user = datenbank.find(id);
    return Optional.ofNullable(user);
}
```

So vermeidest du NullPointerExceptions und zwingst den Nutzer der Methode, sich mit dem Fehlen eines Wertes auseinanderzusetzen.
