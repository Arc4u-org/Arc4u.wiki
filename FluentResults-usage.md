# Using FluentResults with Arc4u!

In modern development the way to code the logic is changinfg from happy path + exception to Result and exceptions only when something non predictable arose (like a network issue).  
Basically the result is an object that have 2 states: Ok or not OK.  
Arc4u is using [FluentResults](https://github.com/altmann/FluentResults) to manage this.  
>So what Arc4u is adding to this existing concept?

The problem with Result is from my opinion the extra number of if/else statements in our code to handle each time if method used IsSuccess or IsFailed. And when the result is Ok, we can have to test if the value is null or not.  
I start to realize that a common scenario becomes long to implement and less readable.  

I was then adding extension methods to Result or Result\<T> to be more concentrated on the business implementation in a fluent way.

## Result extension methods.

With the Result type I have no content only the information that the action was running well or not and based on this I will perform or not some other actions.

```csharp

// if else

var result = await db.SaveAsync(...);
if (result.IsSuccess)
{
    // do next logic with maybe other results...
    // Synchronous or asynchronous
}
else
{
    // log information or report a ProblemDetails to the user of the Api...
}

// With the usage of the fluent we can build a code more elegant.

await db.SaveAsync(...)
        .OnSuccess(() =>
        {         
            // do next logic synchronously with maybe other results...
        })
        .OnSuccessAsync(async () =>
        {
            // perform asynchronous call here!
        })
        .LogIfFailed()
        .OnFailed( _ =>
        {
            // Report a ProblemDetails to the user of the Api...
        })
        .OnFailedAsync(async () =>
        {
            // perform asynchronous call here!
        }).ConfigureAwait(false);


```

The 

## With Result\<T>?

When working with an entity, different scenarios can arise depending on whether the data is null or not. To ease that, 2 other extra extension method exists: OnSuccessNull(Async) and OnSuccessNotNull(Async).


```csharp

await db.CreateAsync(...)
        .OnSuccess((entity) =>
        {   
            // entity can be null here. Only IsSuccess is checked to go here.      
            // do next logic synchronously with maybe other results...
        })
        .OnSuccessAsync(async (entity) =>
        {
            // perform asynchronous call here!
        })
        .OnSuccessNull(() =>
        {
            // Do what you need synchronously when the result is a success but the data is null.
        })
        .OnSuccessNullAsync(() =>
        {
            // Do what you need asynchronously when the result is a success but the data is null.
        })
        .OnSuccessNotNull((entity) =>
        {
            // Do what you need synchronously when the result is a success but the data is not null.
        })
        .OnSuccessNotNullAsync((entity) =>
        {
            // Do what you need asynchronously when the result is a success but the data is not null.
        })                
        .LogIfFailed()
        .OnFailed( _ =>
        {
            // Report a ProblemDetails to the user of the Api...
        })
        .OnFailedAsync(async () =>
        {
            // perform asynchronous call here!
        }).ConfigureAwait(false);

```

## FluentResults and IError.

FluentResult natively add 2 implementation of IError: Error and ExceptionalError.

Reporting exceptions is done by adding an ExceptionalError => result.WithError(exceptionError).

### ProblemDetailError
When we are resulting a problem to a consumer of API, the best is to report a ProblemDetails (see RFC 7807). So it becomes possible to give a Detail, Title but also a Type, etc...
This is the reason Arc4u is bringing the concept of [ProblemDetailError](https://github.com/GFlisch/Arc4u/tree/develop/8.2.0/src/Arc4u.Standard.Results/ProblemDetailError.cs).  
This is a specific error with all the attributes needed to build a ProblemDetails message to give back to the consumer of the Api.  

### ValidationError
Another concept added by Arc4u is the [ValidationError](https://github.com/GFlisch/Arc4u/blob/develop/8.2.0/src/Arc4u.Standard.Results/Validation/ValidationError.cs) to report an error from a ValidationResult (concept coming from the [FluentValidation](https://docs.fluentvalidation.net/en/latest/) library).

This will be used to report another implementation of the RFC 7807 but containing a specific collection of Errors.

# HttpResult, IResult extension methods.

To continue on the same idea, based on the result concept, other fluent extension methods have beed added to Arc4u to ease the return of the corresponding HttpResult like: Ok, Ok<T>, Create<T>, NoContent, HttpProblemDetail or HttpValidationProblemDetail.

## Syntax

