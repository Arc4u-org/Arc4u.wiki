The Diagnostics package is serving to purposes:  
* OpenTelemetry
* Logging
  
As in all the packages available in Arc4u the purpose is not to implement what exists already but enhance or make code easier.  
  
What is in this package?
  
# Logging.

The target of the Logging model in Arc4u is to enrich the current .NET framework capability via a fluent Api modelized like this:

```mermaid
---
title: Arc4u Fluent Api
---
stateDiagram
    direction LR
    [*] --> ILogger
    ILogger --> ILoggerExtension
    ILoggerExtension --> Technical
    ILoggerExtension --> Business
    ILoggerExtension --> Monitoring
    
    [*] --> ILogger<<>>
    ILogger<<>> --> ILoggerExtension
    
    ILoggerExtension --> Technical<<>>
    ILoggerExtension --> Business<<>>
    ILoggerExtension --> Monitoring<<>>

    Technical --> CommonFromLogger
    Business --> CommonFromLogger
    CommonFromLogger --> From<<T>>
    CommonFromLogger --> From(type)
    CommonFromLogger --> From(object)
    From<<T>> --> CommonMessageLogger
    From(type) --> CommonMessageLogger
    From(object) --> CommonMessageLogger

    Technical<<>> --> CommonMessageLogger
    Business<<>> --> CommonMessageLogger
    Monitoring<<>> --> CommonMessageLogger

    CommonMessageLogger --> Debug
    CommonMessageLogger --> Information
    CommonMessageLogger --> Warning
    CommonMessageLogger --> Fatal
    CommonMessageLogger --> Exception
    CommonMessageLogger --> LogDebug
    CommonMessageLogger --> LogInformation
    CommonMessageLogger --> LogWarning
    CommonMessageLogger --> LogFatal
    CommonMessageLogger --> LogException

    LogDebug --> Log
    LogInformation --> Log
    LogWarning --> Log
    LogFatal --> Log
    LogException --> Log

    Debug --> CommonLoggerProperties 
    Information --> CommonLoggerProperties 
    Warning --> CommonLoggerProperties 
    Fatal --> CommonLoggerProperties 
    Exception --> CommonLoggerProperties 

    CommonLoggerProperties --> Add()
    CommonLoggerProperties --> AddIf()
    CommonLoggerProperties --> AddStacktrace

    Add() --> CommonLoggerProperties
    AddIf() --> CommonLoggerProperties

    Add() --> Log
    AddIf() --> Log
    AddStacktrace --> Log

    CommonLoggerProperties  --> Log
  
    Log --> [*]
```
  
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

The class returned from this extension differs from the context. What does it means?  
If you are using the ILogger interface, the extension method will ask to specify the class (context) the logging is done via the method From managed by the CommonFromLogger class. You can give the type from 3 different way:  
1. From\<T\>.  
2. From(type).  
3. From(object instance).  
  
On the other side, when you are using the ILogger<T>, we know already the context and we don't need to ask the From. This is why the ILoggerExtension class is not returning the CommonFromLogger but directly the CommonMessageLogger class.  
  
This class gives you the capability to express the level of message you want to address:  
1. Debug / LogDebug.  
2. Information / LogInformation.  
3. Warning / LogWarning.  
4. Fatal / LogFatal.  
5. Error / LogError.  
6. Exception / LogException. => exception is just same as Error but with the information of the exception!  

So the fluent api let you build this kind of statement: 
* logger.Technical().From\<T\>.LogDebug(""); ==> with ILogger.   
* logger.Technical().LogDebug(""); ==> with ILogger\<T\>.  
  
What is the difference between Debug and LogDebug?  
LogDebug method ends the logging experience and logs the information to the output defined.  
  
When using the Debug entry another fluent experience starts and let you enrich your logging by adding extra information.  
What does it means?  
When we used the standard .NET logging experience we can use the Log Message Template letting you build a message with variables but also adding the variables as a key/value pair in the message envelope sends to the logging provider you have chosen.  
Meaning that on your logging product (like Seq for example) you can see the keys/values added to the log entry.  
This is great and supported by the Arc4u Diagnostics package but there is also another interesting feature in the diagnostics package letting you adding key/value without having to add this in the message template (and then visible in the message).  
  
The Debug, Information, etc... methods are returning a CommonLoggerProperties class with the following methods:  
* Add(string key, [int or string or double or bool] value)
* AddIf(bool, string key, Func\<[int or string or double or bool]\> value)  
* AddStackTrace(string)  
* Log()  

Add is adding the key/value and AddIf gives you the capability to add only if a condition is reached.  
  
AddStackTrace let you add stacktrace as a key.  
  
Finally we have to say that we want to log the message and this is done by calling the Log() method.  
So the fluent api logging experience become:  
* logger.Technical().Debug("Message {key1}", value1).Add(key2, value2)...AddIf(condition x, key x, value x)....Log();  
There is no restriction regarding the number of Add or AddIf statements.  

The logging provider will receive:  
* The message  
* key1, value1  
* key2, value2
* key x, value x
  
### IAddPropertiesToLog?
  
What is the purpose of the interface? 
  
Each time we perform a logging you can have the wish to add some properties on each message.  
This is the purpose of the interface that you have to register (Arc4u.Diagnostics is expecting this and a default implementation exist in the Arc4u.Standard package). The default implementation is adding for you the user context so you know who is executing this piece of code.  

## Serilog

Serilog is one of the best .NET logging library and the Guidance is generating code to use Serilog as a logging provider.  
The good thing with Serilog is the capability to [Sink](https://github.com/serilog/serilog/wiki/Provided-Sinks) the logging to different providers.  
It means that Serilog is a provider from .NET point of view but you have to configure at least one sink provider to see you messages.  




 


