Karus Commons provides an annotation and YAML hybrid command system with the best of both worlds that supports argument matching, completions, nested commands and localisation.

Similar to Spigot, the basis of this command system revolves around the [`Command`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Command.html) and [`CommandExecutor`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/CommandExecutor.html) classes. The contract between the two classes remain unchanged from their Spigot counterparts. [`Commands`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Commands.html) is a note-worthy class as it which serves as the entry point for this command system; from which `Command`s can be loaded from YAML files, annotations on `CommandExecutor`s resolved and `CommandExecutor`s registered. Access to the server's `CommandMap` is also provided to a certain degree through the [`ProxiedCommandMap`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/ProxiedCommandMap.html) class. 

Here, an example of bootstrapping the command system is provided, more information about the [annotation](#annotations) and [YAML syntax](#yaml-syntax) will be provided in the subsequent sections. 
 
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
Typically,  is  we are the most interested in the [`CommandExecutor`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/CommandExecutor.html) class as it allows us to define the behaviour which a command will exhibit. An [`Arguments`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/arguments/Arguments.html) instance is passed to the `CommandExecutor`, which provides both a shared [`Argument`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/arguments/Argument.html) instance that allows type conversion and a [`Matcher`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/arguments/Matcher.html) for argument matching. Arguments which are enclosed in `"` are treated as a single argument and the surrounding `"` removed. Additionally, a [`CommandSource`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/CommandSource.html) which decorates a `CommandSender` and exposes methods for sending localised messages is provided. Lastly, the method accepts a [`Context`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Context.html) which stores the invoking command and its parent. A command will recursively delegate execution to a child command if possible. Each `CommandExecutor` can also be bound to commands using the methods described in the subsequent sections on [annotations](#annotations) and [YAML syntax](#yaml-syntax). 

Here, an example of a teleport command is provided.
```Java
```

#### Flags
[`Flag`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Flag.html)s are an extension of `CommandExecutor`s and resemble command line flags. They can be thought of as meta-commands which act on the calling command's parent and return information about them. By default, several flags which support localisation are bundled along with the default [`Translation`](https://repo.karuslabs.com/repository/karus-commons-project/3.1.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Command.html#DEFAULT_TRANSLATION) and [file](https://github.com/Pante/Karus-Commons/blob/master/commons/src/main/resources/commands/commons-commands.yml). Translations should be included in the executing command; more information about which is provided in the subsequent sections. Each `Flag` can be bound to commands using the methods described in the subsequent sections on [annotation](#annotations) and [YAML syntax](#yaml-syntax) .

| Flag | Description |
| --- | --- |
| [ALIASES](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Flag.html#ALIASES) | Lists all aliases of a command |
| [DESCRIPTION](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Flag.html#DESCRIPTION) | Displays a description of a command |
| [HELP](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Flag.html#HELP) | List the description and usage of all child commands which the sender has permission to use |
<br/>

Here, an example of a debug flag is provided.
```Java

```

### Completions
Fundamentally, this [`Completion`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/completion/Completion.html) implementation has the same behaviour to its Spigot counterpart. The sole difference is that it can be used with any command line argument. A command will recursively delegate completion to a child command if possible; otherwise if there is only a single argument and the command has child commands, it returns the child commands which begin with the argument. If all else fails, it calls the `Completion` bound to it. A `CachedCompletion` implementation contains a list of all possible suggestions and return those that begin with a given argument. Each `Completion` can be bound to commands using the methods described in the subsequent sections on [annotations](#annotations) and [YAML syntax](#yaml-syntax). Listed below are the bundled `Completion`s. A `Command` uses the `PLAYER_NAMES` completion by default.

| Completion | Description |
| --- | --- |
| [NONE](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/completion/Completion.html#NONE) | Always returns an empty list |
| [PLAYER_NAMES](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/completion/Completion.html#PLAYER_NAMES) | Returns the names of online players which begin with a given argument |
| [WORLD_NAMES](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/completion/Completion.html#WORLD_NAMES) | Returns the names of loaded worlds which begin with a given argument |
<br/>

Here, as an example, the PLAYER_NAMES implementation is provided.
```Java
Completion PLAYER_NAMES = (sender, argument) -> {
    Predicate<Player> predicate;
    if (sender instanceof Player) {
        Player source = (Player) sender;
        predicate = player -> source.canSee(player) && player.getName().startsWith(argument);
        
    } else {
        predicate = player -> player.getName().startsWith(argument);
    }
    
    return sender.getServer().getOnlinePlayers().stream().filter(predicate).map(Player::getName).collect(toList());
};
```
 
### Annotations

### YAML Syntax
