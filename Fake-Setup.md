# Overview

There are case where multiple setup calls need to be chained together creating a fluent API. 

This need is addressed by the objects inside the **Setup** part of the **Attest** project

# Possible usage

This functionality is extremely useful when you want to attach different callbacks to the same method depending on the input parameters, external variable, order of invocation, etc. 

This use case arises when there's a need to create multiple unit tests for different outcomes of calling a method on some dependency. 

You would want to add a successful callback, or simulate an error, or even provide a case of never-ending method for long-running operations to test the timeout handling code.

A simple usage would look like the following:
```
protected override IServiceCall<IWarehouseProvider> CreateServiceCall(
            IHaveNoMethods<IWarehouseProvider> serviceCallTemplate) => serviceCallTemplate
            .AddMethodCallWithResult(t => t.GetWarehouseItems(),
                r => r.Complete(GetWarehouseItems))
            .AddMethodCallWithResult<Guid, bool>(t => t.DeleteWarehouseItem(It.IsAny<Guid>()),
                (r, id) => r.Complete(DeleteWarehouseItem(id)))
            .AddMethodCallWithResult<WarehouseItemDto, bool>(t => t.UpdateWarehouseItem(It.IsAny<WarehouseItemDto>()),
                (r, dto) => r.Complete(k =>
                {
                    SaveWarehouseItem(k);
                    return true;
                }))
            .AddMethodCall<WarehouseItemDto>(t => t.CreateWarehouseItem(It.IsAny<WarehouseItemDto>()),
                (r, dto) => r.Complete(SaveWarehouseItem));
```

A more elaborate usage would look like the following:
```
protected override IServiceCall<IJobProvider> CreateServiceCall(
            IHaveNoMethods<IJobProvider> serviceCallTemplate)
        {            
            return serviceCallTemplate
                .AddMethodCallWithResult<string, IEnumerable<ParameterDto>, string>(
                    t => t.Start(It.IsAny<string>(), It.IsAny<IEnumerable<ParameterDto>>()),
                    (r, a, p) =>
                    {
                        if (_startCallbacks.Count == 0)
                        {
                            WithStartCallbacks(new Dictionary<string, string>
                            {
                                {
                                    Guid.NewGuid().ToString(),
                                    string.Empty
                                }
                            });
                        }                       
                        foreach (var startCallback in _startCallbacks)
                        {
                            r.AddCallback(
                                string.IsNullOrWhiteSpace(startCallback.Value)
                                    ? (MethodCallbackBaseWithResult<string, IEnumerable<ParameterDto>, string>)new
                                        OnCompleteCallbackWithResult<string, IEnumerable<ParameterDto>, string>(StartJob)
                                    : new OnErrorCallbackWithResult<string, IEnumerable<ParameterDto>, string>(
                                        new Exception(startCallback.Value)));
                        }
                        return r;
                    })
                .AddMethodCall<string>(
                    t => t.Stop(It.IsAny<string>()),
                    (r, i) =>
                    {
                        //If there's no callbacks at all then we create one and assign it with new unique id
                        if (_stopCallbacks.Count == 0)
                        {
                            WithStopCallbacks(new List<string>
                            {
                                string.Empty
                            });
                        }
                        foreach (var stopCallback in _stopCallbacks)
                        {
                            r.AddCallback(string.IsNullOrWhiteSpace(stopCallback)
                                ? (MethodCallbackBase<string>)new
                                    OnCompleteCallback<string>(StopJob)
                                : new OnErrorCallback<string>(new Exception(stopCallback)));
                        }
                        return r;

                    })
                    .AddMethodCallWithResult<string, JobDto>(
                t => t.GetJob(It.IsAny<string>()),
                (r, i) => r.Complete(GetJob));
        }
```