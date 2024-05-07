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
- `command.execute()`
   - Parameters:
      - `command` : String
      - The command to be executed.
   - Returns:
      - Result of the command. Command success is not returned.
      - Integer (Number)
### StorageApi

### ServerApi
