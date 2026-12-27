## Classes
- RMZWorld
```
const RMZWorld = new RMZWorld(World)
```
- RMZEntity
```
const RMZEntity = new RMZEntity(Entity)
```

## Interfaces
- RMZWorld
```
Tick - RMZWorld.Tick((RMZWorld) => { <your action> }) - Add action into world tick
```

## Methods
- RMZWorld
```
SendMessage(Message) - RMZWorld.SendMessage("Hello!") - Send message for all players
```
- RMZEntity
```
GetOrig() - RMZEntity.GetOrig().kill() - Get original entity object 
```
