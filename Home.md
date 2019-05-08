<p align="center">
  <img src = "https://i.imgur.com/TA6hOBq.png" alt = "Karus Labs Logo"/>
</p>

***
Chimera is a repository of open source projects that aims to assist in the development of Spigot plugins. A flagship feature of this project is the command framework that provides interoperability between Mojang's native command framework, [Brigadier](https://github.com/Mojang/brigadier) and Spigot plugins. To our knowledge, this command framework is the only one that directly extends and exposes Brigadier without losing type information. Unlike other frameworks, we rely on NMS instead of reflection for better performance.

Please view [Chimera Commands](https://github.com/Pante/Chimera/wiki/commands) and [Using Chimera Commands](https://github.com/Pante/Chimera/wiki/using-chimera-commands) for a full description and getting started.

The `master` branch is bleeding edge and where unreleased changes are staged. Please view the [`stable`](https://github.com/Pante/Chimera/tree/stable) branch for the latest supported/sane release.

***
#### Maven

The Chimera project requires **Java 11+** and is hosted at [Karus Lab's repository](https://repo.karuslabs.com/#browse/browse). <br>
[Why Java 11?](https://github.com/Pante/Chimera/wiki/faq#why-does-the-project-require-java-11-and-above)
```XML
<!-- Stable Builds -->
<repository>
  <id>chimera-releases</id>
  <url>https://repo.karuslabs.com/repository/chimera-releases/</url>
</repository>

<!-- Nightly Builds -->
<repository>
  <id>chimera-snapshots</id>
  <url>https://repo.karuslabs.com/repository/chimera-snapshots/</url>
</repository>
```

##### Annotations - Contains useful, general purpose annotations
[![releases-maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/chimera-releases/com/karuslabs/chimera/maven-metadata.xml.svg)](https://repo.karuslabs.com/service/rest/repository/browse/chimera-releases/)
[![snapshots-maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/chimera-snapshots/com/karuslabs/chimera/maven-metadata.xml.svg)](https://repo.karuslabs.com/service/rest/repository/browse/chimera-snapshots/)
[![javadoc](https://img.shields.io/badge/javadoc-4.1.0-brightgreen.svg)](https://repo.karuslabs.com/repository/chimera/4.1.0/commons/apidocs/index.html)
```XML
<dependency>
    <groupId>com.karuslabs</groupId>
    <artifactId>annotations</artifactId>
    <version>4.1.0</version>
</dependency>
```

##### Chimera - Contains the command framework and other common utilities for Spigot plugin development
[![releases-maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/chimera-releases/com/karuslabs/chimera/maven-metadata.xml.svg)](https://repo.karuslabs.com/service/rest/repository/browse/chimera-releases/)
[![snapshots-maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/chimera-snapshots/com/karuslabs/chimera/maven-metadata.xml.svg)](https://repo.karuslabs.com/service/rest/repository/browse/chimera-snapshots/)
[![javadoc](https://img.shields.io/badge/javadoc-4.1.0-brightgreen.svg)](https://repo.karuslabs.com/repository/chimera/4.1.0/commons/apidocs/index.html)<br>
```XML
<dependency>
    <groupId>com.karuslabs</groupId>
      <artifactId>commons</artifactId>
    <version>4.1.0</version>
</dependency>
```

***
#### Deprecation & Minecraft Version Support Policy
In general, deprecated methods will remain for either one major release or minor release before being subsequently removed. It is a deliberate decision by us to support only the latest Minecraft version with each release. We have no intentions of supporting older versions of the game.


