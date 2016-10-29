<p align="center">
  <img src = "http://i.imgur.com/ChzwBto.jpg"/>
</p>
<br>
<ul>
  <li> <a href = "#What is XMC?">What is XMC?</a>
  <li> <a href = "#What is XMC for?">What is XMC used for?</a>
  <li> <a href = "#What problems does XMC solve?">What problems does XMC solve?</a>
</ul>

## What is XMC?
Boilerplate code is oftentimes the bane of maintainability in projects. XMC is a lightweight XML based command toolkit for Spigot that helps reduce the amount of boilerplate code by implementing commonly used concepts and operations so you do not have to. XMC does this by abstracting and extending portions of Spigot's command API that are felt to be bloated or have room for improvement.

**History of XMC**
<br>
<br>
XMC evolved out of a need for a command toolkit that was lightweight and simple yet versatile enough for complex use cases. Work on XMC's precursor <a href = "https://github.com/Pante/CommandWork/">CommandWork</a> first started during May 2016 and has gone through multiple rewrites before taking on its final form today.

## What is XMC for?
XMC offers the following key features:
<ul>
  <li> A facade which acts as an entry point for the toolkit
  <li> A proxy for the server's internal CommandMap implementation
  <li> Event listening interface for command registration and unregistration
  <li> Support for command tree structures (subcommands)
  <li> XML Document based command declaration and configuration
  <li> Highly configurable base command that provides optional features
  <li> Bundled commands commonly used
</ul>

## What problems does XMC solve?
Plug-ins oftentimes have a excess of boilerplate, a sizable portion of which arises from creating and managing commands.
Boilerplate code often become an unmaintainable mess which requires an unjustified amount of time and effort to maintain and error prone.

Below is the commonly used method to retrieve the server's CommandMap via reflection:
```Java
try {
    Field field = server.getClass().getDeclaredField("commandMap");
    field.setAccessible(true);
            
    CommandMap commandMap = (CommandMap) field.get(server);
            
} catch (ReflectiveOperationException e) {
    throw new IllegalArgumentException("Server instance does not contain field: commandMap", e);
}
```
<br>
Using XMC, the above can be shorten to just a single line:
```Java
CommandMap commandMap = new CommandMapProxy(server);
```
---
Below is an extract from a plug-in.
```Java
public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        if ((cmd.getName().equalsIgnoreCase("command")) || (cmd.getName().equalsIgnoreCase("cmd"))) {
            if (!(sender instanceof Player)) {
                return false;
            }
            Player p = (Player) sender;
            if (!p.hasPermission("command.use")) {
                p.sendMessage("you are not allowed to use this command.");
                return true;
            }
            if (args.length == 0) {
                if (p.hasPermission("command.admin")) {
                    p.sendMessage("");
                    return true;
                }
                if (p.hasPermission("command.export")) {
                    p.sendMessage("");
                    return true;
                }
                p.sendMessage("");
                return true;
            }

        }
        return false;
    }
```
<br>
The above rewritten using XMC's <a href = "https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/util/Validator">`Validator`</a> class:
```Java
public void execute(CommandSender sender, String[] args) {
        if (canUse(this, sender) && args.length == 0) {
            if (sender.hasPermission("command.admin")) {
                sender.sendMessage("");
                
            } else if (sender.hasPermission("command.export")) {
                sender.sendMessage("");
            }
        } else {
            handler.handle(sender);
        }
    }
}
``` 

The first extract makes extensive of if-else statements which result in a proliferation of possible code paths. This is unintuitive to a developer reading the source and must devout significant time to mentally trace out each path, making it harder for the developer to logically reason with and hence result in errors being difficult to identify and trace. Each change becoming exponentially harder to implement. Further more, the return statements are in this case, unnecessary and only serves to clutter the code base. 

All of this represent boilerplate code that needs to eliminated or reduced so that the code base will become neater, easier to maintain and less error prone.

