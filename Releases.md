# Arc4u 8.1.0

What's new:
* Update to the latest nuget packages.
* Add Extension methods in Arc4u.Standard.Results to enhance the FluentResult library.
* Improve Dapr Cache by adding a Settings section with a Name property to connect to the yaml Metadata component name for a Dapr Store.
* Fix an issue concerning the Json decryptor file. This fix let you add more than one decryptor and use this in other context than AspNet Core.
* Improve the ILogger AddIf extension methods/ The old one is now marked as obsolete and the new one uses a Func<ValueType>.
* Add a default scheme for Core services to have a better behavior (like 403 status code)...
* The ActivityId used is now moved from the AppPrincipal to IApplicationContext implementation.
* Refactoring of the RootCertificateExtractor for gRPC scenario.
* Do not use directly in the code the X509CertificateLoader but the interface one: IX509CertificateLoader.

# Arc4u 8.2.0

## What's new:
* Added extension methods to ease the usage of FluentResults.
* Added extension methods to return from a FluentResult the corresponding HTTP result: Ok, NoContent, HttpProblemDetails, HttpValidationProblemDetails, and Created (with or without a location URL).

## What's touched:
* Updated to the latest NuGet packages:
    * System.IdentityModel.Tokens.Jwt => CVE-2024-21319 Moderate severity.
    * Microsoft.Identity.Client => CVE-2024-27086 Low severity, CVE-2024-27086 Low severity.
    * System.Text.Json => 8.0.4
* Capability to encrypt and decrypt long text (> 62 characters).
* Capability to disable the Audience check for OpenId and OAuth2 scenarios.
  * ValidateAudience can be set in the application settings file to false or true; the default is true.
* Support for minimal API => at least this was tested and it works.
* JwtHttpHandlers in Arc4u.Standard.OAuth2.AspNetCore.Authentication. The try-catch is removed so any exceptions are not swallowed, easing the debugging.
* PR 108: Marked the method injecting the IScopedServiceProviderAccessor as obsolete and moved to IServiceProvider. The idea is to hide the IScopedServiceProviderAccessor and manage the complexity of this implementation (how and when to use it) at the level of the framework.
* PR 109: Added capability for OIDC and OAuth2 to use a specific certificate via a specific instance of the x509CertificateLoader.
* Scopes: In 8.1.0, when adding OIDC configuration, the 2 default scopes are added by default: openid and offline_access.
  > **Now you have to add them manually.** The objective is to not be blocked if your identity provider is rejecting a specific scope (openid and/or offline_access).

# Arc4u 8.2.1

This minor version is fixing an issue regarding k8s deployment and end of tls commnication.
When a service is performing an OpenID Connect authentication aspnet core is taking the protocol used to connect it.
In k8s, often the tls communication is ended at the level of the ingress layer.

## What's touched:
During the OpenID Connect authentication an OpenIdConnectEvents is generated, Arc4u has its own implementation of the event: StandardOpenIdConnectEvents.

The change now will force an https request to the authority even if the protocol is http. There is one exception where this is allowed and this is for http://localhost.

```csharp

    [GeneratedRegex(@"\b(?:http:\/\/localhost|https:\/\/)\b", RegexOptions.IgnoreCase)]
    public static partial Regex HttpRegex();

    public override Task RedirectToIdentityProvider(RedirectContext context)
    {
        // force https for redirect uri but for localhost.
        if (!HttpRegex().IsMatch(context.ProtocolMessage.RedirectUri))
        {
            context.ProtocolMessage.RedirectUri = context.ProtocolMessage.RedirectUri.Replace("http://", "https://");
        }

        // Has been introduced for AzureAD => works also for Keykloack.
        context.ProtocolMessage.State = Guid.NewGuid().ToString();
        return base.RedirectToIdentityProvider(context);
    }

````

# Arc4u 8.3.0

The Arc4u framework has undergone a major modernization and cleanup initiative. Key themes include:

- ✅ **Migration to .NET 9.0**  
- ❌ **Removed `.NET 6.0` framework targets**
- 📦 **Package upgrades** and dependency alignment  
- ⚙️ **CI/CD modernization** with updated GitHub Actions  
- 🧪 **Improved validation handling** and **unit test coverage**  
- 🧼 **Code quality refactoring** across logging, caching, DI, and controller logic  
- 🔐 **Security & configuration enhancements**

---

## 📌 Pull Requests Implemented

| PR | Title | Author |
|----|-------|--------|
| #151 | Create the `IAuditEntity<TAuditedBy, TAuditedOn>` interface | @fred2u |
| #146 | Add retry mechanism to `CredentialTokenProvider` | @vvdb-architecture |
| #147 | Update `BlazorController` for new auth model | @vvdb-architecture |
| #148 | Add warning for zero-size storage limits | @vvdb-architecture |
| #145 | Major refactor: remove `.Standard`, DI cleanup, AOT prep | @fred2u, @Gilles Flisch |

---

## 🛠️ Technical Improvements

### 🧪 Testing
- Added & refactored unit tests for `ValidationProblemDetails`
- Cleaned obsolete warnings in test projects
- Improved test isolation by removing legacy fixtures

### ✅ Validation
- Grouped validation errors by `Severity` instead of `Code`
- Enhanced formatting of `ValidationProblemDetails`
- Added implicit conversions for streamlined Result usage

### 🔄 Dependency Injection
- Simplified and modernized DI adapters
- Added registration tooling using `[Export]` attributes
- Dropped legacy `.Standard` patterns in favor of clearer separation

### 💾 Caching
- Improved `DaprCache` and `MemoryCache` with:
  - Culture-aware TTL
  - Nullable support
  - Better error diagnostics

### 🧼 Cleanup & Refactor
- Removed `.NET 6.0` framework targets
- Cleaned unused projects, deprecated attributes, and dead code
- Renamed and consolidated SDK projects

---

## 🔍 Framework & Package Updates

| Package | From → To |
|---------|-----------|
| .NET SDK | 8.0 → 9.0 |
| System.Text.Json | 8.0.5 → 9.0.0 |
| Microsoft.Extensions.Hosting | 8.0.1 → 9.0.0 |
| Microsoft.AspNetCore.Authorization | 8.0.0 → 9.0.0 |
| Dapr.Client | 1.13.1 (still current) |

# Arc4u 8.3.1

Fix issue regarding MetaDataAddress.
Previously, the code directly accessed oidcOptions.DefaultAuthority.MetaDataAddress to check for nullability. This approach was problematic because the MetaDataAddress might not have been properly initialized or derived from the DefaultAuthority URL in certain scenarios.

# Arc4u 8.3.2

The recent changes focus on:

- ✅ Strengthening **authentication and token management**
- 🔐 Enhancing **OIDC validation and refresh token flow**
- 🧼 Refactoring core utility classes like `Bound<T>`, `Interval<T>`, and `Period`
- ⚙️ Improving **logging**, **configuration options**, and **claims filtering**
- 🚀 Supporting **Minimal APIs** and refining **gRPC interceptors**
- 🧪 Expanding and updating **unit test coverage**

---

## 🚀 Implemented Features & Key Changes

### 🔐 Authentication & Authorization Enhancements

#### OIDC Token Validation
- Added **audience and authority validation** in `TokenResponseReceived`
- Failures now yield more explicit error messages

#### Refresh Token Management
- Introduced `RefreshTokenLifetime` (default: 90 days) in:
  - `OidcAuthenticationOptions`
  - `OidcAuthenticationSectionOptions`
- Standardized token expiration logic in `StandardCookieEvents` and `RefreshTokenProvider`
- Refactored `ITokenRefreshProvider`, `OidcTokenProvider`, and `RefreshTokenProvider` for clarity

#### Bearer Token Handling
- Removed generic error descriptions in `StandardBearerEvents` challenge flow for clearer failure messages

#### Cookie Authentication Events
- Enhanced logging
- Removed redundant logic during token refresh and principal rejection

#### OpenID Connect Events
- `StandardOpenIdConnectEvents` now leverages `IOptionsMonitor`
- Improved error messages for `OnRemoteFailure`

---

### 🪪 Claims Transformation & Filtering

- Configurable:
  - `tokenExpirationClaimType`
  - `ClaimsToExclude` via `ClaimsFillerOptions`
- `AddClaimsFillerExtension` now:
  - Includes `DefaultClaimsToExclude`
  - Validates new options and supports fallback to OpenID settings
- `OpenIdBearerInjectorMiddleware` updates `ClaimsIdentity.BootstrapContext`

---

### 🔗 gRPC Interceptors

#### AuthorizationInterceptor
- Removed dependency on deprecated `GrpcMethodInfo` and `ServiceAspectAttribute`

#### OAuth2Interceptor
- Improved token injection logic based on `AuthenticationType` and current identity

---

### 📊 Logging & Monitoring

- `LogMonitoringTimeElapsedMiddleware` now supports **Minimal APIs** by dynamically resolving `MethodInfo` from endpoint metadata

---

### 🧰 Core Utilities & Data Structures

#### `Bound<T>`
- Improved nullability and internal API safety
- Setters for `Type`, `Direction`, `Value` made internal
- Enhanced `ToString()` for null values (`Bound.Infinity`)
- Simplified `GetHashCode()`
- Improved `CompareTo()` with proper infinity/null checks
- `InitializeBounds` and `InitializeEnumBounds` now handle nullable edge cases

#### `Interval<T>`
- Simplified `GetHashCode()`

#### `Period`
- Updated `ToString()` formatting for bound values

---

### ✅ Unit Testing

#### New Test Suites
- `ClaimsFillerOptionsTests.cs`
- `IntervalTests.cs`
- `PeriodTest.cs`

#### Enhancements
- Added validation test for `OidcAuthenticationSectionOptions` loading in `AuthenticationOptionsTests.cs`

---

### 🖼️ Blazor

- In `BlazorMsalTokenProvider`, removed premature null check on `_applicationContext.Principal` for improved stability

---

## 📌 Pull Requests Implemented

| PR | Title | Author |
|----|-------|--------|
| #151 | Add `IAuditEntity<TAuditedBy, TAuditedOn>` interface | @fred2u |
| #146 | Add retry mechanism for STS token access | @vvdb-architecture |
| #147 | Update BlazorController for new auth config | @vvdb-architecture |
| #148 | Add warning for zero-size storage limits | @vvdb-architecture |
| #145 | Major DI and performance refactor; remove `.Standard` | @fred2u, @Gilles Flisch |







