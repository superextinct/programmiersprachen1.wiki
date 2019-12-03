# p5.js Sketch Struktur
```js
function setup() {
	createCanvas(w, h);
	// Weitere Befehle, die nur einmal ausgeführt werden sollen
}

function draw() {
	// Befehle
}
```

# Aufbau einer Funktion
```js
function funktionsName([argument1, argument2, …]) {
	// Befehle
}

// die Funktion ausführen:
funktionsName();

// bzw. mit Argumenten:
funktionsName(10, 20);
```

# Variable
```js
var meinName = "Stefanie";
var meineZahl = 12;
```

# Anweisungsblock
Mithilfe von Anweisungsblöcken (sog. "Conditionals") lässt sich die Ausführung von Code steuern.

## if
```js
if (mouseIsPressed) {
	// Wird nur ausgeführt, wenn die Maus gedrückt ist
}
```

## if, else

```js
if (mouseIsPressed) {
	// Die Maus ist gedrückt, weiße Füllung
	fill(255);
} else {
	// Die Maus ist nicht gedrückt, schwarze Füllung
	fill(0);
}
```

## if, elseif, else
```js
if (mouseX >= 300) {
	// X-Koordination der Maus ist größer/gleich 300
} else if (mouseX >= 200) {
	// X-Koordination der Maus ist größer/gleich 200
}
// hier können beliebig viele "else if"-Statements angeführt werden
// } else if (…) { … }
else {
 	// Wenn keine andere Bedingung zutrifft
}
```

# Schleifen
Es gibt zwei unterschiedliche Schreibweisen von Schleifen: 

## while Syntax
```js
var x = 0;
while (x < width) {
	ellipse(x, 200, 25, 25);
	x = x + 50;
}
```

## for Syntax
```js
for(var x = 0; x < width; x = x + 50) {
	ellipse(x, 200, 25, 25);
}
```