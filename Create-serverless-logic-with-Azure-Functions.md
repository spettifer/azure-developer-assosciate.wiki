Please note - some of the course screengrabs and descriptions of the routes through the blades in the portal appear to be out of date. The course suggests you use JavaScript or Powershell Core but use what you want - I used C# in places (because it's the best of course) and it is still easy enough to follow along, and indeed some examples seem to be given in C# as well as PS and JS. However the examples are simple enough that following along in any language should be straightforward enough.
	
	
* Azure Functions - function as a service
* Host and execute business logic in a scalable without provisioning extra infrastructure
* Charged based on usage, not a reserved capacity like an app service SKU
* Many popular languages supported: C#, F#, JavaScript, TypeScript, Python, Powershell Core
* Support for Nuget and NPM
* Function executions are stateless by default: If you want to retain any state between executions you must persist this yourself somewhere suitable
* Event driven and run in response to an event (aka trigger)
* Input and output bindings remove the obligation to write boilerplate code to listen for the various triggering events or code to access output destinations
* Important limitations to remember:
    * Default timeout of 5 minutes, configurable to 10. If you need more time, functions are not for you
    * If your function will be executed frequently there will be a threshold at which the usage cost may exceed that of a fixed resource such as a VM or other hosting solution
    * Autoscaling will only create one extra instance every 10 seconds up to a maximum of 200 instances, although instances can service multiple concurrent executions
    * Scaling may be influenced by trigger choice
* You can create a function that is not really serverless by choosing the App Service Plan SKU. You will be responsible for managing these resources but this does remove timeout limitations and is a more efficient model if you need continuous execution
* Functions, although stateless, do require a storage account to store state for managing trigger execution and logging etc
* Bindings are declarative ways to connect to data and services
