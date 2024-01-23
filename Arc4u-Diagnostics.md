The Diagnostics package is serving to purposes:  
* OpenTelemetry
* Logging
  
As in all the packages available in Arc4u the purpose is not to implement what exists already but enhance or make code easier.  
  
What is in this package?
  
# Logging.
  
When we create a business application we have different categories of information:  
* Business information.
* Technical one.
* Monitoring.
  
Those 3 concepts are part of the Diagnostics library and can be used as is to enhance the .NET 6+ logging capabilities.  
The library is using the extension method .NET capabilities to extend the current .NET logging via a fluent API..  

The idea of the Arc4u logging feature is to add in a property bag information (build by the fluent api) to enrich the logging experience.  
By example, the category of a message: Business, Technical or Monitoring.  
  
How?  

The ILoggerExtensions class is extending the ILogger and ILogger<T> interfaces.  
This is adding in fact 3 methods to give a context regarding the "kind" or logging purpose.  
* Business.  
* Technical.  
* Monitoring.  

W
