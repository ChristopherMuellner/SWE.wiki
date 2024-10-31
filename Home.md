# VUE Framework

## Declarative Rendering

Was Sie im Editor sehen, ist eine Vue Single-File Component (SFC). Ein SFC ist ein wiederverwendbarer, in sich geschlossener Codeblock, der HTML, CSS und JavaScript kapselt, die zusammengehören und in einer Datei geschrieben sind..vue

Das Kernmerkmal von Vue ist das deklarative Rendering: Mit einer Vorlagensyntax, die HTML erweitert, können wir beschreiben, wie das HTML basierend auf dem JavaScript-Status aussehen sollte. Wenn sich der Status ändert, wird der HTML-Code automatisch aktualisiert.

Der Zustand, der Aktualisierungen auslösen kann, wenn er geändert wird, gilt als reaktiv. Wir können den reaktiven Zustand mit der API von Vue deklarieren. Objekte, die aus erstellt wurden, sind [JavaScript-Proxys](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy), die genau wie normale Objekte funktionieren:reactive()reactive()

```js
import { reactive } from 'vue'

const counter = reactive({
  count: 0
})

console.log(counter.count) // 0
counter.count++
```

reactive() Funktioniert nur für Objekte (einschließlich Arrays und integrierte Typen wie und ). kann andererseits einen beliebigen Werttyp annehmen und ein Objekt erstellen, das den inneren Wert unter einer Eigenschaft verfügbar macht: Map, Set, ref(), .value

```js
import { ref } from 'vue'

const message = ref('Hello World!')

console.log(message.value) // "Hello World!"
message.value = 'Changed'
```

Details dazu finden Sie im [Leitfaden - Grundlagen der Reaktivität](https://vuejs.org/guide/essentials/reactivity-fundamentals.html).reactive()ref()

Der im Block der Komponente deklarierte reaktive Zustand kann direkt in der Vorlage verwendet werden. So können wir dynamischen Text basierend auf dem Wert des Objekts und der Referenz mit der Schnurrbartsyntax rendern: <script setup>, counter, message


```template
<h1>{{ message }}</h1>
<p>Count is: {{ counter.count }}</p>
```

Beachten Sie, dass wir beim Zugriff auf die Referenz in Vorlagen nicht verwenden mussten: Sie wird automatisch entpackt, um eine prägnantere Verwendung zu ermöglichen. .valuemessage

Der Inhalt der Mustaches ist nicht nur auf identifiers oder paths beschränkt - wir können jeden gültigen JavaScript-Ausdruck verwenden:


```template
<h1>{{ message.split('').reverse().join('') }}</h1>
```

Versuchen Sie nun, selbst einen reaktiven Zustand zu erstellen, und verwenden Sie ihn, um dynamischen Textinhalt für die in der Vorlage zu rendern.<h1>