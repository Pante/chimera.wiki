### Overview

This guide provides a walkthrough of creating a `/tell` command using Chimera's imperative style. If you prefer to use annotations, please view [Creating Commands Using Annotations](https://github.com/Pante/Chimera/wiki/creating-commands-using-annotations) instead. 

The _/tell_ command allows one player to send a message to one or many other players. It's syntax is `/tell <player | players> <message>`. The command also has an alias, _/t_. Suggestions are provided for each argument. For `<player | players>`, it's the names of visible online players and for `<message`>, it's _Hello World!_. Lastly, should no arguments be provided, the message, _Hello darkness my old friend_ will be displayed.

***
### Creating the _/tell_ command

In Chimera, a command is represented by either a `Literal` or `LiteralCommandNode`. Both can contain any number of arguments or child commands. It is recommended to use `Literal`; a subclass of `LiteralCommandNode` that may contain aliases and optional children instead.

A `Literal` can be created using a builder via `Literal.of(name)` or `Literal.<CommandSender>builder(name)`.

```Java
import com.karuslabs.commons.command.tree.nodes.Literal;

Literal<CommandSender> tell = Literal.of("tell").alias("t")
                                     .then(arguments) // covered in the next section
                                     .build();
```

***
### Creating the _/tell_ command arguments

In Chimera, an argument is represented by either a `Argument` or `ArgumentCommandNode`. Both contain an `ArgumentType` used to resolve a `String` to a type and optionally a `SuggestionProvider` to provide completion suggestions. It is recommended to use `Argument`; a subclass of `ArgumentCommandNode`.

An `Argument` can be created using a builder via `Argument.of(name, type)` or `Argument.<CommandSender>builder(name, type)`.

`<player | players>`:
```Java
import com.karuslabs.commons.command.tree.nodes.Argument;
import com.karuslabs.commons.command.types.PlayersType;

// Inbuilt players type provided by Chimera
Argument.Builder<CommandSender, List<Player>> players = Argument.of("players", new PlayersType()); 
```

`<message>`:
```Java
import com.karuslabs.commons.command.tree.nodes.Argument;
import com.mojang.brigadier.arguments.StringArgumentType;

// Inbuilt string type provided by Mojang
Argument.Builder<CommandSender, String> message = Argument.of("message", StringArgumentType.string()) 
                                                          .suggests((c, builder) -> builder
                                                              .suggest("\"Hello World!\"").buildFuture()
                                                           );
```

Chaining the arguments:
```Java
Argument<CommandSender, List<Player>> arguments = players.then(message).build(); // Chains player and message
```

***
### Adding behaviour

Until now, nothing will happen when the _/tell_ command is executed since it does not have any behaviour. 

To define a command's behaviour, either an `Executable<T>` or `Command<T>` is used. It is recommended to use an `Executable<T>`; a subtype of `Command<T>` that allows optional arguments and automatically returns an integer code indicating success.

Both a `Literal` and `Argument` may contain an `Executable<T>`. The last command or argument in a chain will always be executed. Given _/tell PlayerName "a message"_, the `Executable<T>` bound to the `Argument` that represents `<message>` will be executed.

Editing the `Literal` in the previous section yields:
```Java
import com.karuslabs.commons.command.Executable;
        

Literal<CommandSender> tell = Literal.of("tell").alias("t")
                                     // Add the following
                                     .executes(context -> 
                                        context.getSource().sendMessage("Hello darkness my old friend")) 
                                     .then(message)
                                     .build();
```

Editing the `Argument` that represents <message> in the previous section yields:
```Java
Argument.Builder<CommandSender, String> message = Argument.of("message", StringArgumentType.string())
                                                          .executes(context -> { // <-- Add this
                                                              CommandSender sender = context.getSource();
                                                              List<Player> recipents = context.getArgument("players", List.class);
                                                              String entered = context.getArgument("message", String.class);   
                                                              
                                                              recipents.forEach(p -> p.sendMessage(sender + " says: " + entered));
                                                           })
                                                          .suggests((context, builder) -> builder.suggest("\"Hello World!\"").buildFuture());
```

***
### Registering the command

The last step after creating the command is to register it with a `Dispatcher`. A `Dispatcher` is the entry point of the framework with which commands are registered.

Commands not registered in `JavaPlugin.onLoad()` or `JavaPlugin.onEnable()` will only be available after `Dispatcher.update()` is called.

```Java
import com.karuslabs.commons.command.Dispatcher;

Dispatcher dispatcher = Dispatcher.of(yourPlugin);
dispatcher.getRoot().addChild(tell);
// Only needed if called outside JavaPlugin.onLoad() or JavaPlugin.onEnable()
dispatcher.update(); 
```

***
### Putting it all together

In the end, the _/tell_ command assembled from the previous sections would look like:

```Java
import com.karuslabs.commons.command.Dispatcher;
import com.karuslabs.commons.command.Executable;
import com.karuslabs.commons.command.tree.nodes.Literal;
import com.karuslabs.commons.command.tree.nodes.Argument;
import com.karuslabs.commons.command.types.PlayersType;
import com.mojang.brigadier.arguments.StringArgumentType;        
            
Argument.Builder<CommandSender, List<Player>> players = Argument.of("players", new PlayersType()); // Inbuilt players type provided by Chimera
Argument.Builder<CommandSender, String> message = Argument.of("message", StringArgumentType.string()) // Inbuilt string type provided by Mojang
                                                          .executes(context -> { 
                                                              CommandSender sender = context.getSource();
                                                              List<Player> recipents = context.getArgument("players", List.class);
                                                              String entered = context.getArgument("message", String.class);   
                                                              
                                                              recipents.forEach(p -> p.sendMessage(sender.getName() + " says: " + entered));
                                                           })
                                                          .suggests((context, builder) -> builder.suggest("\"Hello World!\"").buildFuture());
        
Argument<CommandSender, List<Player>> arguments = players.then(message).build();

Literal<CommandSender> tell = Literal.of("tell").alias("t")
                                     .executes(context -> context.getSource().sendMessage("Hello darkness my old friend"))
                                     .then(arguments)
                                     .build();

Dispatcher dispatcher = Dispatcher.of(yourPlugin);
dispatcher.getRoot().addChild(tell);
// Only needed if called outside JavaPlugin.onLoad() or JavaPlugin.onEnable()
dispatcher.update();
```
<br>

Entering _/tell_ in-game yields:
<br>

![Partial Command Execution](https://thumbs.gfycat.com/EverlastingFearlessKingfisher-size_restricted.gif)

Entering _/tell "@r, PanteLegacy" "Hello World!"_ in-game yields:
<br>

![Full Command Execution](https://thumbs.gfycat.com/BlueDetailedKronosaurus-size_restricted.gif)

***
### What's next?
* [Chimera javadocs](https://repo.karuslabs.com/repository/chimera/4.5.0/commons/apidocs/index.html)
* [Brigadier javadocs](https://repo.karuslabs.com/repository/brigadier/).
* [Creating custom `ArgumentType`s](https://github.com/Pante/Chimera/wiki/creating-custom-argumenttypes).
* [Creating commands using annotations](https://github.com/Pante/Chimera/wiki/creating-commands-using-annotations)
* [Cookbook](https://github.com/Pante/chimera/wiki/cookbook)