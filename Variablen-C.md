können automatisch, statisch, dynamisch oder konstant sein


### automatisch

 
Variablen werden ohne weitere Angaben in
einem Block vereinbart. Für diese wird beim Betreten des Blocks Speicherplatz reserviert und beim
Verlassen wieder freigegeben. Wird das Unterprogram rekursiv aufgerufen, wird der Speicherplatz
entsprechend oft reserviert.
Automatisch:
 

int zahl;
﻿


 
### Statisch:


Variablen besitzen ihren Speicherplatz vom Start des Hauptprogramms an, und behalten ihn bis zum
Ende des Programms. Beim rekursiven Aufruf eines Unterprogramms wird daher der Speicher nur 1
mal reserviert.

static  int zahl;

In C++ erfolgt der Zugriff auf eine statische Eigenschaft über den Klassennamen.  
Klasse :: zahl
 
 
### Dynamisch:


Variablen erhalten den Speicherplatz vom Programmierer mit dem Operator NEW (in C mit den
Funktionen malloc/calloc) zugewiesen. Der Speicherplatz muss wieder vom Programmierer mit dem
Operator DELETE (in C mit der Funktion free) freigegeben werden.


Rennwagen *rennw;


rennw = new Rennwagen();


rennw->beschleunigen(100);


delete(rennw);