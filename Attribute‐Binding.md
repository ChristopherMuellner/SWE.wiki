# Attribute-Binding

In Vue werden Schnurrbärte nur für die Textinterpolation verwendet. Um ein Attribut an einen dynamischen Wert zu binden, verwenden wir die Direktive:v-bind


```template
<div v-bind:id="dynamicId"></div>

```

Eine Direktive ist ein spezielles Attribut, das mit dem Präfix beginnt. Sie sind Teil der Vorlagensyntax von Vue. Ähnlich wie bei Textinterpolationen handelt es sich bei Direktivenwerten um JavaScript-Ausdrücke, die Zugriff auf den Status der Komponente haben. Die vollständigen Details der Syntax einer Direktive finden Sie in [Guide - Template Syntax](https://vuejs.org/guide/essentials/template-syntax.html).v-, v-bind

Der Teil nach dem Doppelpunkt () ist das "Argument" der Direktive. Hier wird das Attribut des Elements mit der Eigenschaft aus dem Zustand der Komponente synchronisiert. :id, id, dynamicId

Da es so häufig verwendet wird, hat es eine eigene Kurzsyntax :v-bind


```template
<div :id="dynamicId"></div>
```

Versuchen Sie nun, dem eine dynamische Bindung hinzuzufügen, indem Sie die class<h1>titleClass ref als Wert. Wenn er richtig gebunden ist, sollte der Text rot werden.