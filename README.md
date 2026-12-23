# WindBot

WindBot is a C# duel bot for [YGOPro](https://github.com/salix5/ygopro). It is compatible with [YGOSharp](https://github.com/IceYGO/ygosharp) and [SRVPro](https://github.com/mycard/srvpro) servers.

## Usage

1. Build `WindBot.sln` with Visual Studio/MSBuild or Mono.
2. Place `cards.cdb` in the working directory or set `DbPath`.
3. Start a YGOPro host.
4. Run WindBot with options in `Key=Value` format, for example:
   ```text
   WindBot.exe Name=WindBot Deck=Blue-Eyes Host=127.0.0.1 Port=7911
   ```
5. The bot will connect to the host and start dueling.
6. Refer to `BotWrapper/bot.conf` or the `[Deck]` declarations of each file in `Game/AI/Decks` for available decks.

Contributor guidance for creating and modifying deck AIs is available in `AGENTS.md`.

## Options

- `Name`: The bot's nickname.
- `Deck`: The built-in deck AI to use. Leave this empty to select a random deck with the `Normal` level. Deck names are defined by the executors in `Game/AI/Decks`.
- `DeckFile`: Override the bot's deck with a custom `.ydk` file.
- `DeckCode`: Override the bot's deck with a Base64-encoded deck list. See [Overriding the deck](#overriding-the-deck) for the format.
- `Dialog`: A JSON file name in the `Dialogs` directory, such as `cirno.zh-CN`.
- `Host`: The host name or IP address of the YGOPro server.
- `Port`: The server port.
- `HostInfo`: The room password.
- `Version`: The protocol version WindBot reports when joining a YGOPro room. WindBot only supports the latest YGOPro protocol, and changing this value does not change how it parses packets.
- `Hand`: For testing your deck, forces the bot's rock-paper-scissors choice: `1` for Scissors, `2` for Rock, or `3` for Paper. The default is `0`, meaning random for most deck AIs.
- `Seed` sets the seed for all random choices made by WindBot. Use a nonzero signed 32-bit integer such as `Seed=42` for a repeatable sequence. The default, `0`, enables automatic seeding. In server mode, WindBot ignores this option on the command line and in configuration files. Do not give both bots in the same duel the same fixed seed. They may make identical rock-paper-scissors choices every round and tie indefinitely. Opposite seeds such as `42` and `-42` also produce the same sequence due to the limit of C# API.
- `GoFirst` makes the bot choose to go first whenever it has the choice. Set it to `True` to bypass the deck AI's decision. The default is `False`.
- `Chat`: Set to `False` to disable bot chat.
- `Debug`: Set to `True` to print detailed card-movement logs.
- `UsePreErrataEffects`: Set to `True` if the server uses pre-errata card effects.
- `Config`: Selects the user configuration file. This option is only read from the command line.
- `DbPath`: Lists candidate YGOPro database files. See the `Database paths` section below.

## Configuration

WindBot uses the first available value for each option in the following order.

1. **Command line.** Pass each option as a separate argument, as in `Name=WindBot Deck=Blue-Eyes`.
2. **User configuration.** WindBot reads `WindBot.user.conf` from the working directory unless you specify another file on the command line with `Config=path/to/file.conf`. Write one `Key=Value` pair per line. WindBot ignores blank lines and lines starting with `#`.
3. **Application configuration.** WindBot reads the XML `appSettings` section of `WindBot.exe.config`. Package maintainers can customize this file to match their distribution. Keep personal settings in the user configuration file because updates may overwrite `WindBot.exe.config`.

## Database paths

Separate database files in `DbPath` with semicolons. WindBot resolves relative paths from the working directory and uses the first existing file.

- **YGOPro** — The default `DbPath` value in `WindBot.exe.config` is `cards.cdb;../cards.cdb`. WindBot searches the working directory first, then the parent directory, which is typically the YGOPro installation directory.
- **YGOPro2** — To search the parent YGOPro2 directory's `cdb` folder, set `DbPath=cards.cdb;../cdb/cards.cdb` in `WindBot.user.conf`.

## Overriding the deck

`Deck` selects the AI. Each AI's executor typically specifies a default deck file built for its strategy. **Most users should set only `Deck` and leave `DeckFile` and `DeckCode` unset.**

Most executors only play cards they were explicitly programmed to use. They won't summon monsters or activate cards or effects they don't recognize. WindBot does not use the file name or contents of `DeckFile` to find a matching executor.

To change the cards the selected AI plays, set `DeckFile` or `DeckCode`. If both are set, `DeckCode` takes precedence. An invalid code causes deck loading to fail without falling back to a file.

### DeckFile

WindBot prepends `Decks/` only to bare file names. It resolves relative paths from the working directory and uses absolute paths directly. The examples below assume a working directory of `C:\WindBot`.

| Path type | Option | File WindBot opens |
| --- | --- | --- |
| Bare file name | `DeckFile=Custom.ydk` | `C:\WindBot\Decks\Custom.ydk` |
| Relative path containing `/` or `\` | `DeckFile=./Custom.ydk` | `C:\WindBot\Custom.ydk` |
| Absolute path | `DeckFile=D:\YGOPro\deck\Custom.ydk` | `D:\YGOPro\deck\Custom.ydk` |

WindBot appends `.ydk` if you omit it in any of these forms.

### DeckCode

Use standard Base64 to encode the binary YGOPro `UpdateDeck` payload. Omit the packet length and message ID. Write every value as a little-endian 32-bit signed integer in the following order.

| Field | Values |
| --- | --- |
| Main and extra deck count (`N`) | Total number of cards in both decks |
| Side deck count (`S`) | Number of side deck cards, or `0` for an empty side deck |
| Main and extra deck IDs | `N` card IDs, main deck first, then extra deck |
| Side deck IDs | `S` card IDs |

Repeat each card ID once per copy. The decoded payload must contain exactly `8 + 4 × (N + S)` bytes. As with a `.ydk` file, WindBot uses the local card database to identify extra deck cards and skips unknown IDs.

For a small encoding example, take one main deck card (`89631139`), one extra deck card (`23995346`) and one side deck card (`14558127`). Encoding the five integers `2, 1, 89631139, 23995346, 14558127` gives the following option.

```text
DeckCode=AgAAAAEAAACjqVcF0iNuAa8j3gA=
```

## Server mode

Server mode is not supported by default in salix5/windbot for security concern.
Check the `server` branch if you need server mode.

## Known issues

- WindBot does not read the effect text of its own cards. Most executors only summon or activate cards they are explicitly programmed to use. `DoEverythingExecutor` and `LuckyExecutor` try to use every card, but they cannot reliably decide when or how to play each one.
- WindBot only recognizes opposing cards it is explicitly programmed to handle. For other cards, it can only base its decisions on basic stats such as ATK.
- When a chain contains multiple activations that rely on preselected `AI.SelectCard` choices, a later activation may consume the wrong selection.

## TODO list

- Add and update deck AIs.
- Add linked-zone and non-linked-zone preferences to `AI.SelectPlace`.
- Add an `AI.SelectTribute` preselection interface.
- Keep the known-card enums up to date.
- Add more executors for commonly used cards.

## Included source code

### YGOSharp

[YGOSharp](https://github.com/IceYGO/ygosharp) is a C# server that hosts YGOPro duels using the `ocgcore` library. Upstream development has effectively stopped since March 2020.

WindBot acts as a YGOPro client and reuses selected parts of YGOSharp to communicate with duel servers and read card data. These sources have been substantially modified for WindBot.

- [YGOSharp.Network](YGOSharp.Network/) handles TCP connections, packet framing and protocol message types.
- [YGOSharp.OCGWrapper](YGOSharp.OCGWrapper/) loads card data from `cards.cdb` and provides card models.
- [YGOSharp.OCGWrapper.Enums](YGOSharp.OCGWrapper.Enums/) defines constants for duel messages, card properties and game state.

## Related projects

### BotWrapper

`BotWrapper` is a lightweight launcher for YGOPro's built-in bot mode. It converts the arguments supplied by YGOPro into WindBot options, supports random bot selection, and starts `WindBot.exe`.

`BotWrapper/bot.conf` is in the format that YGOPro expects for its bot mode. See the [bot.conf format and quoting rules](BotWrapper/README.md#botconf-format) when adding or editing bots.

### Template generator

The [WindBot template generator](https://mercury233.me/windbot/gen.html) creates a deck AI template from a YGOPro `.ydk` file.

### WindBot Arena

[WindBot Arena](https://github.com/mercury233/windbot-arena) is a self-hosted automated duel experimentation console for running regression tests, deck challenges, smoke tests, and win-rate rankings with WindBot.

## License

WindBot is distributed under the [MIT License](LICENSE). The included YGOSharp code is also [MIT-licensed](https://github.com/IceYGO/ygosharp/blob/master/LICENSE).
