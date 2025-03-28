![image](https://github.com/user-attachments/assets/0309946b-ef82-4ede-ba49-99076330b846)

```c++
template <class T> class stack  // formaler Parameter T
{
private:
    T stck[10];  // Stack vom Typ T
    int top;     // Index des nächsten freien Platzes
 
public:
    stack()
    {
        top = 0;
    }
 
    bool push(T elm); // Element am Stack ablegen
    T pop();          // Element vom Stack holen
    bool isEmpty()    // Abfrage ob Stack leer ist
    {
        return top == 0;
    }
};
```

```c++
template <class T> 
bool stack<T>::push(T elm)
{
    bool ok = false;  // Element am Stack ablegen
 
    if (top < 10)
    {
        stck[top] = elm;
        top++;
        ok = true;
    }
    return ok;
}
 
template <class T> 
T stack<T>::pop()  // Element vom Stack holen
{
    if (top > 0)
    {
        top--;
    }
    return stck[top];
}


template <class T> bool stack<T>::push(T elm)
{
    bool ok = false;  // Element am Stack ablegen
 
    if (top < 10)
    {
        stck[top] = elm;
        top++;
        ok = true;
    }

    return ok;
}


template <class T> T stack<T>::pop()  // Element vom Stack holen
{
    if (top > 0)
    {
        top--;
    }
    return stck[top];
}
```


Datei: punkt.h

```c++
#include <iostream>
#include <stack>

using namespace std;

class punkt {
    friend ostream& operator<<(ostream& s, const punkt& p);

private:
    int x, y; // Koordinaten

public:
    punkt() : x(0), y(0) {}

    void set(int px, int py) {
        x = px;
        y = py;
    }
};
```

```c++

ostream& operator<<(ostream& s, const punkt& p) {
    return s << "(" << p.x << "," << p.y << ")";
}

int main() {
    punkt pkt;
    int i;
    
    cout << "Test mit punkt" << endl;
    stack<punkt> pstack;

    for (i = 1; i <= 5; i++) {
        pkt.set(i, i);
        pstack.push(pkt);
        cout << "push " << pkt << endl;
    }

    while (!pstack.isEmpty()) {
        pkt = pstack.top();
        pstack.pop();
        cout << "pop: " << pkt << endl;
    }

    cout << endl;

    int i;
    
    stack<int> intStack;

    for (i = 1; i <= 5; i++) {
        intStack.push(i);
        cout << "push " << i << endl;
    }

    while (!intStack.isEmpty())
    {
        int number = intStack.pop();
        cout << "pop: " << number << endl;
    }

    cout << endl;
    return 0;
}

```

### Friend Keyword

Das friend-Keyword in diesem Kontext erlaubt der freien Funktion operator<<, auf die privaten Mitglieder der Klasse punkt zuzugreifen.
