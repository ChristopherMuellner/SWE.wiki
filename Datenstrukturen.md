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

### Bsp Code mit Einfügen nach Marke sortiert:
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// Definition eines Knotens für die verkettete Liste
typedef struct Node {
    char marke[50];
    char modell[50];
    int baujahr;
    struct Node* next;
} Node;

// Funktionsprototypen
Node* erstelleNode(const char* marke, const char* modell, int baujahr);
void einfuegenSortiert(Node** head, const char* marke, const char* modell, int baujahr);
void druckeListe(Node* head);
void freigebenListe(Node* head);

int main() {
    Node* head = NULL;

    // Daten in die Liste einfügen (sortiert nach Marke)
    einfuegenSortiert(&head, "BMW", "X5", 2018);
    einfuegenSortiert(&head, "Audi", "A4", 2020);
    einfuegenSortiert(&head, "Volkswagen", "Golf", 2019);
    einfuegenSortiert(&head, "Mercedes", "C-Class", 2021);
    einfuegenSortiert(&head, "Audi", "Q7", 2017);

    // Liste ausgeben
    printf("Einfach verkettete Liste sortiert nach Marke:\n");
    druckeListe(head);

    // Speicher freigeben
    freigebenListe(head);

    return 0;
}

// Funktion zur Erstellung eines neuen Knotens
Node* erstelleNode(const char* marke, const char* modell, int baujahr) {
    Node* neuerNode = (Node*)malloc(sizeof(Node));
    if (neuerNode == NULL) {
        printf("Speicher konnte nicht zugewiesen werden.\n");
        exit(1);
    }
    strcpy(neuerNode->marke, marke);
    strcpy(neuerNode->modell, modell);
    neuerNode->baujahr = baujahr;
    neuerNode->next = NULL;
    return neuerNode;
}

// Funktion zum Einfügen eines neuen Knotens in die sortierte Liste
void einfuegenSortiert(Node** head, const char* marke, const char* modell, int baujahr) {
    Node* neuerNode = erstelleNode(marke, modell, baujahr);

    // Wenn die Liste leer ist oder der neue Knoten an den Anfang gehört
    if (*head == NULL || strcmp(marke, (*head)->marke) < 0) {
        neuerNode->next = *head;
        *head = neuerNode;
        return;
    }

    // Position finden, wo der neue Knoten eingefügt werden soll
    Node* current = *head;
    while (current->next != NULL && strcmp(current->next->marke, marke) <= 0) {
        current = current->next;
    }

    // Neuen Knoten einfügen
    neuerNode->next = current->next;
    current->next = neuerNode;
}

// Funktion, um die verkettete Liste auszugeben
void druckeListe(Node* head) {
    Node* current = head;
    while (current != NULL) {
        printf("Marke: %s, Modell: %s, Baujahr: %d\n",
               current->marke, current->modell, current->baujahr);
        current = current->next;
    }
}

// Funktion, um die verkettete Liste freizugeben
void freigebenListe(Node* head) {
    Node* current = head;
    while (current != NULL) {
        Node* temp = current;
        current = current->next;
        free(temp);
    }
}
```
#### Erklärung von einzelnen WICHTIGEN Dingen im Programm:

Doppelte Pointer nur dort verwenden wo die Liste verändert werden soll ansonsten ist es sinnlos und verursacht nur Fehlerquellen!<br>

int strcmp(const char *str1, const char *str2);<br>
Rückgabewerte von strcmp:<br>
`<`: Wenn str1 lexikografisch vor str2 liegt (z. B. "Audi" < "BMW").<br>
`=`: Wenn str1 und str2 gleich sind.<br>
`>`: Wenn str1 lexikografisch nach str2 liegt (z. B. "BMW" > "Audi").<br>


0: Die Strings sind gleich.<br>
Negativer Wert (z. B. -1): string1 kommt vor string2.<br>
Positiver Wert (z. B. 1): string1 kommt nach string2.<br>