## Functions
- `static` can be called directly without creating a new object
- `non-static` called from an object. The object is provided by the
  interface, so there is no need to create it
- You cannot call a static method on an instance that has been created, You must call it directly from that class

## Interfaces
- `OnScriptLoaded(callback: (World: RMZWorld) => void)` triggered before world loaded
- `OnWorldTicked(callback: (World: RMZWorld, WorldTime: number) => void)` triggered by world tick
- `OnChatSend(callback: (Message: string) => void)` triggered before chat received
- `OnEntitySpawn(callback: (Entity: RMZEntity, Cause: string) => void)` triggered after entity spawned
- `OnPlayerSpawn(callback: (Player: RMZEntity, FirstSpawn: boolean) => void)` triggered after player spawned
- `OnPlayerHealthChange(callback: (Player: RMZEntity, OldHPValue: number, NewHPValue: number) => void)` triggered after player health changed
- `OnPlayerTakeDamage(callback: (Player: RMZEntity, DamageFrom: RMZEntity | undefined, Cause: string, Damage: number) => void)` triggered after player hurt (fall, enemy attack, etc)
- `OnPlayerKilling(callback: (Player: RMZEntity, Entity: RMZEntity | undefined, Cause: string) => void)` triggered after player killing entity or other player
- `OnPlayerKilled(callback: (Player: RMZEntity, Entity: RMZEntity | undefined, Cause: string) => void)` triggered after player killed
- `OnEnemyTakeDamage(callback: (Entity: RMZEntity, Player: RMZEntity, Cause: string, Damage: number) => void)` triggered after entity hurt by player attack
- `OnEnemyKilling(callback: (Entity: RMZEntity, Player: RMZEntity, Cause: string) => void)` triggered after entity killing player
- `OnEnemyKilled(callback: (Entity: RMZEntity, Player: RMZEntity, Cause: string) => void)` triggered after entity killed by player
```
RMZWorld.OnWorldTicked((World, WorldTime) => {
  PrintLog(WorldTime);
  ...
});

RMZWorld.OnEnemyTakeDamage((entity) => {
  entity.GetOrig().kill();
  ...
});
```

## Global Functions (Without class)
- `PrintLog(Message: any) => void` print to gui or file log
- `JsonStr(Data: any) => string` same as `JSON.stringify`

## Methods `RMZWorld`
- `GetOrig() => World` `(non-static)` get original world object
- `SendMessage(Message: string) => void` `(static)` send message for all players
- `RunCommand(Command: string) => void` `(static)` run slash command directly
- `GetPrefs(Id: string) => string | number | boolean | Vector3 | undefined` `(static)` get dynamic property
- `SetPrefs(Id: string, Value: string | number | boolean | Vector3) => void` `(static)` set dynamic property
- `GetTime() => number` `(static)` get world time 0 - 24000
- ~~`BanWord(Word: string) => void` `(static)` add word to banned list~~ **UNTESTED**
- ~~`UnbanWord(Word: string) => void` `(static)` remove word from banned list~~ **UNTESTED**
- `AddCommand(Command: string, Description: string, SuccessMessage: string, callback: (origin: CustomCommandOrigin) => void) => void` `(static)` register new slash commands

## Methods `RMZEntity`
- `GetOrig() => Entity` `(non-static)` get original entity object
