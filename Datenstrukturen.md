# einfach verkettete Liste

Eine einfach verkettete Liste ist genauso eine Datenstruktur wie ein Array nur mit folgenden Unterschieden.

**Array:** 
Einem Array muss eine fixe Größe zugewiesen werden. wenn man weiß wo ein element liegt braucht man nur einen Zugriff. wenn nicht dann max so viele wie das Array groß ist.
Die Elemente eines Arrays sind im Speicher nacheinander abgeglegt

**einfach verkettete Liste**
Die Elemente sind irgendwo im Speicher abgelegt und ein Pointer meistens next zeigt auf das nächste Element der Liste.
Die Größe ist variabel (Man kann immer Elemente hinzufügen oder löschen)
Man braucht max n Speicherzugriffe. Wenn der START Pointer verloren geht ist die Liste im Speicher verloren

### Einfügen am Ende der Liste




```c
while (h->next != NULL)
{
  h = h->next;
} 

h->next = p;
p->next = NULL;
```
