## Functions
- `static` can be called directly without creating a new object
- `non-static` called from an object. The object is provided by the
  interface, so there is no need to create it
- You cannot call a static method on an instance that has been created, You must call it directly from that class

## Interfaces
- `Tick(RMZWorld)` triggered by world tick
- `OnEnemyTakeDamage(RMZEntity)` triggered by an entity attacked by a player
```
RMZWorld.Tick((world) => {
  ...
});

RMZWorld.OnEnemyTakeDamage((entity) => {
  ...
});
```

## Methods
- `RMZWorld`
```
SendMessage(Message) - static
  desc: Send message for all players
  ex: RMZWorld.SendMessage("Hello!");
```
- `RMZEntity`
```
GetOrig() - non-static
  desc: Get original entity object
  ex: entity.GetOrig().kill();
```
