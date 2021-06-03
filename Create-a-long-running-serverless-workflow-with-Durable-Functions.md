# What is a durable function?
* Extension of functions which performs long-lasting stateful operations
* Allows benefits of serverless hosting but Azure takes care of the activity monitoring, synchronisation and runtime concerns
* Cost effective means of implementing complex workflows in the cloud
* Easily enable event driven code
* Can be chained like normal functions, leading to patterns like fan-out/fan-in so one function can act as orchestrator for many others then gather and return result(s)
* State is managed for you: No need to write your own boilerplate to save state in long-running functions
* Orchestration functions also provide the following benefits:
  * Workflows can be defined in code rather than JSON descriptions or using GUIs
  * Functions can be called for synchronously and asynchronously. Output from called functions is saved locally and can be passed to toher functions later
  * Azure checkpoints progress automatically when function awaits. Azure may choose to dehydrate the function and save state while waiting. this reduces cost and resource usage. When function starts running again, Azure automatically rehydrates and restores state.

# Function Types
* Client
  * Entry point for creating and instance of a durable functions orchestration. 
  * Can run in response to events from many sources (HTTP, messages arriving on queue, event in an event stream etc). 
  * Can write in any supported language
 * Orchestrator
  * Describe how actions are executes and the order in which they are run
  * Written in code
  * Supports C# and JavaScript
* Activity
  * Basic units of work
  * Contains the actual work being performed

# Application Patterns
* Function chaining
  * Workflow executes a sequence of functions in a specified order
  * Output of one function is applied to the input of the next in sequence
  * Output of final function is used to generate result
* Fanout/fan in
  * Runs multiple functions in parallel and waits for all functions to finish
  * Result of parallel executions can be aggregated or used to compute final result
* Async HTTP APIs
  * Adresses the problem of coordinating state of long-running operations with external clients
  * HTTP call can trigger long-running action
  * Then redirects client to status endpoint
  * Client can learn when done by polling endpoint
* Monitor
  * Implements a recurring procxess in a workflow, possibly looking for a change in state
  * Could use this to poll until specific conditions are met (possibility of chaining this with async HTTP to poll a status endpoint?)
* Human Interaction
  * Combines automated processes that also involve some human interaction
  * Example: Approval process
  * Can be awkward - humans are not as available and responsive as automated interactions
  * Can incorporate this kind of interaction with timeouts and compensation/fallback logic that runs if human fails to interact correctly with specified time

# Comparison with Logic Apps
| Durable Functions | Logic Apps |
|-------------------|------------|
| Code-first (imperative) | Design-first (declarative) |
| ~12 built-in binding types. Custom bindings possible | Many connectors. Enterprise integration packs for B2B. Custom connectors possible |
| Each activity is a function. Write code for activities | Many ready-made actions. Integrate custom logic through custom connectors |
| Monitor with app insights | Azure portal, Azure Monitor logs |
| Managed via REST API or IDE | Managed via portal, REST API, PowerShell, IDE |
| Can run locally or in the cloud | Run only in the cloud |
