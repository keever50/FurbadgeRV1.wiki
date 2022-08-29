## Program structure
```mermaid
graph TD;
    ./code.py-->./programs/;
    ./programs/-->menu.py;
```



## Libraries
```mermaid
graph TD;
battery-->IOInterface;
error-->IOInterface;

battery-->error;

error-->OLED;

OLED-->Hardware;
IOInterface-->Hardware;
```
