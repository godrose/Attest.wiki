# Motivation 

Testing an app could involve different techniques especially for the integration and end-to-end cases. The testing process could involve several modules to be loaded, different build configurations, automatic services management, etc. This flow can have some boilerplate code for bootstrapping the process. This is where having base bootstrapper can come in handy.

# Sample usage

```
internal sealed class Bootstrapper : 
        BootstrapperBase, 
        IExtensible<Bootstrapper>,
        IExtensible<IHaveRegistrator>, 
        IAssemblySourceProvider
    {
        private readonly ExtensibilityAspect<IHaveRegistrator> _registratorExtensibilityAspect;
        private readonly ExtensibilityAspect<Bootstrapper> _thisExtensibilityAspect;
        private readonly DiscoveryAspect _discoveryAspect;

        public Bootstrapper(IDependencyRegistrator dependencyRegistrator) : base(dependencyRegistrator)
        {
            _thisExtensibilityAspect = new ExtensibilityAspect<Bootstrapper>(this);
            UseAspect(_thisExtensibilityAspect);
            _registratorExtensibilityAspect = new ExtensibilityAspect<IHaveRegistrator>(this);
            UseAspect(_registratorExtensibilityAspect);
            _discoveryAspect = new DiscoveryAspect(CompositionOptions, GetType());
            UseAspect(_discoveryAspect);            
        }

        public IHaveRegistrator Use(IMiddleware<IHaveRegistrator> middleware) => _registratorExtensibilityAspect.Use(middleware);

        public Bootstrapper Use(IMiddleware<Bootstrapper> middleware) => _thisExtensibilityAspect.Use(middleware);

        IEnumerable<Assembly> IAssemblySourceProvider.Assemblies => _discoveryAspect.Assemblies;

        public override CompositionOptions CompositionOptions => new CompositionOptions
        {
            Prefixes = new[]
                {"SomeNamespace"}
        };
    }
```

Here you can see how the base bootstrapper provides some default aspects and allows us to add more aspects for the actual bootstrapper. At the end we have an object that is able to gather some modules and is open for extension using middlewares. This is further used by the dedicated `Startup` class

```
internal sealed class Startup : IInitializable
    {
        private readonly IIocContainer _iocContainer;

        public Startup(IIocContainer iocContainer)
        {
            _iocContainer = iocContainer;
        }

        public void Initialize()
        {
            var bootstrapper = new Bootstrapper(_iocContainer);
            bootstrapper
                .Use(new RegisterCustomCompositionModulesMiddleware<Bootstrapper, IDependencyRegistrator>())
                .Use(new RegisterResolverMiddleware<Bootstrapper>(_iocContainer))               
                .Use(new UseLifecycleMiddleware<Bootstrapper>());
            bootstrapper.Initialize();
        }
    }
```