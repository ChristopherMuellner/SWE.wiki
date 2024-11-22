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