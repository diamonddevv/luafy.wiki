# Luafy Documentation
_this is a work in progress!_

## Quick Start
Luafy loads scripts with the `.lua` extension.
Luafy requires scripts to be placed at `data/<namespace>/lua_scripts`. Any `.lua` script will be loaded.

### Command 
- `/lua` : Root
    - `lua list` : Prints the Identifiers of every loaded script, plus the number of scripts 

   - `lua execute <script: string>` : Executes the script at `script`

### Identifier Format
`<datapack namespace>:<path from lua_scripts folder>`

## Luafy APIs
### CommandApi
This API allows commands to be executed. The Commmand Source used is determined using the same logic as `/function`, using the source used to execute `/lua` as a base.

- `command.execute()`
   - Parameters:
      - `command` : String
         - The command to be executed.
   - Returns:
      - Result of the command. Command success is not returned.
      - Integer (Number)

### StorageApi
This API interfaces with Data Storage; In vanilla Minecraft this can be queried using `/data get storage <storage: identifier>`. Data Storages hold an NBT value that is stored persistently in the World files. This makes this useful for storing "global" variables that can be accessed anywhere, as well as data serialization.

- `storage.read()`
   - Parameters:
      - `storage` : String
         - The storage identifier to be read from.
      - `address` : String
         - The key in the storage NBT to read from
      - `type` : String
         - The type of data to read. See [Explicit Data Types](https://github.com/diamonddevv/luafy/wiki/Documentation#explicit-data-types)
   - Returns:
      - Data from the data storage.
      - Value (The type is defined by the `type` parameter) Since Lua has no concept of arrays, these are (currently) not supported.

- `storage.read_implicit()`
   - Parameters:
      - `storage` : String
         - The storage identifier to be read from.
      - `address` : String
         - The key in the storage NBT to read from
   - Returns:
      - Data from the data storage.
      - Value (The type is automatically detected) Since Lua has no concept of arrays, these are (currently) not supported.
   - It is **STRONGLY** recommended to prefer `storage.read()` over this. `storage.read()` does not require the mod to determine the type of the value returned and you are more likely to get consistent types returned and, the type you actually want. For example, in NBT a Boolean is not stored as `true` or `false`, it as stored as a `byte` of either `1b` or `0b` respectively.

- `storage.write()`
   - Parameters:
      - `storage` : String
         - The storage identifier to be read from.
      - `address` : String
         - The key in the storage NBT to read from
      - `data` : Value
         - The data to write. Can be any type. Tables are serialized to NBT as an object.
   - Returns:
      - Data from the data storage.
      - Value (The type is defined by the `type` parameter)

- `storage.has()`
   - Parameters:
      - `storage` : String
         - The storage identifier to be read from.
      - `address` : String
         - The key in the storage NBT to read from
   - Returns:
      - `true` if the storage has a value at `address`
      - Boolean

### ServerApi
- `server.get_player_names()`
   - Parameters:
      - None
   - Returns:
      - Non-Indexed Table containing the usernames of all players currently in the server.
      - Table

- `server.get_source_name()`
   - Parameters:
      - None
   - Returns:
      - Name of the source that execute this script. This is: the name of the entity that ran `/lua`, or "Server" if it was ran by the server.
      - String

- `server.get_player_name_from_uuid()`
   - Parameters:
      - `uuid` : String
         - The UUID to get the Player Name of
   - Returns:
      - The username of the player with this UUID. Returns `nil` if no player is found with this UUID. **The player must be online on the server.**
      - String

- `server.get_source_uuid()`
   - Parameters:
      - None
   - Returns:
      - The UUID of the Entity that executed `/lua`. If no entity is found (i.e. the command was executed by the server) then `nil` is returned.
      - String

- `server.get_online_player_uuids()`
   - Parameters:
      - None
   - Returns:
      - Non-Indexed Table containing the UUIDs of all players currently in the server.
      - Table

## Explicit Data Types
Some functions require data types to be passed into them as strings (`storage.read()`). These are the valid values for these parameters:

| Parameter | Lua Type | Additional Note |
| --------- | -------- | --------------- |
| `STR`  | String | 
| `NUM` | Number   |
| `BOOL`    | Boolean |
| `OBJ`    | Table | Tables within tables are also deserialized.