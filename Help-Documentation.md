**Example Help Documentation from the Odin Demo**

```
This is a demo of the Odin-Commands NuGet package.
You can use this package to easily create command line applications that
automatically route command-line arguments to the correct command based on
customizable conventions.

ACTIONS
hello                   The proverbial 'hello world' application.

    --who               default value: World
                        Override who to say hello to. Defaults to 'World'.

help

    --action-name       default value:
                        The name of the action to provide help for.

time                    Display the current time

    --show-date         --no-show-date to negate
                        When true displays the current date.


To get help for actions
        help <action>


SUB COMMANDS
katas                   This command is intended for demonstration purposes.
                        It provides some katas which can be executed as
                        actions.
To get help for subcommands
        help <subcommand>
```