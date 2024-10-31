# VUE Framework

## Declarative Rendering

What you see in the editor is a Vue Single-File Component (SFC). An SFC is a reusable self-contained block of code that encapsulates HTML, CSS and JavaScript that belong together, written inside a .vue file.

The core feature of Vue is declarative rendering: using a template syntax that extends HTML, we can describe how the HTML should look based on JavaScript state. When the state changes, the HTML updates automatically.

State that can trigger updates when changed is considered reactive. We can declare reactive state using Vue's reactive() API. Objects created from reactive() are JavaScript [Proxies](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) that work just like normal objects:


```js
import { reactive } from 'vue'

const counter = reactive({
  count: 0
})

```
console.log(counter.count) // 0
counter.count++
reactive() only works on objects (including arrays and built-in types like Map and Set). ref(), on the other hand, can take any value type and create an object that exposes the inner value under a .value property:

```js
import { ref } from 'vue'

const message = ref('Hello World!')

console.log(message.value) // "Hello World!"
message.value = 'Changed'

```
Details on reactive() and ref() are discussed in [Guide - Reactivity Fundamentals](https://vuejs.org/guide/essentials/reactivity-fundamentals.html).

Reactive state declared in the component's <script setup> block can be used directly in the template. This is how we can render dynamic text based on the value of the counter object and message ref, using mustaches syntax:

template

```html
<h1>{{ message }}</h1>
<p>Count is: {{ counter.count }}</p>
```

Notice how we did not need to use .value when accessing the message ref in templates: it is automatically unwrapped for more succinct usage.

The content inside the mustaches is not limited to just identifiers or paths - we can use any valid JavaScript expression:

template

```html
<h1>{{ message.split('').reverse().join('') }}</h1>

```
Now, try to create some reactive state yourself, and use it to render dynamic text content for the header 1 in the template.
<br><br><br><br>
## Attribute Bindings
In Vue, mustaches are only used for text interpolation. To bind an attribute to a dynamic value, we use the v-bind directive:

```template
<div v-bind:id="dynamicId"></div>
´´´
A directive is a special attribute that starts with the v- prefix. They are part of Vue's template syntax. Similar to text interpolations, directive values are JavaScript expressions that have access to the component's state. The full details of v-bind and directive syntax are discussed in [Guide - Template Syntax](https://vuejs.org/guide/essentials/template-syntax.html).

The part after the colon (:id) is the "argument" of the directive. Here, the element's id attribute will be synced with the dynamicId property from the component's state.

Because v-bind is used so frequently, it has a dedicated shorthand syntax:

´´´template
<div :id="dynamicId"></div>
´´´
Now, try to add a dynamic class binding to the header 1, using the titleClass ref as its value. If it's bound correctly, the text should turn red.