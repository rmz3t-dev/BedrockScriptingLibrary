## Interfaces
- `Tick` add action into world tick
```
RMZWorld.Tick((RMZWorld) => {
  ...
});
```

## Methods
- `RMZWorld`
```
SendMessage(Message)
  desc: Send message for all players
  ex: RMZWorld.SendMessage("Hello!");
```
- `RMZEntity`
```
GetOrig()
  desc: Get original entity object
  ex: RMZEntity.GetOrig().kill();
```
