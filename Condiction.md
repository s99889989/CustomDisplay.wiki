|Actions|Description|
| ------------------- | ------------------- |
|Health|Health volume|
|Location|Location|
|Compare|Compare|
|EntityType|Entity type|
|[EntityTypeList](https://github.com/s99889989/CustomDisplay/wiki/EntityTypeList)|List of entity types|
|Biome|Biome|
|Pose|The actions of creatures|
|World|In the world|
|Inventory|Judgments related to things on the body|
|Time|Time|
## Examples
```yaml
NameDisplayAttackMonster:
  Action:
  - Condition[entityTypeList=Monster]
  - Loop[onTime=NameDisplayAttackMonster-Time;period=40;duration=unlimited]
```
```yaml
NameDisplayAttackAnimal:
  Action:
  - Condition[entityTypeList=Animal]
  - Loop[onTime=NameDisplayAttackAnimal-Time;period=40;duration=unlimited]
```