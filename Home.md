<p align="center">
  <img src = "https://i.imgur.com/TA6hOBq.png"/>
</p>

Karus Commons is a utility library for assisting the development of Spigot plugins. It is designed to be intuitive to use and maintainable, hence the library depends on only the Spigot-API and neither CraftBukkit nor NMS.

* Animation: Framework for animating all kinds of bars, i.e. ActionBars, BossBars, TitleBars except chocolate bars.

* Collections: Provides [type safe heterogenous containers](https://stevewedig.com/2014/08/28/type-safe-heterogenous-containers-in-java/) and some other stuff like a decorated map

* Commands: A YAML based command framework which allows nested subcommands to be represented in a YAML file. Registration of tab completers for each argument is also supported along with localisation, and argument matching, and safely accessing the server's ```CommandMap```.

* Effects: A particle effect rendering library derived from EffectLib without relying on CraftBukkit and NMS, not to mention it also renders the particles async. ```Less calculations on main thread = better TPS = happier players```.

* Graphics: A framework which facilitates the development of ```inventory``` GUIs. Allows the GUI to be subdivided into smaller regions for easier management. 

* Items: Builders for ```ItemStack```s and their various ItemMeta types. Each ```ItemMeta```variant has a specialized builder to prevent the user from adding invalid data and blowing their foot off.

* Locales: Makes localisation possible by building on the standard ```ResourceBundle``` system, but with the ```ResourceBundle``` being able to traverse through several folders both embedded and external to obtain the correct localisation file. Auto-detection of the player locale is also supported.

* Misc. utilities: Makes the development of Spigot plugins more pleasant.
  * Sweetening ```null``` checks:  An evil necessity and when overused leads to several nested conditional blocks which decreases readability. Karus Commons provides utilities for wrapping ```null``` checks into a single line. 
  * Concurrency: Scheduling tasks are a staple for developing Spigot plugins, and Karus Commons provides ```BukkitRunnable``` implementations which implement the standard Java concurrency interfaces, i.e. ```Future```. Also, auto-closing locks and unchecked concurrency exceptions.
  * Checked functions: Provides variants of the [java.util.function](https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html) functional interfaces which throws checked exceptions and utilities for wrapping the checked variants in their unchecked form.

* World: Dynamically updating locations, utilities for manipulating ```vector```s and more.

## Getting started
**Requires Java 8 or later.**

***
_Java 8/9 artifact:_
```XML
<repository>
  <id>karus-commons</id>
  <url>https://repo.karuslabs.com/repository/karus-commons/snapshots/</url>
</repository>

<dependencies>
  <dependency>
      <groupId>com.karuslabs</groupId>
      <artifactId>commons</artifactId>
      <version>3.0.0-SNAPSHOT</version>
  </dependency>
</dependencies>
```

## Moar

* The latest [Javadoc](https://repo.karuslabs.com/repository/karus-commons-project/3.0.0-SNAPSHOT/apidocs/overview-summary.html)

* The [test plugin](https://github.com/Pante/Karus-Commons-Test)

