Help can be emitted from Odin CLI's by executing the CLI without arguments.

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

As `Help` is a built-in action on `Command`, you can also get help for specific SubCommands or Actions.

**Odin.Demo.exe help katas**

```
This command is intended for demonstration purposes. It provides some katas
which can be executed as actions.

default action: fizz-buzz

ACTIONS
fizz-buzz*              If <input> is a multiple of 3, emit 'Fizz'.If it is
                        a multiple of 5, emit 'Buzz'.If it is a multiple of
                        3 and 5, emit 'FizzBuzz'.Otherwise, emit <input>.

    --input             aliases: -i


help

    --action-name       default value:
                        The name of the action to provide help for.

prime-factors           Emit the prime factors of <input>.

    --input


To get help for actions
        katas help <action>
```