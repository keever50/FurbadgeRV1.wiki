## Program structure
```mermaid
graph TD;
    ./code.py-->./programs/;
    ./programs/-->menu.py;
```



## Library flow
```mermaid
classDiagram
battery <--> IOInterface
error --> IOInterface

battery --> error

error --> OLED

OLED <--> Hardware
IOInterface <--> Hardware
```
