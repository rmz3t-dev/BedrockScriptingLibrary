## Including
- Download [BedrockScriptingLibrary.zip](https://modbay.org/user/rmzdev) here and extract into your `scripts` folders
- After extracting, add this code into your entry script `import { RMZWorld } from "./BedrockScriptingLibrary/rmz_api.js";`
- If you need, you can add more functions from rmz_api.js `PrintLog` `JsonStr` `RMZEntity`
- Supported `@minecraft/server` 2.2.0+
- Behavior pack folders
```
MyAddonsBP/
├── scripts/
│   ├── BedrockScriptingLibrary/
│   │   ├── rmz_api.js
│   │   └── LICENSE
│   └── main.js    < your entry script
└── manifest.json
```
- Behavior pack manifest (replace `<UUID 1>` and `<UUID 2>` with a **different** [random uuid](https://uuidtools.com/)), [manifest source](https://wiki.bedrock.dev/scripting/scripting-intro)
```json
{
    "format_version": 2,
    "header": {
        "name": "Bedrock Add-ons",
        "description": "Script API Template",
        "uuid": "<UUID 1>",
        "version": "1.0.0",
        "min_engine_version": [1, 21, 114]
    },
    "modules": [
        {
            "uuid": "<UUID 2>",
            "version": "1.0.0",
            "type": "script",
            "language": "javascript",
            // Your entry file; where Minecraft will read your code from.
            "entry": "scripts/main.js"
        }
    ],
    // Uncomment to use eval() and Function() inside your code (unrecommended), remove if not necessary
    // "capabilities": ["script_eval"],
    "dependencies": [
        {
            "module_name": "@minecraft/server",
            "version": "2.2.0"
        }
    ]
}
```

## Interfaces
- `OnScriptLoaded(callback: (World: RMZWorld) => void)` triggered before world loaded
- `OnWorldTicked(callback: (World: RMZWorld, WorldTime: number) => void)` triggered by world tick
- ~~`OnChatSend(callback: (Message: string) => void)` triggered before chat received~~ **UNTESTED**
- `OnEntitySpawn(callback: (Entity: RMZEntity, Cause: string) => void)` triggered after entity spawned
- `OnPlayerSpawn(callback: (Player: RMZEntity, FirstSpawn: boolean) => void)` triggered after player spawned
- `OnPlayerHealthChange(callback: (Player: RMZEntity, OldHPValue: number, NewHPValue: number) => void)` triggered after player health changed
- `OnPlayerTakeDamage(callback: (Player: RMZEntity, DamageFrom: RMZEntity | undefined, Cause: string, Damage: number) => void)` triggered after player hurt (fall, enemy attack, etc)
- `OnPlayerKilling(callback: (Player: RMZEntity, Entity: RMZEntity | undefined, Cause: string) => void)` triggered after player killing entity or other player
- `OnPlayerKilled(callback: (Player: RMZEntity, Entity: RMZEntity | undefined, Cause: string) => void)` triggered after player killed
- `OnEnemyTakeDamage(callback: (Entity: RMZEntity, Player: RMZEntity, Cause: string, Damage: number) => void)` triggered after entity hurt by player attack
- `OnEnemyKilling(callback: (Entity: RMZEntity, Player: RMZEntity, Cause: string) => void)` triggered after entity killing player
- `OnEnemyKilled(callback: (Entity: RMZEntity, Player: RMZEntity, Cause: string) => void)` triggered after entity killed by player
```js
import { PrintLog, RMZWorld } from "./BedrockScriptingLibrary/rmz_api.js"

RMZWorld.OnScriptLoaded((World) => {
    World.AddCommand("rmz:helloworld", "Say hello world", "Message sent to all players", (origin) => {
        RMZWorld.SendMessage("Hello World!");
        //...
    });
    //...
});

RMZWorld.OnWorldTicked((World, WorldTime) => {
    PrintLog(`Time of day: ${WorldTime}`);
    if (WorldTime == 18000) {
        RMZWorld.SendMessage("Good night!");
        //...
    }
    //...
});

RMZWorld.OnPlayerSpawn((Player, FirstSpawn) => {
    if (FirstSpawn) {
        Player.SendMessage("Hello World!");
        //...
    }
    //...
});
```

## Global Methods (Without class)
- `PrintLog(Message: any) => void` print to gui or file log
- `JsonStr(Data: any) => string` same as `JSON.stringify`

## Methods `RMZWorld`
- `GetOrig() => World` get original world object
- `AddCommand(Command: string, Description: string, SuccessMessage: string, callback: (origin: CustomCommandOrigin) => void) => void` register new slash commands

## Static Methods `RMZWorld`
- `SendMessage(Message: string) => void` send message for all players
- `RunCommand(Command: string) => void` run slash command directly
- `GetPrefs(Id: string) => string | number | boolean | Vector3 | undefined` get dynamic property
- `SetPrefs(Id: string, Value: string | number | boolean | Vector3) => void` set dynamic property
- `GetTime() => number` get world time 0 - 24000
- ~~`BanWord(Word: string) => void` add word to banned list~~ **UNTESTED**
- ~~`UnbanWord(Word: string) => void` remove word from banned list~~ **UNTESTED**

## Methods `RMZEntity`
- `GetOrig() => Entity` get original entity object
- `IsValid() => boolean` return `true` if entity is valid
- `IsHaveHealth() => boolean` return `true` if entity have health (mobs, hostile, etc)
- `IsPlayer() => boolean` return `true` if entity is player
- `GetId() => string` get entity type id (ex: minecraft:zombie)
- `GetDimensionId() => string` get entity dimension id (ex: minecraft:overworld)
- `Attack(Damage: number) => void` same as `applyDamage`
- `SendMessage(Message: string) => void` send message (only players)
- `SetMovement(Speed: number) => void` set entity movement speed
- `SetHealth(Health: number) => void` set entity health count
- `IsHaveEffect(EffectId: string) => boolean` return `true` if entity have effect
- `AddEffect(EffectId: string, Duration: number) => void` add effect to entity with duration (time in ticks)
- `RemoveEffect(EffectId: string) => void` remove effect from entity
- `AddItem(ItemId: string, Count: number) => void` add item to entity
- `IsHaveTag(Tag: string) => boolean` return `true` if entity have this tag
- `AddTag(Tag: string) => void` add tag to entity
- `RemoveTag(Tag: string) => void` remove tag from entity
- `RemoveFromWorld() => void` remove entity from world
- `Kill() => void` kill entity

## Rules for AI
1. Read this whole document before writing any code.
2. Use this library first. Use only functions, events, and methods
   listed here, with the exact names and parameters.
3. For anything outside this library (native objects from `GetOrig()`,
   `Cause` values, effect and item IDs), check the official Script API
   reference: https://learn.microsoft.com/minecraft/creator/scriptapi/
4. Match the `@minecraft/server` version in the manifest (2.2.0).
   Do not use beta-only APIs unless the user asks.
5. If you cannot open the link, say so. Do not present guesses as facts.
6. Do not use anything marked **UNTESTED**.
7. If something is not supported, say it is not.
