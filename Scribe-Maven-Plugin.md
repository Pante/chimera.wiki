### Getting Started
Scribe Maven Plugin is an annotation processor that generates a `plugin.yml`. In addition, values can be inferred from a project's `pom.xml`.

```XML
<repository>
  <id>chimera-releases</id>
  <url>https://repo.karuslabs.com/repository/chimera-releases/</url>
</repository>

<dependencies>
  <dependency>
    <groupId>com.karuslabs</groupId>
    <artifactId>scribe-annotations</artifactId>
    <version>4.5.0</version>
  </dependency>
</dependencies>

<plugins>
  <plugin>
    <groupId>com.karuslabs</groupId>
    <artifactId>scribe-maven-plugin</artifactId>
    <version>4.5.0</version>
    <configuration>
      <folder>...</folder> <!-- Folder in which to generate the plugin.yml, defaults to src/main/resources -->
    </configuration>
    <executions>
      <execution>
        <goals>
            <goal>scribe</goal>
        </goals>
      </execution>
    </executions>
  </plugin>
</plugins>
```

***
### Inferred Values
| `plugin.yml` key | Annotation Field | `pom.xml` Field| 
| ---------------- | ---------------- | -------------- |
| `name` | [`@Plugin(name = "...")`](https://repo.karuslabs.com/repository/chimera/4.5.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/Plugin.html#name()) | Project's `name` if present; otherwise the project's `artifactId` |
| `version` | [`@Plugin(version = "...")`](https://repo.karuslabs.com/repository/chimera/4.5.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/Plugin.html#version()) | Project's `version` |
| `api-version` | [`@API(INFERRED)`](https://repo.karuslabs.com/repository/chimera/4.5.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/API.html#value()) | The `bukkit`, `craftbukkit`, `spigot-api`, `spigot`, or `paper` dependency's `version`  |
| `authors` | [`@Information(authors = {"..."})`](https://repo.karuslabs.com/repository/chimera/4.5.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/Information.html#authors()) | The `name`s of `contributor`s and `developer`s |
| `description` | [`@Information(description = "...")`](https://repo.karuslabs.com/repository/chimera/4.5.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/Information.html#description()) | Project's `description` |
| `website` | [`@Information(url = "...")`](https://repo.karuslabs.com/repository/chimera/4.5.0/scribe/scribe-annotations/apidocs/com/karuslabs/scribe/annotations/Information.html#url()) | Project's `url` |

***
### Further Reference
Please view [Getting Started](https://github.com/Pante/Chimera/wiki/Using-Scribe/) for more information.