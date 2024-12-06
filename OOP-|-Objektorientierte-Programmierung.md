# Vererbung (Inheritance)

Klassen können von anderen Klassen abgeleitet werden und erben damit alle Eigenschaften und Methoden (protected, public) der Oberklasse.

Bsp.: RaceCar


![Flussdiagramme (2)](https://github.com/user-attachments/assets/f4ce47f4-4709-4a2d-9e28-255e4df90760)



```c++
//Datei: RaceCar.h

class RaceCar
{
    protected:        /*Von Außen nicht sichtbar für
                        abgeleitete Klassen sichtbar*/
        int speed;

    public:

        RaceCar()
        {
          speed = 0;
        }

        void accelerate(int speed)
        {
          this->speed += speed;
        }

        void brake()
        {
          speed -= 50;

          if (speed < 0)
          {
            speed = 0;
          }
        }

        int getSpeed() const // Zugriff auf Eigenschaft
        {
          return speed;
        }
};


class DTMRaceCar : public RaceCar //DTMRaceCar erbt von Rennwagen ab
{
    public:
  
    void brake()
    {
      speed -= 40;

      if (speed < 0)
      {
        speed = 0;
      }
    }
};


class F1RaceCar : public RaceCar //F1RaceCar erbt von Rennwagen ab
{
    public:
  
    void brake()
    {
      speed -= 40;

      if (speed < 0)
      {
        speed = 0;
      }
    }
};
```

´´´
c++
//Rennwagen.cpp/main.cpp

int main()
{
    DTMRaceCar *audi = new DTMRaceCar; //dyn. Instanzierung
    DTMRaceCar bmw;
    F1RaceCar redbull;
    F1RaceCar mercedes;

    (*audi).accelerate(250); //Warum Klammern? Operatoren Hierachi Punkt wird sonst als erstes ausgeführt.
                             //Auf Speicheradresse Methode aufrufen geht nicht -> Fehlermeldung, zuerst derefêrenzieren
    cout << "Audi auf " << (*audi).getSpeed() << "kmh beschleunigt" << endl;

    audi->brake();
    audi->brake();

    redbull.accelerate(200);

    redbull.brake();
    redbull.brake();

    cout << "redbull auf " << redbull.getSpeed() << "kmh abgebremst" << endl;

    delete audi;

    return 0;
}
```