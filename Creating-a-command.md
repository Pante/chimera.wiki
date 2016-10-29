## Creating a command
The following is a basic "Hello World" implementation of a <a href = "https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/core/XMCommand">`XMCommand`</a>:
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

XMC contains two implementations of the Command class, <a href = "https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/core/XMCommand">`XMCommand`</a> and <a href = "https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/core/ConfigurableCommand">`ConfigurableCommand`</a>. `ConfigurableCommand` is a subclass of `XMCommand` and inherits its fields and behaviour. It contains additional configurable options that not all commands necessarily requires. It is strongly advised to extend `ConfigurableCommand` only when there is an explicit need for the additional fields and to extend XMCommand otherwise.

The following table summaries the differences between the two command implementations:

| Fields | `XMCommand` | `ConfigurableCommand` |
|--------|-----------|---------------------|
| Console allowed | Yes | Yes |
| Cooldown | No | Yes |
| Whitelisting & Blacklisting | No | Yes
