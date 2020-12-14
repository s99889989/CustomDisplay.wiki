It is possible to change the EntityTypeList through the `Character/System/EntityTypeList.yml` directory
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