Karus Commons provides an annotation and YAML hybrid command system with the best of both worlds that supports argument matching, completions, nested commands and localisation.

Similar to Spigot, the basis of this command system revolves around the [`Command`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Command.html) and [`CommandExecutor`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/CommandExecutor.html) classes which extends `org.bukkit.command.Command` and is almost identical to `org.bukkit.command.CommandExecutor` respectively. Likewise the contract between the two classes remain unchanged from their Spigot counterparts. Another note-worthy feature is the [`Commands`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/Commands.html) class which serves as the entry point for this command system; from which `Command`s can be loaded from YAML files, annotations on `CommandExecutor`s resolved and `CommandExecutor`s registered. Access to the underlying `CommandMap` is also provided to a certain degree through the [`ProxiedCommandMap`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/ProxiedCommandMap.html) class. 

Here an example of bootstrapping the command system is provided, more information about the annotations and commands.yml syntax will be provided in the subsequent sections. 
 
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

### Completions

### Annotations

### YAML Syntax
