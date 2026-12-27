## Functions
- `static` can be called directly without creating a new object
- `non-static` called from an object. The object is provided by the
  interface, so there is no need to create it
- You cannot call a static method on an instance that has been created, You must call it directly from that class

## Interfaces
- `Tick(callback: (arg0: RMZWorld) => void)` triggered by world tick
- `OnEnemyTakeDamage(callback: (arg0: RMZEntity) => void)` triggered by an entity attacked by a player
```
RMZWorld.Tick((world) => {
  PrintLog("Hello!");
  ...
});

RMZWorld.OnEnemyTakeDamage((entity) => {
  entity.GetOrig().kill();
  ...
});
```

## Global Functions (Without class)
- `PrintLog(arg0: any) => void` `(static)` Print to gui or file log

## Methods `RMZWorld`
- `SendMessage(arg0: string) => void` `(static)` Send message for all players

## Methods `RMZEntity`
- `GetOrig() => Entity` `(non-static)` Get original entity object
