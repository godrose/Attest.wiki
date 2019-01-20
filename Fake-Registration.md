# Overview

The fake objects have to be shared between the different parts of the registration and the most natural way to achieve this is via a shared container which has to provide registration and injection.

# Motivation

The fake objects must be injected into their consumers using established inversion-of-control containers. On the other hand these objects need to be registered properly during tests and/or fake data layer management. This functionality should be well encapsulated and effortlessly used by the consumers

# Sample usage

```
RegistrationHelper.RegisterBuilderProduct(Registrator, builder);
```

Such usage would register fake object produced by the builder resulting in proper resolution when this fake object is requested.