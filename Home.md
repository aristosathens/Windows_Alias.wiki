Welcome to the Windows_Cmd_Aliases wiki!

## Setup
Run Alias_Setup.bat

## Usage
-`alias <yourName> <yourCommand> <yourArguments>`: Adds a new alias for yourCommand with alias name yourName. Does some basic error checking, but it is up to the user to properly format yourCommand does. Will ask you before overwriting already existing aliases. yourName cannot be the name of an existing command. yourCommand _can_ be an existing alias.
-`alias delete <yourName>`: Removes alias with name yourName. 
-`alias special`: Use this tool to add a series of commands to a single alias. Think of it like creating a batch file. Also use this for commands that take special arguments or characters. For example, typing alias Add multi command or special alias: alias special")
	fmt.Println("-List all aliases: alias list")
	fmt.Println("-Display help: alias help")
