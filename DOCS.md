## Functions
- `static` can be called directly without creating a new object ~~`const ... = new ...(..);`~~
- `non-static` must be called through a valid new object `const ... = new ...(args);` `args` must be valid
- You cannot call a static method on an instance that has been created, You must call it directly from that class

## Interfaces
- `Tick` triggered by world tick
- `OnEnemyTakeDamage` triggered by an entity attacked by a player
```
RMZWorld.Tick((RMZWorld) => {
  ...
});

RMZWorld.OnEnemyTakeDamage((RMZEntity) => {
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
  ex: RMZEntity.GetOrig().kill();
```
