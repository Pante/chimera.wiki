#### Why does the project require Java 11 and above?

Chimera uses the [`VarHandle`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/invoke/VarHandle.html) API that was introduced in Java 9 to modify inaccessible fields in Brigadier classes. This is what made optional arguments and the like possible. The `VarHandle` API was favoured over standard reflection due to its significantly better performance.

Local type inference, i.e. `var` that was introduced in Java 10 is also used extensively in the project. Local type inference is extensively used in other languages and we believe that it improves the legibility and quality of the codebase, hence its inclusion.

It is true that we can lower the requirement to Java 10, or even Java 9 if we remove the sweet `var` syntax sugar. However, both versions do not have LTS and are no longer supported. Thereby, the decision was made for Java 11 which has LTS, to be the minimum required version.

We fully understand that most servers and plugins are still running on Java 8; that most developers cannot/will not use the library. But regardless, we stand by our decision. If anything, we hope that this would encourage developers to explore Java 11 and eventually push for servers to adopt newer versions of Java.

***
#### Why does Chimera Commands not have a caching mechanism?

Early developmental builds of Chimera did contain support for caching suggestions and parsed arguments. However, we quickly ran into numerous issues that blocked progress. 

Primarily was the frequency at which the server was asked to provide suggestions which led to the cache being both bloated and stale, rendering it ineffective. It also raised the issue that the cache prevented the proper cleaning-up of objects such as `Player`. 

In the end, we felt it to be more hassle than worth and that it can be better implemented in 3rd-party custom types if the need arises.

