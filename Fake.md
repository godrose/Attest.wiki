# Welcome

Welcome to the **Fake** page. Here you will find more information about the motivation behind this part of **Attest** project, correct usage and provided benefits.

# Motivation

The motivation behind this section is to provide framework-agnostic way of arranging the fake object to be used in tests. Additionally you will find here useful abstractions and implementations for data-related parts of testing and isolation code.

# Core and Implementations

The approach of having an abstraction of isolation interface with powerful arrangement capabilities is extremely useful for teams/individuals that want to be able to switch between different isolation frameworks without causing too much ripple effect. 

However one must keep in there mind that the **Core** interface - `IFake` does not aim to be a union of all existing arrangement interfaces of numerous available isolation frameworks. 

That is not really useful and very fragile. 
Instead it maps the most frequent use cases and exposes them for any implementation. Note: it does not have support for properties arrangement yet. It is planned to be added in the Q1 2019.

There are two fully tested implementations: **Moq** and **LightMock** which work on each and every platform where .NET runs. The third one - **FakeItEasy** is planned to be supported in the Q1 2019.

# Possible usage

Prior to usage you should set the actual implementation you want to use. 

This is done with the following two lines of code:

```
Attest.Fake.Core.FakeFactoryContext.Current = new Attest.Fake.Moq.FakeFactory();
Attest.Fake.Core.ConstraintFactoryContext.Current = new Attest.Fake.Moq.ConstraintFactory();
```

The actual usage would look like the following:
```
var fake = FakeFactoryContext.Current.CreateFake<IService>();
fake.Setup(t => t.SomeMethod).Callback(SomeCallback);
```