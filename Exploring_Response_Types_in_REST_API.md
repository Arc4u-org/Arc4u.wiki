# Rest Api => Returning the right result.

From the [FluentResults](FluentResults-usage.md) usage we can learn how we code the happy and unhappy flow based on the fluent api on top of the FluentResult concept.  
Now when we expose a Rest api we have to return the correct answer based on the Result or Result\<T>. 

The code to handle this will be always the same and has been integrated in the framework.

## Result
For a Result we will have to return a 200 OK when the Result is a success, a ProblemDetails with a 40x when the Result is failed and a ProblemDetails with a 50x code when there was an exception.

Usually this will be something like:
```csharp

ActionResult objectResult = new BadRequestResult();
var result = await bl.DeleteAsync(id, cancellationToken).ConfigureAwait(false);
result
    .OnSuccess(() => objectResult = new NoContentResult())
    .OnFailed(_ => objectResult = new ObjectResult(res.ToProblemDetails()));

return objectResult;

```

For each method in a controller, you will have to repeat the code to handle the success or not and return the good information.  
- 204 OK when the response has no value but everything runs well.
- 40x with a ProblemDetails when the result is failed.
The ProblemDetails will be a ProblemValidationDetails when the error is a ValidationError coming from FluentValidation.
- 500 When there was an exception with a generic ProblemDetails.

To factorized this pattern and ensure consistency, extension methods have been created in the [Arc4u.AspNetCore.Results](https://www.nuget.org/packages/Arc4u.AspNetCore.Results) package.

The previous code become:

```csharp
return await bl.DeleteAsync(id, cancellationToken)
               .ToActionResultAsync()
               .ConfigureAwait(false);
```

### Minimal Apis.
With minmal apis, the signature of the api is different and can be:
A generic IResult.
A specific typed Results\<NoContent, ProblemHttpResult, ValidationProblem>.

To handle this, the framework duplicates the code for IResult and Results\<T>. Pay attention in the scenario of a typed result, you need to have the exact same signature than the Arc4u.Framework.

### Extension methods.

#### Controller-based api.

##### 204 NoContent.  
ToActionOkResult
ToActionOkResultAsync
##### 201 Created
ToActionCreatedResult
ToActionCreatedResultAsync

#### Controller-based api.

1) $IResult$ 

##### 204 NoContent.  
ToHttpOkResult
ToHttpOkResultAsync
##### 201 Created
ToHttpCreatedResult
ToHttpCreatedResultAsync 

2) $TypedResult$ 

##### 204 NoContent.  
ToTypedOkResult
ToTypedOkResultAsync
##### 201 Created
ToTypedCreatedResult
ToTypedCreatedResultAsync