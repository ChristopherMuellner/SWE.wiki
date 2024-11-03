### 1. Einführung in Vue.js

Vue ist ein "progressives Framework", was bedeutet, dass man es schrittweise in ein bestehendes Projekt einfügen kann – von einzelnen Funktionen bis zur gesamten Anwendung. Vue fokussiert sich zunächst auf die View-Schicht (Benutzeroberfläche), kann aber durch offizielle Bibliotheken (z. B. Vue Router und Vuex) zu einem vollwertigen Framework erweitert werden.

### 2. Erste Schritte mit Vue.js

Um Vue zu verwenden, hast du mehrere Optionen:
- **Direkteinbindung** mit einem `<script>`-Tag, wenn du Vue nur in einer kleinen Anwendung oder zum Experimentieren einsetzen möchtest.
- **Installation über npm** für umfangreichere Projekte mit Node.js.

#### Einfache Einbindung mit dem `<script>`-Tag

Du kannst Vue einfach in ein HTML-Dokument einbinden, indem du das Vue-Skript über das CDN lädst:

```html
<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <title>Vue Beispiel</title>
    <script src="https://cdn.jsdelivr.net/npm/vue@2"></script>
</head>
<body>
    <div id="app">
        {{ message }}
    </div>

    <script>
        var app = new Vue({
            el: '#app',
            data: {
                message: 'Hallo, Vue!'
            }
        });
    </script>
</body>
</html>
```

In diesem Beispiel erstellen wir eine einfache Vue-Instanz, die an das HTML-Element mit der ID `app` gebunden ist. Die Variable `message` im `data`-Objekt wird innerhalb des `{{ }}`-Mustaches im HTML angezeigt. Wenn `message` sich ändert, aktualisiert Vue automatisch die Darstellung.

#### Installation mit npm

Für größere Projekte ist die Installation über npm empfehlenswert. Wenn Node.js und npm auf deinem System installiert sind, kannst du mit folgenden Schritten loslegen:

1. Erstelle ein neues Projektverzeichnis und initialisiere es:

   ```bash
   mkdir mein-vue-projekt
   cd mein-vue-projekt
   npm init -y
   ```

2. Installiere Vue:

   ```bash
   npm install vue
   ```

3. Erstelle eine einfache Projektstruktur:

   ```text
   mein-vue-projekt
   ├── index.html
   ├── src
   │   └── main.js
   └── package.json
   ```

4. In der `index.html` fügst du ein `<div id="app"></div>` hinzu, das als Root-Element für deine Vue-Anwendung dient. 

5. Schreibe in `main.js` den Basiscode, um Vue mit deinem HTML zu verbinden.

```javascript
// src/main.js
import Vue from 'vue';

new Vue({
    el: '#app',
    data: {
        message: 'Hallo aus main.js!'
    }
});
```

### 3. Die Vue-Instanz

Die Vue-Instanz ist das Herzstück einer Vue-Anwendung. Sie wird mit `new Vue()` erstellt und hat folgende Hauptkomponenten:

- **el**: Gibt an, welches HTML-Element (z. B. `#app`) von Vue gesteuert wird.
- **data**: Hier werden die Daten der Anwendung definiert. Diese Daten sind reaktiv, d. h., Vue erkennt automatisch Änderungen und aktualisiert die Ansicht entsprechend.
- **methods**: Hier definierst du Funktionen, die von der Ansicht aufgerufen werden können.
- **computed**: Für berechnete Eigenschaften, die basierend auf `data` automatisch aktualisiert werden, wenn sich die Daten ändern.

### 4. Template-Syntax und Direktiven

Vue verwendet eine spezielle Syntax, um Datenbindung und Logik direkt im HTML auszudrücken:

- **Mustache-Syntax (`{{ }}`)**: Bindet Daten an HTML-Elemente.
  
  ```html
  <div>{{ message }}</div>
  ```

- **Direktiven**: Vue bietet verschiedene vordefinierte Direktiven, um Logik direkt in HTML auszudrücken:
  - `v-bind`: Bindet ein Attribut an eine Vue-Datenvariable.
    ```html
    <a v-bind:href="url">Link</a>
    ```
  - `v-if`, `v-else`, `v-else-if`: Steuert die Sichtbarkeit eines Elements basierend auf einer Bedingung.
    ```html
    <p v-if="showMessage">Nachricht anzeigen</p>
    ```
  - `v-for`: Erzeugt Elemente basierend auf einer Liste oder einem Array.
    ```html
    <ul>
      <li v-for="item in items">{{ item }}</li>
    </ul>
    ```
  - `v-on`: Fügt ein Event-Listener hinzu (z. B. für Klick-Events).
    ```html
    <button v-on:click="sayHello">Klicke mich</button>
    ```

### 5. Reaktive Datenbindung

In Vue ist das `data`-Objekt reaktiv, d. h., wenn du eine Datenänderung machst, spiegelt sich diese automatisch in der Ansicht wider. Beispiel:

```javascript
new Vue({
    el: '#app',
    data: {
        counter: 0
    },
    methods: {
        increment() {
            this.counter++;
        }
    }
});
```

```html
<div id="app">
    <p>{{ counter }}</p>
    <button v-on:click="increment">Erhöhe Zähler</button>
</div>
```

In diesem Beispiel wird die `counter`-Variable jedes Mal erhöht, wenn der Button geklickt wird, und die Anzeige wird automatisch aktualisiert.

### 6. Komponenten in Vue

Vue ermöglicht es, die Benutzeroberfläche in **Komponenten** zu unterteilen, die in sich gekapselte, wiederverwendbare Code-Bausteine sind. Das ermöglicht eine saubere Struktur und Wiederverwendbarkeit.

Hier ist ein Beispiel für eine einfache Komponente:

```javascript
Vue.component('button-counter', {
    data: function () {
        return {
            counter: 0
        }
    },
    template: '<button v-on:click="counter++">Geklickt {{ counter }} mal</button>'
});

new Vue({
    el: '#app'
});
```

```html
<div id="app">
    <button-counter></button-counter>
</div>
```

In diesem Beispiel erstellt `Vue.component` eine neue Komponente namens `button-counter`. Diese Komponente hat ihren eigenen `counter`, der nur innerhalb der Komponente existiert.

---

Das sind die wichtigsten Grundlagen von Vue.js! Die nächste Stufe wäre, tiefer in die Arbeit mit Komponenten, Computed Properties und Direktiven einzutauchen und zu lernen, wie man eine vollständige Vue-Anwendung aufbaut.