#### Building a Command
Building a command using `Literal.Builder` and `Argument.Builder`can often be unwieldy and difficult to follow when building a complex command. Since `4.1.0`, commands can alternatively be declared using annotations. Using the annotations improves both readability and maintainability. In addition, the project bundles several annotation processors that perform static analysis on the command to ensure correctness.

This page will recreate the [tell command](https://github.com/Pante/Chimera/wiki/cookbook#tell-command) provided in the cookbook using annotations instead.

***
#### Declaring the tell command