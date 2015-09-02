Drop in plugin that wraps all artemis systems in a runtime profiler. LibGDX only.

<img src="https://files.gitter.im/junkdog/artemis-odb/RaTt/thumb/blob.png" />

### Setup

1. Add the `contrib-plugin-profiler` package to the project.
1a. gwt: ```<inherits name='net.mostlyoriginal.ContribPluginProfiler' />```
2. Add plugin to your world configuration.

```java
   World world = new World(new WorldConfigurationBuilder()
                  .dependsOn(ProfilerPlugin.class)
                  .build());
```

### Usage

Press F3 to open and close the profiler. Overhead is insignificant with the UI closed so you can safely add it to your games.