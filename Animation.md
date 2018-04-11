Commons provides numerous classes for animating on-screen bars. Each class supports asynchronous rendering with localisation and fine grained control of how each frame is rendered. 

In general, each on-screen bar is mirrored by a subclass of [`Bar`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/animation/screen/Bar.html) with the rendering logic injected through the constructor in the form, `Supplier<BiFunction<Player, Context, String>>`. The specified `Supplier` is invoked before each call to `Bar.render(...)` and returns a `BiFunction` which is then invoked during each iteration. A `Supplier` is used instead of a plain `BiFunction` to avoid sharing `BiFunction`s which has state across several concurrent render calls, which could lead to some surprising results. Instead, the `Supplier` creates a `BiFunction` exclusive to each asynchronous task during each call to `Bar.render(...)`. Each `BiFunction` has access to a [`Context`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/animation/screen/Context.html) subclass which represents the context (i.e. current iteration) in which the function is called. Lastly, `Bar.render(...)` returns a [`Result`](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/util/concurrent/Result.html) which can be used to cancel the rendering task.

#### [ActionBar](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/animation/screen/ActionBar.html)
This `Bar` is rendered directly above the hotbar slots and relies on Spigot classes which are not available in Bukkit. 

<img src = "" alt = "Rendered ActionBar"/>

```Java
Supplier<BiFunction<Player, Context, String>> format = () -> (player, context) -> "Timer: " + context.getIterations();
ActionBar bar = ActionBar.builder(plugin).iterations(10).period(20).translation(MessageTranslation.NONE).format(format).build();
Result<Void> result = bar.render(players);
...
result.cancel(true); // Cancels the animtation
```

#### [ProgressBar](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/animation/screen/ProgressBar.html)
This `Bar` represents a `BossBar` and was renamed to prevent naming conflicts with the classes provided by Spigot. A boss bar is created for each specified `Player` in `Bar.render(...)` as opposed to `SharedProgressBar` which creates a single, shared boss bar.

<img src = "" alt = "Rendered ProgressBar"/>

```Java
```

#### [SharedProgressBar](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/animation/screen/SharedProgressBar.html)
This `Bar` represents a `BossBar` and was renamed to prevent naming conflicts with the classes provided by Spigot. A boss bar is created and shared between the `Player`s specified in `Bar.render(...)` as opposed to `Progressbar` which creates a boss bar for each `Player`.

<img src = "" alt = "Rendered SharedProgressBar"/>

```Java

```

#### [TitleBar](https://repo.karuslabs.com/repository/karus-commons-project/3.2.0-SNAPSHOT/commons/apidocs/com/karuslabs/commons/animation/screen/TitleBar.html)
This `Bar` is rendered directly in the middle of the screen. In addition to the functionality provided by `Context`, `TitleContext` also exposes methods for getting and setting the fade in, stay and fade out time.

<img src = "" alt = "Rendered TitleBar"/>

```Java

```