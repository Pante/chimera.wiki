### Tell Command
**Partial command execution**
![Partial Command Execution](https://thumbs.gfycat.com/EverlastingFearlessKingfisher-size_restricted.gif)

**Full command execution**
![Full Command Execution](https://thumbs.gfycat.com/BlueDetailedKronosaurus-size_restricted.gif)

```Java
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
dispatcher.update(); // Only needed if we added "tell" after YourPlugin.onLoad() and YourPlugin.onEnable() has been called.
```

***
### 3D Tracer Command
![3D Coordiantes Selector](https://thumbs.gfycat.com/DeliriousGlisteningFly-size_restricted.gif)
```Java
var tracer = Literal.of("tracer").then(Argument.of("location", new Position3DType()));
```

***
### Hoverable Suggestions
![The meaning of life](https://thumbs.gfycat.com/VapidNastyAustraliansilkyterrier-size_restricted.gif)
```Java
var meaning = Literal.of("meaning_of_life").then(Argument.of("?", IntegerArgumentType.integer(30, 43))
                                                         .suggests((context, builder) -> builder.suggest(42, new LiteralMessage("The answer to life the universe and everything")).buildFuture()));
```

***
### Clientside Suggestions
![Clientside suggestions](https://thumbs.gfycat.com/AlertUntriedIsabellinewheatear-size_restricted.gif)
```Java
var clientside = Literal.of("clientside").then(Argument.of("entities", StringArgumentType.word()).suggests(ClientsideProvider.ENTITIES));
```

***
### Further Reference
* [Chimera javadocs](https://repo.karuslabs.com/repository/chimera/4.0.1-SNAPSHOT/commons/apidocs/index.html)
* [Brigadier javadocs](https://repo.karuslabs.com/repository/brigadier/)
* [Getting Started](https://github.com/Pante/Chimera/wiki/using-chimera-commands)
* [Creating custom `ArgumentType`s](https://github.com/Pante/Chimera/wiki/creating-custom-argumenttypes)
* [Creating commands using annotations](https://github.com/Pante/chimera/wiki/creating-commands-using-annotations)