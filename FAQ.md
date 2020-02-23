#### Why does the project require Java 11 and above?

Chimera uses several new APIs introduced in recent Java versions.
* Collection factory methods, i.e. `List.of(...)`, `Set.of(...)`, `Map.of(...)`
* Local type inference, i.e. `var` as we believe it improves the legibility of code 
* [`VarHandle`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/invoke/VarHandle.html) API introduced to modify inaccessible fields in Brigadier classes

We _could_ use Java 10, or Java 9 if we refrain from using the sweet `var` syntax sugar. However, both versions do not have LTS and are no longer supported. Thereby, the decision was made for Java 11 which has LTS, to be the minimum required version.

We fully understand that most servers and plugins are built against Java 8; that most developers cannot/will not use the library. Regardless, we stand by our decision to use Java 11. We encourage developers and server owners to upgrade to Java 11+ to leverage on the improvements to the language and JVM over the 6 years ago since Java 8 was released.

***
#### Why does Chimera Commands require NMS?

Interaction between Brigadier and NMS is complex and intertwined. It is extremely difficult and inefficient to rely on reflection to dance between Spigot and NMS types. In addition, Cartesian types rely on the NMS `ArgumentVec` types which again makes it impractical to use reflection.

In summary, NMS provides better correctness guarantees and performance over reflection.

***
#### How do I use nightly/`SNAPSHOT` builds?

Use the [nightly repository](https://repo.karuslabs.com/repository/chimera-snapshots).

```XML
<repository>
  <id>chimera-releases</id>
  <url>https://repo.karuslabs.com/repository/chimera-snapshots/</url>
</repository>
```

***
#### What is Chimera's deprecation & Minecraft version support policy?

The project is stable and breaking API changes are extremely unlikely. That being said, breaking changes may be introduced in major or minor releases.

Chimera will only support the latest Minecraft version at the time of release. We have no plans to support older versions of the game.

***
#### Why doesn't Chimera Commands have a caching mechanism?

Early development builds of Chimera did support caching suggestions and parsed arguments. However, we quickly ran into issues that blocked progress. 

Chiefly was the frequency at which the server was asked to provide suggestions which led to the cache being both bloated and stale, rendering it ineffective. It also caused memory leaks as it prevented the cleaning-up of `Player` objects. 

In the end, we felt it to be more hassle than worth and that it can be better implemented in 3rd-party custom types if the need arises.

