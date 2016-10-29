## Contents
<ul>
  <li> <a href = "#Getting Binaries">Getting Binaries</a>
  <li> <a href = "#Hello World!">"Hello World!"</a>
</ul>

## Getting Binaries
Binaries can be downloaded from the releases tab. XMC should be maven-shaded into the plug-in jar. Requires Java 8 and above.

Example for Maven:
```XML
<dependency>
    <groupId>com.karusmc</groupId>
    <artifactId>XMC</atrifactId>
    <scope>compile</scope>
    <version>1.0.0</version>
<dependency>
```

Example for Gradle:
```XML
compile group: 'com.karusmc', name: 'XMC', version: '1.0.0'
```

## Hello World!
The simplest way of using XMC is as follows:

Creating the `HelloWorldCommand`:
```Java
public class HelloWorldCommand extends XMCommand {
    
    public HelloWorldCommand(Plugin plugin, String name) {
        super(plugin, name);
    }

    @Override
    public void execute(CommandSender sender, String[] args) {
        sender.sendMessage("Hello World!");
    }
}
```
Writing the `commands.xml` document:
```XML
<?xml version = "1.0" encoding = "UTF-8"?>
<!DOCTYPE commands SYSTEM "commands.dtd">
<commands>
    <command name = "command">
        <meta aliases = "cmd, com" description = "This is a description" usage = "example usage"/>
        <permission permission = "command.permission" message = "A permission message" allow-console = "true"/>    
    </command>
</commands>
```
Loading `HelloWorldCommand` from the `commands.xml` document:
```Java
@Override
public void onEnable() {
    CommandManager manager = new CommandManager(this);
    manager.register(new XMCommand(this, "command");
    manager.loadCommands(new File(getClass().getClassLoader().getResource("path/to/commands.xml").getPath()));
}
```