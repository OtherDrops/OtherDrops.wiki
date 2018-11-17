The `command:` action allows you to perform a command - all variables as per "message" are accepted (eg. %p, %v, etc). Enclose commands with quotation marks. To run multiple commands, use brackets and commas. Alias is `commands:`. 
Use the following command prefixes:

| Prefix | Run as... | Send resulting messages to... |
|--------|-----------|-------------------------------|
/  |  Player   | Player
/!  |  Player  |  Console
/*  |  Player (OP override)  |  Player
/!*  |  Player (OP override)  |  Console
/$   | Console  |  Player
/!$   | Console  |  Console

Example:
```/!$case givekey %p premium 1```