## Referenzen

...werden häufig als Paramter für Funktionen verwendet, damit werden Änderungen an einem Parameter ans aufrufende Programm zurückgegeben.

```c++
void other(int& number1, int& number2)
{
  number1 = number1 * 2;
  number2 = number1 + 10;
} 
```

Referenzen werden oft auch als return-Werte verwendet.

## Vergleich call by reference/pointer

```c
void testC(int* pointer) //C call by pointer
{
  *pointer = 17;
}
```

```c++
void testCpp(int& pointer) //C++ call by reference
{
  pointer = 17;
}
```

```cpp
int main()
{
  int number = 5;
  testC(&number);
  testCpp(number);
}
```


