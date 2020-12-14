## Command
At the moment, there is only one command:

`/customdisplay reload`
or
`/cd reload` - Reload the Plugin
## Permission
It is possible to configure your own permissions through the `Permission` directory: 
### Examples
```yaml
#customdisplay.permission.examplepermission
Action:
- Action[a=Particle-Remove;mark=%player_name%] ~onJoin
```


