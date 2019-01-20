# Motivation

Handling fake data layer leads to new patterns emerging amongst which are the builders, data storage and more. As the builders are the means of passing data between different layers there is a need in dedicated handers for this bidirectional process

# Sample usage

```
internal sealed class Module : ProvidersModuleBase<IServiceCollection>
    {                 
        protected override void RegisterProviders(IServiceCollection dependencyRegistrator)
        {
            var builders = BuildersCollectionHelper.FillMissingBuilders(
                ConventionsHelper.FindContractToBuilderMatches().Values.ToArray(),
                BuilderFactory.CreateBuilderInstance);
            dependencyRegistrator.RegisterBuilders((dr, t, b) => dr.AddTransient(t, c => b.Build()),
                ConventionsHelper.FindContractToBuilderMatches(), builders);
            dependencyRegistrator.RegisterBuilders((dr, t, b) => dr.AddSingleton(t, c => b),
                ConventionsHelper.FindSimulatorToBuilderMatches(), builders);           
        }
    }
```

Here you can see a composition module which is responsible for registering builders into the app container. It inherits from the base class which handles the boilerplate code.

Another possible usage would be adding the builders to the context and then serializing the whole collection for further use