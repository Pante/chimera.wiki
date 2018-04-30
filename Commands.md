Karus Commons provides an annotation and YAML hybrid command system with the best of both worlds that supports argument matching, completions, nested commands and localisation.

Similar to Spigot, the basis of this command system revolves around the [`Command`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Command.html) and [`CommandExecutor`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/CommandExecutor.html) classes which extends `org.bukkit.command.Command` and is almost identical to `org.bukkit.command.CommandExecutor` respectively. Likewise the contract between the two classes remain unchanged from their Spigot counterparts. Another note-worthy feature is the [`Commands`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Commands.html) class which serves as the entry point for this command system; from which `Command`s can be loaded from YAML files, annotations on `CommandExecutor`s resolved and `CommandExecutor`s registered. Access to the underlying `CommandMap` is also provided to a certain degree through the [`ProxiedCommandMap`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/ProxiedCommandMap.html) class. 

Here, an example of bootstrapping the command system is provided, more information about the annotations and YAML syntax will be provided in the subsequent sections. 
 
```java
public class ExampePlugin extends JavaPlugin {

    private Commands commands;

    @Override
    public void onEnable() {
        commands = new Commands(this, new References());
        commands.load("commands.yml"); // YAML file from which to load commands, relative to src/main/resources
        commands.register(new ExampleExecutor()); // Registers the executor to the "example" command
    }

}

@Namespace({"example"})
class ExampleExecutor implements CommandExecutor {
    // Implementation 
}
```

### CommandExecutors
Typically, the [`CommandExecutor`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/CommandExecutor.html) is the class which we are the most interested in as it allows us to define the behaviour which a command will exhibit. This implementation of `CommandExecutor` can be thought of as an enhanced version of `org.bukkit.command.CommandExecutor`; an [`Arguments`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/arguments/Arguments.html) class is passed in, which provides an [`Argument`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/arguments/Argument.html) class that allows type conversion and a [`Matcher`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/arguments/Matcher.html) for argument matching. In this command system, arguments which are enclosed in `"` are treated as a single argument and the surrounding `"` removed. Additionally, the `CommandSender` is decorated with a [`CommandSource`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/CommandSource.html) which exposes methods for sending localised messages. Furthermore, the method passes in a [`Context`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Context.html) which stores the command which invoked it. A command will always recursively delegate execution to a child command's `CommandExecutor` if possible. Each `CommandExecutor` can also be bound to commands using the methods described in the subsequent sections on [annotations](https://github.com/Pante/Karus-Commons/wiki/commands#annotations) and [YAML syntax](https://github.com/Pante/Karus-Commons/wiki/commands#yaml-syntax). 

A teleport command is provided below as an example. 
```Java
```

#### Flags
[`Flag`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Flag.html)s are an extension of `CommandExecutor`s and are reminiscent of command line flags. They can be thought of as meta-commands which act on their parent commands and return information about them. By default, several flags which support localisation are bundled along with the default [`Translation`](https://repo.karuslabs.com/repository/karus-commons-project/3.1.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Command.html#DEFAULT_TRANSLATION) and [file](https://github.com/Pante/Karus-Commons/blob/master/commons/src/main/resources/commands/commons-commands.yml). Translations should be included in the executing command; more information about which is provided in the subsequent sections. Each `Flag` can be bound to commands using the methods described in the subsequent sections on [annotation])(https://github.com/Pante/Karus-Commons/wiki/commands#annotations) and [YAML syntax](https://github.com/Pante/Karus-Commons/wiki/commands#yaml-syntax).

| Flag | Description |
| --- | --- |
| [Aliases](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Flag.html#ALIASES) | Lists all aliases for the command |
| [Description](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Flag.html#DESCRIPTION) | Displays a description of the command |
| [Help](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Flag.html#HELP) | Lists all child commands which the sender has permission to use along with the description and usage of the child command |

### Completions
Fundamentally, this implementation of `Completion` is equal to its Spigot counterpart with the method parameters being the sole difference. Both implementations fulfill the same purpose of suggesting tab completions for commands, this `Completion` however when used in conjunction with a `Command` can be extended for use with any command argument. A command will always delegate completion to a child command if possible; otherwise returns the child commands which begin with the argument if there is only a single argument and the command has child commands. If the aforementioned attempts are not possible, default to the `Completion` bound to it. A `CachedCompletion` implementation which contains a list of literal suggestions that returns a list of suggestions which starts with a given argument is available. Each `Completion` can be bound to commands using the methods described in the subsequent sections on [annotations](https://github.com/Pante/Karus-Commons/wiki/commands#annotations) and [YAML syntax](https://github.com/Pante/Karus-Commons/wiki/commands#yaml-syntax). Listed below are the `Completion`s which are bundled by default.

| Completion | Description |
| --- | --- |
| None | Always returns an empty list |
| Player Names | Returns a list of online player names which begin with a given argument |
| World Names | Returns a list of loaded world names which begin with a given argument |

 
### Annotations

### YAML Syntax
