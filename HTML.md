Super, ich bringe dir gerne HTML von Grund auf bei! Wir gehen Schritt für Schritt vor, um die Grundlagen zu verstehen. 

---

## **Was ist HTML?**
HTML (**HyperText Markup Language**) ist die Sprache, mit der Webseiten strukturiert werden. Mit HTML kannst du Dinge wie Überschriften, Texte, Bilder, Links, Listen, Tabellen und vieles mehr erstellen.

---

## Empty Tags
Empty Tags haben keinen ending tag

---

## **Grundstruktur einer HTML-Seite**
Jede HTML-Seite beginnt mit einem bestimmten Grundgerüst. Hier ist das einfachste Beispiel:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Meine erste Webseite</title>
</head>
<body>
    <h1>Willkommen auf meiner Webseite!</h1>
    <p>Das ist mein erster Absatz.</p>
</body>
</html>
```

### Erklärung:
1. **`<!DOCTYPE html>`**: Gibt an, dass wir HTML5 verwenden.
2. **`<html>`**: Umhüllt die gesamte HTML-Seite.
3. **`<head>`**: Enthält Informationen über die Seite (Titel, Metadaten).
4. **`<title>`**: Der Text, der oben im Tab deines Browsers erscheint.
5. **`<body>`**: Hier kommt der sichtbare Inhalt der Webseite hin.
6. **`<h1>` bis `<h6>`**: Überschriften.
7. **`<p>`**: Absätze.

---

## **Grundlegende HTML-Tags**

### 1. **Überschriften**
Mit `<h1>` bis `<h6>` kannst du Überschriften erstellen. `<h1>` ist die größte, `<h6>` die kleinste.

```html
<h1>Überschrift 1</h1>
<h2>Überschrift 2</h2>
<h3>Überschrift 3</h3>
<h4>Überschrift 4</h4>
<h5>Überschrift 5</h5>
<h6>Überschrift 6</h6>
```

---

### 2. **Absätze**
Absätze werden mit `<p>` erstellt.

```html
<p>Das ist ein Absatz.</p>
<p>Und das ist ein weiterer Absatz.</p>
```

---

### 3. **Links**
Links werden mit `<a>` erstellt. 

```html
<a href="https://www.google.com">Gehe zu Google</a>
```

- **`href`**: Gibt die Ziel-URL des Links an.
- Der Text zwischen `<a>` und `</a>` ist der klickbare Teil.

---

### 4. **Bilder**
Bilder werden mit `<img>` eingefügt. Das Tag ist selbstschließend, es hat kein separates End-Tag.

```html
<img src="bild.jpg" alt="Ein Beispielbild" width="300">
```

- **`src`**: Der Pfad zum Bild.
- **`alt`**: Ein Alternativtext, falls das Bild nicht geladen werden kann.
- **`width`**: Die Breite des Bildes in Pixeln.

---

### 5. **Listen**
HTML unterstützt geordnete und ungeordnete Listen.

#### Ungeordnete Liste (mit Punkten):
```html
<ul>
    <li>Apfel</li>
    <li>Banane</li>
    <li>Kirsche</li>
</ul>
```

#### Geordnete Liste (nummeriert):
```html
<ol>
    <li>Erster Punkt</li>
    <li>Zweiter Punkt</li>
    <li>Dritter Punkt</li>
</ol>
```

- **`<ul>`**: Ungeordnete Liste (Bullet Points).
- **`<ol>`**: Geordnete Liste (Nummern).
- **`<li>`**: Listenelement.

---

### 6. **Tabellen**
Tabellen bestehen aus Zeilen und Zellen.

```html
<table border="1">
    <tr>
        <th>Name</th>
        <th>Alter</th>
    </tr>
    <tr>
        <td>Max</td>
        <td>25</td>
    </tr>
    <tr>
        <td>Anna</td>
        <td>30</td>
    </tr>
</table>
```

- **`<table>`**: Erstellt die Tabelle.
- **`<tr>`**: Eine Zeile in der Tabelle.
- **`<th>`**: Kopfzellen (fett und zentriert).
- **`<td>`**: Normale Zellen.

---

### 7. **Formulare**
Formulare sind interaktive Elemente, mit denen Benutzer Daten eingeben können.

```html
<form action="/submit" method="POST">
    <label for="name">Name:</label>
    <input type="text" id="name" name="name">
    
    <label for="email">E-Mail:</label>
    <input type="email" id="email" name="email">
    
    <button type="submit">Absenden</button>
</form>
```

- **`<form>`**: Das Formular.
- **`<label>`**: Beschriftung für ein Eingabefeld.
- **`<input>`**: Eingabefeld (z. B. Text, E-Mail, Passwort).
- **`<button>`**: Ein Knopf zum Absenden.

---

## **HTML-Sandbox: Dein erstes Projekt**

Hier ist ein kleines Projekt, um das Gelernte zu üben. Kopiere diesen Code in eine Datei namens `index.html` und öffne sie im Browser.

```html
<!DOCTYPE html>
<html>
<head>
    <title>Meine HTML-Seite</title>
</head>
<body>
    <h1>Willkommen zu meiner HTML-Seite!</h1>
    <p>Das ist mein erster Versuch, HTML zu lernen.</p>
    
    <h2>Meine Hobbys</h2>
    <ul>
        <li>Lesen</li>
        <li>Programmieren</li>
        <li>Reisen</li>
    </ul>
    
    <h2>Kontakt</h2>
    <form action="/submit" method="POST">
        <label for="name">Name:</label>
        <input type="text" id="name" name="name">
        
        <label for="email">E-Mail:</label>
        <input type="email" id="email" name="email">
        
        <button type="submit">Senden</button>
    </form>
</body>
</html>
```