Scribe Standalone is an annotation processor that generates a `plugin.yml` independent of build system, i.e. Gradle, Maven. To use it, ensure that annotation processing is not disabled via the `-proc:none` flag.

**Prior to 4.4.0, the standalone processor was bundled with `scribe-annotations`. In later versions, the annotation processors have been moved to `scribe-standalone`.**

[![releases-maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/chimera-releases/com/karuslabs/scribe-standalone/maven-metadata.xml.svg)](https://repo.karuslabs.com/service/rest/repository/browse/chimera-releases/com/karuslabs/scribe-standalone)
[![snapshots-maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/chimera-snapshots/com/karuslabs/scribe-standalone/maven-metadata.xml.svg)](https://repo.karuslabs.com/service/rest/repository/browse/chimera-snapshots/com/karuslabs/scribe-standalone)
[![javadoc](https://img.shields.io/badge/javadoc-4.5.0-brightgreen.svg)](https://repo.karuslabs.com/repository/chimera/4.5.0/scribe/scribe-standalone/apidocs/index.html)
```XML

<repository>
  <id>chimera-releases</id>
  <url>https://repo.karuslabs.com/repository/chimera-releases/</url>
</repository>

<!-- Standalone annotation processor, provides scribe-annotations as a transitive dependency -->
<dependencies>
  <dependency>
      <groupId>com.karuslabs</groupId>
      <artifactId>scribe-standalone</artifactId>
      <version>4.5.0</version>
  </dependency>
</dependencies>
```

Please view [Getting Started](https://github.com/Pante/Chimera/wiki/Using-Scribe/) for more information.