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


### Löschen eines Elements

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