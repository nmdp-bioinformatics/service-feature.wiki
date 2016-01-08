The source code repository contains a [Java client library](https://github.com/nmdp-bioinformatics/service-feature/blob/master/client/src/main/java/org/nmdp/service/feature/client/FeatureService.java) built using Retrofit.  To use this client library, simply create a Guice Injector with the client FeatureServiceModule and provide an EndpointUri annotated String.

```java
Injector injector = Guice.createInjector(new FeatureServiceModule(), new AbstractModule() {
    @Override
    protected void configure() {
      bind(String.class).annotatedWith(EndpointUrl.class).toInstance("http://localhost");
    }
  });
  
FeatureService featureService = injector.getInstance(FeatureService.class);
```