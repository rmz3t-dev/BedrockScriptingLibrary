## Functions
- `static` can be called directly without creating a new object
- `non-static` called from an object. The object is provided by the
  interface, so there is no need to create it
- You cannot call a static method on an instance that has been created, You must call it directly from that class

## Interfaces
- `Tick(arg0: RMZWorld)` triggered by world tick
- `OnEnemyTakeDamage(arg0: RMZEntity)` triggered by an entity attacked by a player
```
RMZWorld.Tick((world) => {
  RMZWorld.SendMessage("Hello!);
  ...
});

RMZWorld.OnEnemyTakeDamage((entity) => {
  entity.GetOrig().kill();
  ...
});
```

## Methods
- `RMZWorld`
```
SendMessage(arg0: string) => void (static) - Send message for all players
```
- `RMZEntity`
```
GetOrig() => Entity (non-static) - Get original entity object
```
