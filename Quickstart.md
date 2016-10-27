### Requirements
* Java 8 and above
<br>
<br>
### Maven Artifact
```XML
  <dependency>
      <groupId>com.karusmc</groupId>
      <artifactId>XMC</artifactId>
      <version>1.0.0</version>
  </dependency>
```
<br>
<br>
### Javadocs
* https://pante.github.io/XMC-Toolkit/
<br>
<br>
### Extending the XMCommand class
```Java
public class AboutCommand extends XMCommand {
    
    private String information;
    
    
    public AboutCommand(Plugin owningPlugin, String name) {
        super(owningPlugin, name);
        information = getInformation(owningPlugin.getDescription());
    }
    
    
    private String getInformation(PluginDescriptionFile description) {
        return ChatColor.translateAlternateColorCodes('&', 
                "&6" + description.getName() 
                + "version: &c" + description.getVersion() 
                + "\n&6" + description.getDescription()
                + "\nAuthor(s): &c" + description.getAuthors().toString() 
                + "\n&6Source code & development resources: &c" + description.getWebsite());
    }
    
    
    @Override
    public void execute(CommandSender sender, String[] args) {
        if (canUse(this, sender) && args.length == 0) {
            sender.sendMessage(information);
            
        } else {
            sender.sendMessage(ChatColor.RED + getPermissionMessage());
        }
    }
  
}
```

More examples can be found [here](https://github.com/Pante/XMC-Toolkit/tree/master/src/main/java/com/karusmc/xmc/commands)
<br>
<br>
### Creating a commands.xml file
By default, the commands.xml replaces the commands section in the plugin.yml

The following creates defines a command with the name, "command" and a subcommand with the name "subcommand"
```XML
<?xml version = "1.0" encoding = "UTF-8"?>

<!-- Mandatory DTD needed to parse this document -->
<!DOCTYPE commands SYSTEM "commands.dtd">

<commands>
  <command name = "command">
    <meta aliases = "cmd, comm" description = "command description" usage = "example usage"/>
    <permission permission = "example.permission" message = "You do not have permission to use this command" allow-console = "true"/>
    
    <!-- 
    Commands can either have child commands defined by the element: <commands> 
    or be configurable as defined by the element: <configuration>.
    -->
    <commands>
      <command name = "subcommand">
        <meta aliases = "subcmd, subcomm" description = "command description" usage = "example usage"/>
        <permission permission = "example.permission" message = "You do not have permission to use this command" allow-console = "true"/>
      </command>
    </commands>

  </command>
</commands>
```
<br>
<br>
### Loading the commands.xml file
For simplicity, you can use the [CommandManager](https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/core/CommandManager) class as an entry point.

```Java
DispatcherCommand command = new DispatcherCommand(plugin, "command");
command.getCommands().put("subcommand", new ASubcommand(plugin, "subcommand");

CommandManager manager = new CommandManager(plugin);
manager.register(command);
manager.parse(new File(".../commands.xml"));
```


