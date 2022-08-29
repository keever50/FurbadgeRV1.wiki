Welcome to the FurbadgeRV1 wiki!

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
