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
The library is using the extension method .NET capabilities for this.  

How?  

The ILoggerExtensions class is extending the ILogger and ILogger<T> interfaces.  
This is adding in fact 3 methods:  
* Business.  
* Technical.  
* Monitoring.  
  
Business and Technical are returning all the same class: CommonFromLogger with an enum specifying the category (Business or Technical).   
The CommonFromLogger purposes is to retrieve the type of the object we want refer in the logging. It can be specified explicitly by using the method From<T> or From(type).  
But most of the time this will be used    
