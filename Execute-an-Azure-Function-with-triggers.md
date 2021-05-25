# Triggers
* Define how a function is invoked
* Every function must have exactly one trigger
    * If you want more triggers you must create a new function for each trigger type and share the function code
* Common types
    * Http
    * Timer
    * Blob
    * Queue
    * Cosmos DB
    * Event Hub
* Binding is a connection to data within function
* Can have input and output bindings
* Bindings are optional: You can have zero, one or more than one in a single function
	
# Timer Trigger
* Requires:
    * A timestamp param name
    * A CRON expression for the interval(e.g. 0 */5 * * * * which is every five minutes, on the minute)

# Http Trigger
* Responds to an http request
* Authorised by supplied key or can allow anonymous access
* Can restrict supported verbs
* Can return data to caller
* Can receive data as any other http request (query string or body)
* Supports URL route templates
* Auth
    * Three levels:
        * Anonymous
        * Function
        * Admin
    * Function restricts access to specific function
    * Admin host level and grants access to all functions in function app
    * If a function is set to 'function' level, either a function or host key is required.
    * If a function is set to 'admin' level, a host (or 'master') key is required

# Blob Trigger
* Executes when a file is uploaded or updated in blob storage, location of which you specify
* Path is both the location (blob container) being monitored and a filter for blobs, e.g. `container-name/{name}` identifies all blobs in the container, whereas `container-name/{name}.png` would be all png files in the container
* Name is passed to your function when the trigger is activated