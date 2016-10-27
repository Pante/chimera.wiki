### Introduction

XMC is a lightweight toolkit for developing Spigot plug-ins meant to simplify command creation and management while reducing the needed for boilerplate code. XMCs approach to achieving aforementioned goals is to provide a set of tools with varying functionalities and purposes and leave it to the developer's discretion which tool(s) to use and how.
<br>
<br>
### Feature Highlights

* [**CommandMapProxy**](https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/core/CommandMapProxy) - This class acts as a proxy for the server's internal CommandMap implementation. Provides an elegant alternative to obtaining the CommandMap implementation directly via reflection. Allows other classes to listen for command registration and unregistration events via implementing the [CommandMapObserver](https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/core/CommandMapObserver) interface and registering it to a CommandMapProxy instance.

* **XML based command declaration and configuration** - The reason why it's called Extensible Markup Commands. Circumvents the limited support for declaring and configuring command tree structures. Through using XML, XMC is able to provide support for building command tree structures and is open for further extension. An example being the addition of a cool-down time for a command.

* **Highly configurable commands** - Building on-top of the support for being able to declare additional command information, XMC's default command implementation, [XMCommand](https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/core/XMCommand) adds
an additional field which allows developers to declare if console is able to execute said command. Building even higher on-top of it is the [ConfigurableCommand](https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/core/ConfigurableCommand) class which supports additional fields such as usage cool-downs and per-world whitelisting and blacklisting which can be modified by plug-in end users through modifying a configuration.xml file.

* **Subcommands** - XMC adds support for defining command hierarchies. The default implementation of a [Dispatcher](https://pante.github.io/XMC-Toolkit/com/karusmc/xmc/commands/DispatchCommand.html) even has built-in tab completion.

* **Default command implementations** - Almost every single plug-in encountered has a /about and /help command. In an effort to reduce boilerplate code, default implementations of aforementioned commands are bundled.

* **Condition validating** - A fair portion of boilerplate code is comprised of condition checking. XMC aims to reduce the bloat by providing utility classes and methods for checking said conditions.