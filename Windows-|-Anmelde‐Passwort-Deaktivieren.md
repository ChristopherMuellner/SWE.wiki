Windows + R -> netplwiz -> Benutzer


-> Haken weg machen


![image](https://github.com/user-attachments/assets/6cf1ca23-d406-4e96-bbb9-25627c541769)

**Wenn Option nicht vorhanden:**

[Windows + R ] -> regedit -> 

```cmd
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\PasswordLess\Device
```

Suchen Sie den Eintrag DevicePasswordLessBuildVersion.


-> Doppelklicken Sie darauf und setzen Sie den Wert auf 0.


Danach neustarten/neu anmelden 


