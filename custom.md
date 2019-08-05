**Usage:** `[prefix]custom <function> <command name> <command text>`

**Aliases:** 'cc'

**Functions:**

1. `add`: adds a new command. Requires both a command name (without the prefix) and the message to send when the command is called. 

2. `remove`: removes a command. Only requires the command name (without the prefix).

3. `edit`: edits a command already in the list. Requires both the command name and the new message.

4. `list`: lists all of the custom commands the bot currently has.

**Examples:**
* `s!cc add helloThere General Kenobi!`
* `s!cc edit helloThere You are a bold one!`
* `s!cc remove helloThere`
* `s!cc list`


