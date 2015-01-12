The request API is one of the most important feature of plugins. It allows to build requests which will be computed by the kernel. The kernel will scan the classpath to find the requested resources.

You can create a classpath scan request in a plugin, using the `classpathScanRequestBuilder()` method inherited from `AbstractPlugin`.

## Types of request

- specifiation
- annotationType
- annotationRegex
- subtypeOf
- descendentTypeOf
- subTypeOfRegex: 
- typeOfRegex: regex on the class name
- resourcesRegex: regex on a file path. For instance, all the files under `META-INF/configuration` ending with the `.props` extension


## Register the request

Then register the requests as follows.

```java
@Override
public Collection<ClasspathScanRequest> classpathScanRequests() {
    return classpathScanRequestBuilder()
        .subtypeOf(DiagnosticInfoCollector.class).annotationType(Install.class).build();
}
```

## Gets the results

The results of the requests will be available in the `initContext` of the `init()` method.