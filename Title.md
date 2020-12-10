Display a content in Title and Subtitle (Middle Screen)
## Attributes
|Attribute|Aliases|Description|Default|
| ------------------- | ------------------- | ------------------- | ------------------- |
|title||Title content|None|
|subtitle||Subtitle content|None|
|fadeIn||Title fade-in time, in tick|10|
|duration||Title stay/display duration, in ticks|70|
|fadeOut||Title fade-out time, in ticks|20|
## Examples
### Simple
```yaml
TitleHealthDisplay:
  Action:
  - Loop[onTime=TitleHealthDisplay-Time;period=20;duration=unlimited]
```
### Complex
```yaml
TitleHealthDisplay-Time:
  Action:
  - Condition[Compare=&player_health_10&<3]
  - Title[title=§0;subtitle=§0䁾;fadeIn=1;duration=5;fadeOut=1]
  - Sound[sound=heartbeatin;pitch=1;volume=1;category=PLAYERS]
  - Delay 5
  - Title[title=§4;subtitle=§4䁾;fadeIn=1;duration=5;fadeOut=1]
  - Sound[sound=heartbeatout;pitch=1;volume=1;category=PLAYERS]
```