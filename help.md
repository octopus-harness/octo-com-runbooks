Usage: $$help `[command]`
Args: [command]
Description: Show the help message, or details for one command
Category: help

**Without an argument**, discover all `.md` files in `./commands`, read their `Description` headers, and print this help message:

```text
`$$` commands: a message that begins with `$$` runs the matching command.

Usage: $$<command> [args]

Commands:
  $$<name>    <Description from commands/<name>.md>

Example: $$help $$commands

Manage commands with `com add <name>` and `com get <name>`. See COMMANDS.md.
```

**With an argument**, strip a leading `$$` from the argument and run `com get <arg>` (case-insensitive):

- If the command exists, print its instructions (the `com get <arg>` body) on its own.
- If it does not exist, reply with one line: `Unknown command: <arg>. Run $$commands to see what's available.`
