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

error --> OLEDDriver

OLEDDriver <--> Hardware
IOInterface <--> Hardware
```
