#### Existing `ArgumentType`s & Limitations
Before creating a custom `ArgumentType`, check if the type is available in either [Chimera](https://repo.karuslabs.com/repository/chimera/4.0.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/types/package-summary.html) or [Brigadier](https://repo.karuslabs.com/repository/brigadier/com/mojang/brigadier/arguments/package-summary.html).

A custom `ArgumentType` can suggest completions and parse a string into a type. Due to how the client processes `ArgumentType`s, injecting a custom `ArgumentType` that is not native to NMS and Brigadier will cause the client to disconnect. Hence, a custom type  must be mapped to a native type that is recognizable by the client. However, this limits the potential of custom types.

***
#### The `Type<T>` interface
`Type<T>` is a Chimera exclusive subinterface of `ArgumentType`. Custom types that implement `Type<T>` will be automatically mapped to the native type returned by [`Type.mapped()`](https://repo.karuslabs.com/repository/chimera/4.0.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/types/Type.html#mapped()). 

For convenience, `Type<T>`s that map to commonly used native types are provided:

| Type              | Native Type          | Description                     |
| ----------------- | -------------------- | ------------------------------- |
| `Cartesian2DType` | `ArgumentVec2` (NMS) | An unquoted 2D Cartesian string |
| `Cartesian3DType` | `ArgumentVec3` (NMS) | An unquoted 3D Cartesian string |
| `StringType`      | `StringArgumentType` | An optionally quotable string   |
| `WordType`        | `StringArgumentType` | A single word with no spaces    |

_[Full list of custom types](https://repo.karuslabs.com/repository/chimera/4.0.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/command/types/package-summary.html)_ &nbsp; _[Full list of native Brigadier types](https://repo.karuslabs.com/repository/brigadier/com/mojang/brigadier/arguments/package-summary.html)_
