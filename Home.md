**WH.SimpleMediator** is an Open Source library with the objective of decoupling .net projects, acting as a message mediator. Multiplatform, with support for `netstandard2.1`.

## Setup

Install the package via NuGet first: 
`Install-Package WH.SimpleMediator`

WH.SimpleMediator directly references `Microsoft.Extensions.DependencyInjection` leveraging `IServiceProvider`. Typical usage is to use `IServiceCollection` directly:

```csharp
services.AddSimpleMediator(cfg => {
    cfg.RegisterServicesFromAssemblies(typeof(Program).Assembly);
});
```

This method registers the interfaces:

- `IMediator` as transient
- `IRequestHandler<,>` concrete implementations as transient
- `INotificationHandler<>` concrete implementations as transient

To register behaviors:

```csharp
services.AddSimpleMediator(cfg => {
    cfg.AddPipelineBehavior(typeof(ValidationCommand<,>));
    cfg.AddPipelineBehavior(typeof(LoggerCommand<,>));
});
```

## Basics

WH.SimpleMediator has two kinds of messages it dispatches:
* Request/response messages, dispatched to a single handler
* Notification messages, dispatched to multiple handlers

### Request/response

The request/response interface handles both command and query scenarios:
```csharp
public record ExampleCommand(Guid Id, string Message) : IRequest<string> { }
```
```csharp
public record ExampleQuery(Guid Id, string Message) : IRequest<string> { }
```
Next, create a handler:
```csharp
public sealed class ExampleHandler : IRequestHandler<ExampleCommand, string>
{
    public Task<string> Handle(ExampleCommand request, CancellationToken cancellationToken)
    {
        return Task.FromResult("Command proccessed successfully");
    }
}
```
```csharp
public sealed class ExampleHandler : IRequestHandler<ExampleQuery, string>
{
    public Task<string> Handle(ExampleQuery request, CancellationToken cancellationToken)
    {
        return Task.FromResult("Query executed successfully");
    }
}
```

Finally, send a message through the mediator:

```csharp
var response = await mediator.Send(new ExampleCommand(Guid.NewGuid(), "Message"));
Debug.WriteLine(response); // "Command proccessed successfully"
```
```csharp
var response = await mediator.Send(new ExampleQuery(Guid.NewGuid(), "Message"));
Debug.WriteLine(response); // "Query executed successfully"
```

### Notifications

For notifications, first create your notification message:

```csharp
public record ExampleEvent(Guid Id, string Message) : INotification { }
```

Next, create zero or more handlers for your notification:

```csharp
public sealed class ExampleEventHandler : INotificationHandler<ExampleEvent>
{
    public Task Handle(ExampleEvent notification, CancellationToken cancellationToken)
    {
        return Task.CompletedTask;
    }
}
```

Finally, publish your message via the mediator:

```csharp
await mediator.Publish(new ExampleEvent(Guid.NewGuid(), "Message"));
```

### Behaviors

The behavior interface can be used for executions pre or pos the request handler:
```csharp
public class ValidationCommand<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
    where TResponse : Result
{
    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken cancellationToken)
    {
        //Implement Validation

        return await next(cancellationToken);
    }
}
```
```csharp
public class LoggerCommand<TRequest, TResponse>(ILogger<LoggerCommand<TRequest, TResponse>> logger) : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
    where TResponse : Result
{
    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken cancellationToken)
    {
        logger.LogInformation("Start Command");

        var result = await next(cancellationToken);

        logger.LogInformation("End command");

        return result;
    }
}
```
