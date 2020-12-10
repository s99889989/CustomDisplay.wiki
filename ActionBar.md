Display a content in Action Bar (above the inventory)
## Attributes
|Attribute|Aliases|Description|Default|
| ------------------- | ------------------- | ------------------- | ------------------- |
|Function|FC|The holographic display function to be used|None|
## Examples
```yaml
- ActionBar[m=%player_health%/%player_max_health%,&player_health_proportion&,%mmocore_mana%/%mmocore_stat_max_mana%,&player_mana_proportion&]
```