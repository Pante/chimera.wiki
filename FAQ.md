**Q: Why does the project require Java 11 and above?**

Chimera uses the [`VarHandle`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/invoke/VarHandle.html) API that was introduced in Java 9 to modify inaccessible fields in Brigadier classes. This is what made optional arguments and the like possible. The `VarHandle` API was favoured over standard reflection due to its significantly better performance.

Local type inference, i.e. `var` that was introduced in Java 10 is also used extensively in the project. We believe that it improves the legibility and quality of the codebase, hence its inclusion.

It is true that we can lower the requirement to Java 10, or even Java 9 if we remove the sweet `var` syntax sugar. However, both versions do not have LTS and are no longer supported. Thereby, the decision was made to for Java 11 which has LTS, to be the minimum required version.

We fully understand that most servers and plugins are still running on Java 8; that most developers cannot/will not use the library. But regardless, we stand by our decision. If anything else, we hope this would provide an encouragement for developers to explore Java 11 and eventually make the long and eventual push for servers to adopt new versions of Java.