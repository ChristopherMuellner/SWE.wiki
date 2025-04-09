Durch einen Ausnahme Zustand im Programm können Exceptiones ausgelöst werden, welcher an 
einer zentralisierten Stelle abgefangen und behandelt werden können. 
 
`try:` try leitet einen Block ein, welcher den Risiko behafteten Code umschließt. 

`catch:`  catch wird genutzt um beim Auftreten einer Exceptiones zentralisiert auf diese reagieren 

`throw:`  mit throw wird innerhalb einer Funktion eine Exceptiones ausgelöst, auf die ein passender 
Exception-Handler reagiert.

<br>

Ein typisches Beispiel für die Verwendung von Exceptiones ist die Speicherreservierung: 

```c++
//bad_alloc standard exception 
#include <iostream> 
#include <exception> 

using namespace std; 

int main() 
{ 
    try 
    { 
        int* myArray = new int[1000]; 
    } 
    
    catch(exception& e) 
    { 
        cout << "Standard exception: " << e.what() << endl; 
    }

    return 0; 
}
```