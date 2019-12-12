### Getting started
Scribe is an annotation processor that generates a `plugin.yml` from annotations. For brevity, this guide will include only examples using Maven. Currently, only a standalone annotation processor is provided. To get started, include scribe-annotations as a dependency. Ensure that annotation processing is not disabled via the `-proc:none` flag.

**Prior to 4.4.0, the standalone processor was bundled with `scribe-annotations`. In later versions, the annotation processors have been moved to `scribe-standalone`.**

[![releases-maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/chimera-releases/com/karuslabs/scribe-standalone/maven-metadata.xml.svg)](https://repo.karuslabs.com/service/rest/repository/browse/chimera-releases/com/karuslabs/scribe-standalone)
[![snapshots-maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/chimera-snapshots/com/karuslabs/scribe-standalone/maven-metadata.xml.svg)](https://repo.karuslabs.com/service/rest/repository/browse/chimera-snapshots/com/karuslabs/scribe-standalone)
[![javadoc](https://img.shields.io/badge/javadoc-4.4.0-brightgreen.svg)](https://repo.karuslabs.com/repository/chimera/4.4.0/scribe/scribe-standalone/apidocs/index.html)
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

<!-- Standalone annotation processor, provides scribe-annotations as a transitive dependency -->
<dependencies>
  <dependency>
      <groupId>com.karuslabs</groupId>
      <artifactId>scribe-standalone</artifactId>
      <version>4.4.0</version>
  </dependency>
</dependencies>
```
***
### Annotations
Except for `@Plugin`, all other annotations can annotate any type in a plugin. Additional checks listed below are also performed to prove the correctness of the generated `plugin.yml`. 

| Annotation                                                                                                                                                | Mandatory | Description                                                                                                        | Constraints                                                                                                                                                                                                                                                         | Warnings                                                                                                             |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------|:---------:|--------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| [`@Plugin`](https://repo.karuslabs.com/repository/chimera/4.4.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/Plugin.html)           |     ✔     | Information needed to bootstrap the plugin, i.e. name, version                                                     | <ul> <li>Existence of only a single `@Plugin` annotation</li><li>Plugin name contains only alphanumeric and underscore characters</li><li>Main class inherits from either `Plugin` or `JavaPlugin`</li> <li>Main class has no constructors with parameters</li> </ul> | <ul><li>Version does not follow [SemVer 2.0.0](https://semver.org/)</li></ul>                                      |
| [`@API`](https://repo.karuslabs.com/repository/chimera/4.4.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/API.html)                 |     ❌     | Spigot API version to use                                                                                          |                                                                                                                                                                                                                                                                     |                                                                                                                      |
| [`@Load`](https://repo.karuslabs.com/repository/chimera/4.4.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/Load.html)               |     ❌     | The plugin's loading phase and sequence                                                                            | <ul><li>Plugin names contain only alphanumeric and underscore (_) characters</li></ul>                                                                                                                                                                              |                                                                                                                      |
| [`@Information`](https://repo.karuslabs.com/repository/chimera/4.4.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/Information.html) |     ❌     | Information about the plugin, i.e. authors, description, website, prefix                                           |                                                                                                                                                                                                                                                                     |                                                                                                                      |
| [`@Command`](https://repo.karuslabs.com/repository/chimera/4.4.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/Command.html)         |     ❌     | A permission and its relevant information, i.e. description, default value, children                               | <ul><li>All permissions must be unique</li></ul>                                                                                                                                                                                                                    | <ul> <li>Permission inherits itself</li> <li>Permission or its children does not match `\w+(\.\w+)*(.\*)?`</li> <ul> |
| [`@Permission`](https://repo.karuslabs.com/repository/chimera/4.4.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/Permission.html)   |     ❌     | A command and its relevant information, i.e. aliases, name, description, syntax, permission and permission message | <ul><li>All command aliases and names must be neither empty nor contain whitespaces</li> <li>All command aliases and names must be unique</li> </ul>                                                                                                                | <ul><li>Permission does not match `\w+(\.\w+)*(.\*)?`</li></ul>                                                      |                                                   |

***
### Putting Everything Together
Using the annotations in the previous section, the plugin would look like the following:

```Java
import com.karuslabs.scribe.annotations.API;
import com.karuslabs.scribe.annotations.Command;
import com.karuslabs.scribe.annotations.Information;
import com.karuslabs.scribe.annotations.Load;
import com.karuslabs.scribe.annotations.Permission;
import com.karuslabs.scribe.annotations.Plugin;

import static com.karuslabs.scribe.annotations.Default.FALSE;
import static com.karuslabs.scribe.annotations.Default.OP;
import static com.karuslabs.scribe.annotations.Version.V1_14;


@Plugin(name = "YourPlugin", version = "1.0.0")
@API(V1_14)
@Load(before = "dependant", after = "dependency", optionallyAfter = "soft_dependency")
@Information(authors = {"Pante, Karus labs"}, description = "Your description", url = "repo.karuslabs.com", prefix = "yp")
@Command(name = "foo", aliases = {"f"}, description = "foo foo", syntax = "foo <args>", permission = "a.b", message = "message")
@Command(name = "bar", aliases = {"b"}, description = "bar bar", syntax = "bar <args>", permission = "c.d", message = "message")
@Permission(value = "a.b", description = "description", implicit = FALSE, children = {"a.c"})
@Permission(value = "c.d", description = "description", implicit = OP, children = {"c.e"})
public class YourPlugin extends JavaPlugin {
    
}
```

The above will be transformed into the following `plugin.yml` that can be found in the compiled jar:
```yaml
# This file was generated using Scribe Annotations 4.4.0 at: 2019-11-30T14:28:09.6169297
api-version: '1.14'
website: repo.karuslabs.com
depend:
- dependency
prefix: yp
loadbefore:
- dependant
description: Your description
main: com.karusmc.raster.YourPlugin
softdepend:
- soft_dependency
version: 1.0.0
load: POSTWORLD
permissions:
  a.b:
    default: 'false'
    children:
      a.c: true
    description: description
  c.d:
    default: op
    children:
      c.e: true
    description: description
name: YourPlugin
commands:
  bar:
    aliases:
    - b
    usage: bar <args>
    description: bar bar
    permission: c.d
    permission-message: message
  foo:
    aliases:
    - f
    usage: foo <args>
    description: foo foo
    permission: a.b
    permission-message: message
authors:
- Pante, Karus labs
```

***
### Unsupported Attributes
Due to various circumstances, not all attributes are (fully) supported. The most notable would be that children permissions cannot opt-out of inheriting from its parent. During development of Scribe, we struggled to find a use-case that warranted opting-out, hence its omission. Not supporting it led `@Permission` annotations to be more concise. 

The following attributes are also unsupported:

| Attribute  | Reason                                                                                                                       |
|------------|------------------------------------------------------------------------------------------------------------------------------|
| `author`   | Use the `authors` attribute instead                                                                                          |
| `database` | [Spigot no longer provides an inbuilt ORM](https://www.spigotmc.org/threads/removal-of-ebean-orm.194144/page-2#post-2029461) |

***
### Further Reference
* [Scribe Annotations Javadoc](https://repo.karuslabs.com/repository/chimera/4.4.0/scribe/scribe-annotations/apidocs/index.html)
* [Scribe Standalone Javadoc](https://repo.karuslabs.com/repository/chimera/4.4.0/scribe/scribe-standalone/apidocs/index.html)