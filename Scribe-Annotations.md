#### Getting started
Scribe is an annotation processor that generates a `plugin.yml` from annotations. For brevity, this guide will include only examples using Maven. To get started, include scribe-annotations as a dependency. Ensure that annotation processing is not disabled via the `-proc:none` flag.

[![releases-maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/chimera-releases/com/karuslabs/scribe-annotations/maven-metadata.xml.svg)](https://repo.karuslabs.com/service/rest/repository/browse/chimera-releases/com/karuslabs/scribe-annotations)
[![snapshots-maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/chimera-snapshots/com/karuslabs/scribe-annotations/maven-metadata.xml.svg)](https://repo.karuslabs.com/service/rest/repository/browse/chimera-snapshots/com/karuslabs/scribe-annotations)
[![javadoc](https://img.shields.io/badge/javadoc-4.3.0-brightgreen.svg)](https://repo.karuslabs.com/repository/chimera/4.3.0/scribe/scribe-annotations/apidocs/index.html)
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

<dependencies>
  <dependency>
      <groupId>com.karuslabs</groupId>
      <artifactId>scribe-annotations</artifactId>
      <version>4.3.0</version>
  </dependency>
</dependencies>
```

#### Annotations
Except for `@Plugin`, all other annotations can annotate any type in a plugin. Additional checks listed below are also performed to prove the correctness of the generated `plugin.yml`. 

| Annotation                                                                                                                                                | Mandatory | Description                                                                                                        | Constraints                                                                                                                                                                                                                                                         | Warnings                                                                                                             |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------|:---------:|--------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| [`@Plugin`](https://repo.karuslabs.com/repository/chimera/4.3.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/Plugin.html)           |     ✔     | Information needed to bootstrap the plugin, i.e. name, version                                                     | <ul> <li>Existence of only a single `@Plugin` annotation</li><li>Plugin name contains only alphanumeric and underscore characters</li><li>Main class inherits from either `Plugin` or `JavaPlugin`</li> <li>Main class has no constructors with parameters</li> </ul> | <ul> <li>Version does not follow [SemVer 2.0.0](https://semver.org/)</li> </ul>                                      |
| [`@API`](https://repo.karuslabs.com/repository/chimera/4.3.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/API.html)                 |     ❌     | Spigot API version to use                                                                                          |                                                                                                                                                                                                                                                                     |                                                                                                                      |
| [`@Load`](https://repo.karuslabs.com/repository/chimera/4.3.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/Load.html)               |     ❌     | The plugin's loading phase and sequence                                                                            | <ul><li>Plugin names contain only alphanumeric and underscore (_) characters</li></ul>                                                                                                                                                                              |                                                                                                                      |
| [`@Information`](https://repo.karuslabs.com/repository/chimera/4.3.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/Information.html) |     ❌     | Information about the plugin, i.e. authors, description, website, prefix                                           |                                                                                                                                                                                                                                                                     |                                                                                                                      |
| [`@Command`](https://repo.karuslabs.com/repository/chimera/4.3.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/Command.html)         |     ❌     | A permission and its relevant information, i.e. description, default value, children                               | <ul><li>All permissions must be unique</li></ul>                                                                                                                                                                                                                    | <ul> <li>Permission inherits itself</li> <li>Permission or its children does not match `\w+(\.\w+)*(.\*)?`</li> <ul> |
| [`@Permission`](https://repo.karuslabs.com/repository/chimera/4.3.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/Permission.html)   |     ❌     | A command and its relevant information, i.e. aliases, name, description, syntax, permission and permission message | <ul><li>All command aliases and names must be neither empty nor contain whitespaces</li> <li>All command aliases and names must be unique</li> </ul>                                                                                                                | <ul><li>Permission does not match `\w+(\.\w+)*(.\*)?`</li></ul>                                                      |                                                   |

#### Putting Everything Together


#### Unsupported Attributes

#### Further Reference