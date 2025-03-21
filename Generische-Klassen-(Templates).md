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
