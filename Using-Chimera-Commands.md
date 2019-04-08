#### Getting a Dispatcher
A `Dispatcher` is the entry point of the command framework that is used to register commands.
```Java
import com.karuslabs.commons.command.Dispatcher;

Dispatcher dispatcher = Dispatcher.of(yourPlugin);
```

***
#### Creating a Command
A command can be either a `Literal` (recommended) or `LiteralCommandNode`. Both represent a literal command that can contain any number of subcommands and arguments. For brevity sake, only `Literal` is used in the example below.

`Literal` is a Chimera exclusive `LiteralCommandNode` subclass that supports aliases, optional child commands and modification of otherwise non-modifiable fields.

A `Literal` can be built using a builder created using either `Literal.of(name)` or the more verbose `Literal.<?>builder(name)`.
```Java
import com.karuslabs.commons.command.tree.nodes.Literal;

Literal<CommandSender> tell = Literal.of("tell").alias("t")
                                     .then(player); // player is an argument, covered in the next section
                                     .build();

Literal<CommandSender> tell = Literal.<CommandSender>builder("tell").alias("t")
                                     .then(player); // player is an argument, covered in the next section
                                     .build();
```
#### Creating an argument
An argument can be either an `Argument` (recommended) or `ArgumentCommandNode`. Both represent a variable argument that can be parsed into a type based on its `ArgumentType`. In this example, we will create two arguments that each use a different inbuilt `ArgumentType`. For brevity sake, only `Argument` is used in the example below.

***
#### Adding behaviour to a command and argument