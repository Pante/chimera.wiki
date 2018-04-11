The Karus Commons project requires a minimum of Java 9 since `3.2.0-SNAPSHOT` while prior versions have a minimum requirement of Java 8. Both stable and nightly development binaries are hosted at [Karus Lab's repository](https://repo.karuslabs.com/#browse/browse/components:karus-commons), alternatively one can manually compile a specific project version from the source provided through the tagged [releases](https://github.com/Pante/Karus-Commons/releases). As a general guideline, the master branch always contains all unreleased, bleeding edge changes and work while the documentation branch contains the latest stable release.

## Maven
The Karus Commons Project is hosted at the [Karus Lab's repository](https://repo.karuslabs.com/#browse/browse/components:karus-commons). All projects which depend on the Karus Commons project require the following repository to be included in the `pom.xml`.
```XML
<repository>
  <id>karus-commons</id>
  <url>https://repo.karuslabs.com/repository/karus-commons/snapshots/</url>
</repository>
```

***
#### Karus-Commons
[![stable](https://img.shields.io/badge/stable-3.1.0--SNAPSHOT-blue.svg)](https://repo.karuslabs.com/#browse/browse/components:karus-commons:e67efc5804a3cb7a88b3526c0bd0b389)
[![maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/karus-commons/snapshots/com/karuslabs/commons/maven-metadata.xml.svg)](https://repo.karuslabs.com/#browse/browse/components:karus-commons:e67efc5804a3cb7a1c4a6d7ac5b49f2a)
[![javadoc](https://img.shields.io/badge/javadoc-3.1.0--SNAPSHOT-brightgreen.svg)](https://repo.karuslabs.com/repository/karus-commons-project/3.1.0-SNAPSHOT/commons/apidocs/overview-summary.html)
```XML
<dependencies>
  <dependency>
      <groupId>com.karuslabs</groupId>
      <artifactId>commons</artifactId>
      <version>3.1.0-SNAPSHOT</version>
  </dependency>
</dependencies>
```

_Annotation checkers_:
```XML
<annotationProcessors>
    <annotationProcessor>com.karuslabs.commons.command.annotation.checkers.CommandChecker</annotationProcessor>
    <annotationProcessor>com.karuslabs.commons.command.annotation.checkers.CompletionChecker</annotationProcessor>
    <annotationProcessor>com.karuslabs.commons.command.annotation.checkers.NamespaceChecker</annotationProcessor>
    <annotationProcessor>com.karuslabs.commons.locale.annotation.checkers.ResourceChecker</annotationProcessor>
</annotationProcessors>
```

***
#### Plugin-Annotations Maven Plugin
[![stable](https://img.shields.io/badge/stable-3.1.0--SNAPSHOT-blue.svg)](https://repo.karuslabs.com/#browse/browse/components:karus-commons:e67efc5804a3cb7a09d32eb722a260d7)
[![maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/karus-commons/snapshots/com/karuslabs/plugin-annotations-maven-plugin/maven-metadata.xml.svg)](https://repo.karuslabs.com/#browse/browse/components:karus-commons:e67efc5804a3cb7a09d32eb722a260d7)
[![javadoc](https://img.shields.io/badge/javadoc-3.1.0--SNAPSHOT-brightgreen.svg)](https://repo.karuslabs.com/repository/karus-commons-project/3.1.0-SNAPSHOT/plugin-annotations-maven-plugin/apidocs/index.html)
```XML
<dependencies>
  <dependency>
      <groupId>com.karuslabs</groupId>
      <artifactId>plugin-annotations-maven-plugin</artifactId>
      <version>3.1.0-SNAPSHOT</version>
  </dependency>
</dependencies>

<plugin>
    <groupId>com.karuslabs</groupId>
    <artifactId>plugin-annotations-maven-plugin</artifactId>
    <version>3.1.0-SNAPSHOT</version>
    <executions>
        <execution>
            <phase>compile</phase>
            <goals>
                <goal>annotations</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

***
#### Plugin-Validator Maven Plugin
[![stable](https://img.shields.io/badge/stable-3.1.0--SNAPSHOT-blue.svg)](https://repo.karuslabs.com/#browse/browse/components:karus-commons:e67efc5804a3cb7a08e3f8d17d1d753f)
[![maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/karus-commons/snapshots/com/karuslabs/plugin-validator-maven-plugin/maven-metadata.xml.svg)](https://repo.karuslabs.com/#browse/browse/components:karus-commons:e67efc5804a3cb7a08e3f8d17d1d753f)
[![javadoc](https://img.shields.io/badge/javadoc-3.1.0--SNAPSHOT-brightgreen.svg)](https://repo.karuslabs.com/repository/karus-commons-project/3.1.0-SNAPSHOT/plugin-validator-maven-plugin/apidocs/index.html)
```XML
<plugin>
    <groupId>com.karuslabs</groupId>
    <artifactId>plugin-validator-maven-plugin</artifactId>
    <version>3.1.0-SNAPSHOT</version>
    <executions>
        <execution>
            <phase>compile</phase>
            <goals>
                <goal>validator</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

***
#### Command-Validator Maven Plugin
[![stable](https://img.shields.io/badge/stable-3.1.0--SNAPSHOT-blue.svg)](https://repo.karuslabs.com/#browse/browse/components:karus-commons:e67efc5804a3cb7a8fbfc620d67748ba)
[![maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/karus-commons/snapshots/com/karuslabs/command-validator-maven-plugin/maven-metadata.xml.svg)](https://repo.karuslabs.com/#browse/browse/components:karus-commons:e67efc5804a3cb7a8fbfc620d67748ba)
[![javadoc](https://img.shields.io/badge/javadoc-3.1.0--SNAPSHOT-brightgreen.svg)](https://repo.karuslabs.com/repository/karus-commons-project/3.1.0-SNAPSHOT/command-validator-maven-plugin/apidocs/index.html)
```XML
<plugin>
    <groupId>com.karuslabs</groupId>
    <artifactId>command-validator-maven-plugin</artifactId>
    <version>3.1.0-SNAPSHOT</version>
    <executions>
        <execution>
            <phase>compile</phase>
            <goals>
                <goal>validate</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```