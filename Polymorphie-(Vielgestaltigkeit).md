Objekte verschiedener Klassen reagieren auf den gleichen Methodenaufruf unterschiedlich. Erst zur Laufzeit eines Programmes wird die zum jeweiligen Objekt passende Methode ermittelt (late binding)

```c++
class Rennwagen
{
    virtual void bremsen() //late binding
    {
        geschwindigkeit -= 50;
    }
}


class F1Rennwagen : public Rennwagen
{
    virtual void bremsen() //late binding virtual in chilclass
                           // nicht notwendig aber sinnvoll da man sonst nicht erkennt ob late bindinh
    {
        geschwindigkeit -= 60;
    }
}

class TTMRennwagen : public Rennwagen
{
    virtual void bremsen() //late binding virtual in chilclass
                           // nicht notwendig aber sinnvoll da man sonst nicht erkennt ob late bindinh
    {
        geschwindigkeit -= 40;
    }
}

int main()
{
    Rennwagen* rennwagen;

    if (auswahl == 1)
      {
            rennwagen = new F1Rennwagen();
      }

    else if (auswahl == 2)
      {
            rennwagen = new TTMRennwagen(); //new operator bringt einen Zeiger auf das Objekt zurück
      }

      rennw->bremsen();
      *(&rennwagen).bremsen(); //Ohne virtual immer -50
                               //Mit virtual wird zur Laufzeit die
                               //Methode der entspr. Klasse ermittelt
                               // (-40 oder -60)
}
```