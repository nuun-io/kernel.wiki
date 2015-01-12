The Nuun kernel takes a kernel configuration in input. Here are all the possible configuration of the kernel:

- `params(String... paramEntries)`: Specifies kernel parameters the more important is certainly the `Kernel.NUUN_ROOT_PACKAGE` which specifies the root package to scan
- `containerContext(Object containerContext)`: Sets the container context which will be passed to plugins.
- `plugins(Class<? extends Plugin>... pluginsClass)` Specifies the plugins to be used by the Nuun kernel.
- `plugins(Plugin... plugins)`: Specifies the plugins to be used by the Nuun kernel.
- `withoutSpiPluginsLoader()`: Disables the plugin scan via the service loader. This allows to only use the plugins explicitly specified in the kernel configuration.
- `withSpiPluginsLoader()`: Enables the plugin scan via the service loader. All the plugin declared in {@code META-INF/services} will use by the Nuun kernel.
- `dependencyInjectionMode(DependencyInjectionMode mode)`: Sets the dependency injection mode.
- `classpathScanMode(ClasspathScanMode mode)`: Sets the classpath scan mode.
- `moduleValidation(ModuleValidation validation)`: Sets a ModuleValidation which will be used to assert UnitModule given by the plugins.

You can create a kernel configuration using the `NuunCore` class.

```java
KernelConfiguration configuration = NuunCore.newKernelConfiguration()
    .params(kernelParams)
    .withoutSpiPluginsLoader()
    .plugins(plugins)
    .plugins(createInternalPluginFromModules();

NuunCore.createKernel(configuration);
```