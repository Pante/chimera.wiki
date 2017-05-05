<p align="center">
  <img src = "http://i.imgur.com/hlLPWau.jpg"/>
</p>

## About
Karus-Commons originated from our dissatisfaction with the boilerplate code required to create commands in Spigot. Nested commands in particular, often led to deeply nested if-else statements and spaghetti code. The only alternative was to minimize the usage of nested commands and unnest the commands. Neither approach was feasible, the former obscured readability and led to code that was unwieldy and unmaintainable, the latter increased the probability of conflicting commands across multiple plugins, hence impractical.

The approach taken was to abstract the nested commands into a library that minimized the nested if-else statements necessary and decouple a child command from its parent command. Unlike the majority of command libraries for Spigot which are annotation driven, we opted for a more conservative architecture similar to Spigot's YAML command system. In our opinions, annotation driven libraries often include the command information alongside a `CommandExecutor` (or its equivalent) which is counter intuitive to the <a href = "https://en.wikipedia.org/wiki/Command_pattern">command pattern</a> those libraries are built on. Moreover, viewing the entire command hierarchy from a single YAML file allows developers to build a mental model far more easily than if they were to search through each source file.

## Library breakdown
The Karus-Commons library contains classes & packages we rely upon when developing plugins for Spigot. Reading through the JavaDoc may not always be the best way to learn how to best use the library. Here we try to provide explanations of some of the features.

* Animation: Wrappers for <a href = "https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html">`Sound`</a> and other related classes that include their dependent variables such as pitch & volume.
* Commands: 
* Menu: WIP
* Misc: 