#### Building a Command
Building a command using `Literal.Builder` and `Argument.Builder`can often be difficult to follow when building a complex command. Since `4.1.0`, commands can alternatively be declared using annotations. Using the annotations improves both readability and maintainability. In addition, the project bundles several annotation processors to ensure correctness.

This page will create the [tell command](https://github.com/Pante/Chimera/wiki/cookbook#tell-command) provided in the cookbook using annotations.

***
#### Declaring the tell command
Since all annotations have the same lexical scope as a class, it is recommended that each command is declared in a separate class.

```Java
public class TellCommand {
    
}
```

***
#### Creating a `Literal`
A `Literal` can be created from a `@Literal` annotation on either `TellCommand` or a method in `TellCommand`. A `@Literal` annotation on `TellCommand` will yield a `Literal` with no behaviour. Conversely, a `@Literal` annotation on a method will yield a `Literal` with the method as its behaviour.

An annotated method's must not be private or static. In addition, its signature must match either [`Command.run(CommandContext)`](https://repo.karuslabs.com/repository/brigadier/com/mojang/brigadier/Command.html#run(com.mojang.brigadier.context.CommandContext)) or [`Executable.execute(DefaultableContext)`](https://repo.karuslabs.com/repository/chimera/4.1.0/commons/apidocs/com/karuslabs/commons/command/Executable.html#execute(com.karuslabs.commons.command.DefaultableContext)).

A `namespace` is the path to a command, `namespace = {"foo", "bar"}` is equivalent to `/foo bar`. In addition, a `Literal` will be implicitly created for each name in a `namespace` that has not been explicitly declared. A class may not contain empty or duplicate `namespace`s.

```Java
import com.karuslabs.commons.command.DefaultableContext;
import com.karuslabs.commons.command.annotations.Literal;

public class TellCommand {
    
    @Literal(namespace = {"tell"}, aliases = "t")
    public void tell(DefaultableContext<CommandSender> context) {
        context.getSource().sendMessage("Hello darkness my old friend");
    }
    
}
```

***
#### Creating an `Argument`
An `Argument` can be created from an `@Argument` annotation. `@Argument` annotations follow the same conventions as `@Literal` annotations mentioned in the previous section.

In addition, an `@Argument` annotation contains two optional `type` and `suggestions` fields. Each field must be bound to an `ArgumentType` and `SuggestionProvider` annotated with `@Bind` respectively. The last name in the `namespace` of an `@Argument` is used if `type` is empty. No `SuggestionProvider` is bound if `suggestions` is empty. More information on binding fields is provided in the next section.

```Java
import com.karuslabs.commons.command.DefaultableContext;
import com.karuslabs.commons.command.annotations.Literal;

@Argument(namespace = {"tell", "players"})
public class TellCommand {
    
    @Argument(namespace = {"tell", "players", "message"}, type = "string", suggestions = "suggestions")
    public void send(DefaultableContext<CommandSender> context) {
        CommandSender sender = context.getSource();
        List<Player> recipents = context.getArgument("players", List.class);
        String entered = context.getArgument("message", String.class);
        
        recipents.forEach(p -> p.sendMessage(sender + " says: " + entered));
    }
    
}
```