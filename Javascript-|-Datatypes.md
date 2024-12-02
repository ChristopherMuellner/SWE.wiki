<html>
<body>
<!--StartFragment--><html><head></head><body><p>In JavaScript gibt es einige wichtige Unterschiede zwischen <code inline="">let</code> und <code inline="">var</code>, die mit ihrer <strong>Sichtbarkeit (Scope)</strong>, <strong>Neu-Definition</strong> und ihrem <strong>Verhalten in Blöcken</strong> zusammenhängen. Hier sind die wichtigsten Unterschiede:</p>
<h3>1. <strong>Scope (Sichtbarkeit)</strong>:</h3>
<ul>
<li><strong><code inline="">var</code></strong>: Hat <strong>Funktions-Scope</strong>. Das bedeutet, dass <code inline="">var</code>-Variablen innerhalb der gesamten Funktion sichtbar sind, selbst wenn sie innerhalb eines Blocks (<code inline="">if</code>, <code inline="">for</code>, etc.) deklariert wurden.</li>
<li><strong><code inline="">let</code></strong>: Hat <strong>Block-Scope</strong>. Das heißt, eine <code inline="">let</code>-Variable ist nur innerhalb des Blocks sichtbar, in dem sie definiert wurde.</li>
</ul>
<p><strong>Beispiel:</strong></p>
<pre><code class="language-javascript">function testVar() {
    if (true) {
        var x = 10;
    }
    console.log(x); // Funktioniert: x ist sichtbar (Funktions-Scope)
}

function testLet() {
    if (true) {
        let y = 10;
    }
    console.log(y); // Fehler: y ist nicht definiert (Block-Scope)
}
</code></pre>
<h3>2. <strong>Neu-Definition im selben Scope</strong>:</h3>
<ul>
<li><strong><code inline="">var</code></strong>: Erlaubt das erneute Deklarieren einer Variable im selben Scope.</li>
<li><strong><code inline="">let</code></strong>: Führt zu einem Fehler, wenn versucht wird, eine <code inline="">let</code>-Variable im selben Scope erneut zu deklarieren.</li>
</ul>
<p><strong>Beispiel:</strong></p>
<pre><code class="language-javascript">var a = 5;
var a = 10; // Kein Problem

let b = 5;
let b = 10; // Fehler: "Identifier 'b' has already been declared"
</code></pre>
<h3>3. <strong>Hoisting (Hebung)</strong>:</h3>
<ul>
<li><strong><code inline="">var</code></strong>: Wird gehoben (<strong>hoisted</strong>) und ist bereits vor ihrer eigentlichen Deklaration verfügbar. Allerdings ist der Wert bis zur Deklaration <code inline="">undefined</code>.</li>
<li><strong><code inline="">let</code></strong>: Wird ebenfalls gehoben, aber bleibt in der <strong>"Temporal Dead Zone (TDZ)"</strong>, bis sie tatsächlich deklariert wird. Das bedeutet, dass sie vor ihrer Deklaration <strong>nicht verwendet werden kann</strong>.</li>
</ul>
<p><strong>Beispiel:</strong></p>
<pre><code class="language-javascript">console.log(c); // undefined (Hoisting von var)
var c = 5;

console.log(d); // Fehler: Cannot access 'd' before initialization
let d = 10;
</code></pre>
<h3>4. <strong>Globale Objektsichtbarkeit</strong>:</h3>
<ul>
<li><strong><code inline="">var</code></strong>: Fügt Variablen, die im globalen Scope deklariert wurden, dem globalen Objekt (<code inline="">window</code> im Browser) hinzu.</li>
<li><strong><code inline="">let</code></strong>: Tut dies nicht. Globale Variablen, die mit <code inline="">let</code> deklariert wurden, sind nicht Teil des globalen Objekts.</li>
</ul>
<p><strong>Beispiel:</strong></p>
<pre><code class="language-javascript">var x = 10;
let y = 20;

console.log(window.x); // 10
console.log(window.y); // undefined
</code></pre>
<h3>Zusammenfassung:</h3>

Feature | var | let
-- | -- | --
Scope | Funktions-Scope | Block-Scope
Neu-Definition | Erlaubt | Nicht erlaubt
Hoisting | Ja, mit undefined | Ja, mit TDZ
Globale Sichtbarkeit | Teil von window | Nicht Teil von window


<p><strong>Empfehlung:</strong> Verwende <code inline="">let</code>, da es sicherer ist, insbesondere bei blockbasiertem Code. <code inline="">var</code> gilt als veraltet und sollte vermieden werden.</p></body></html><!--EndFragment-->
</body>
</html>