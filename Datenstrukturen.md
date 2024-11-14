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

Du gehst bis ans Ende der Liste mit der Schleife. Lässt den next Pointer des neuen Elements auf NULL zeigen weil es das letzte Element wird.
Der next Pointer des letzten Elements indem du dich mit h am ende der schleife befindest lässt du auf das neue Element zeigen.

Die If überprüft ob die liste leer ist und wir diesen Case auch handeln. 

```c

if (start == NULL)
{
  start = p;
}

h = start;

while (h->next != NULL)
{
  h = h->next;
} 

h->next = p;
p->next = NULL;
```


### Löschen eines Elements

Der h Pointer (Hilfs-Pointer) muss auf das Element hinter dem das gelöscht werden soll zeigen, damit keine Lücke in der Liste entsteht.
wenn du das Element "ausgeschlossen" hast also das vorherige Element auf das nächste Zeigt kannst du das Element indem du dich befindest mit free einfach löschen.

```c
h->next = p->next;
free(p);
```

### Einfügen am Listenanfang

```c
typedef struct Node 
{
    int data;
    struct Node* next;
} Node;

int main() 
{
    Node* head = NULL; // Initialisierung der leeren Liste

    // Knoten für 10 erstellen und am Anfang einfügen
    Node* newNode1 = (Node*)malloc(sizeof(Node));
    if (newNode1 == NULL) {
        printf("Speicher konnte nicht zugewiesen werden.\n");
        return 1;
    }
    newNode1->data = 10;
    newNode1->next = head; // Neuer Knoten zeigt auf den aktuellen Kopf
    head = newNode1;       // Neuer Knoten wird das Kopf-Element
}
```