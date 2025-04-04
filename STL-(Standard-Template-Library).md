Der Schwerpunkt dieser Bibliothek liegt auf häufig verwendeten Datenstrukturen. Die STL
unterscheidet zwischen sequentiellen und assoziativen Containern.


### Sequentielle Container (linear angeordnet):
- Listen (doppelt verkettet)
- Vektor (Arrays)
- Deques (Double Ended Queues)
- Stack (LIFO)
- Qeues (Warteschlange nach FIFO)
- Priority-Queues (Warteschlagen mit Prioritäten)
### Assoziative Container (Baumstruktur, Zugriff über Schlüssel):
- Sets (Suchen und Sortieren)
- Maps (Paare aus Objekt und Schlüssel)
- Bitsets (zur Manipulation von Bits)


Konzept: Container (z.B. Liste) stellen Iteratoren (abstrakte Zeiger) zu Verfügung und die Algorithmen
(z.B. suchen) benutzen diese


```c++

#include <iostrem> 
#include <list> 
using namespace std; 
  
class test 
 { 
 private:  
    int wert; 
 public: 
     test() 
     { 
         wert = 0; 
     } 
     test(int wert1) 
     { 
         wert = wert1; 
     } 
     int getWert() 
     { 
         return wert; 
     } 
     void setWert(int wert) 
     { 
         this->wert = wert; 
     } 
 }; 
 
int main() 
 { 
     list <test> liste(5); 
     list <test>::iterator iter; 
     test t1(77); 
     test t2(99); 
      
    for (iter = liste.begin(); iter != liste.end(); iter++) 
     { 
         iter->setWert(123); 
     } 
      
    liste.push_front(t1); 
     liste.push_back(t2); 
     liste.insert(liste.begin(),t2); 
      
    for(iter = liste.begin(); iter != liste.endl(); iter++) 
     { 
         cout << iter->getWert() << endl; 
     } 
     cout << endl; 
      
    liste.erase(liste.begin());
 
    for(iter = liste.begin(); iter != liste.end(); iter++) 
     { 
         cout << iter->getWert() << endl; 
     } 
      
    return 0; 
 } 

```

### Ausgaben:


99  //erste Schleife 

77
 
123
 
123
 
123
 
123
 
123

 
99 
 

<br>

77  //zweite Schleife 

123
 
123
 
123
 
123
 
123 

99
