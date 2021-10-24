The `FluentCommand` interface is the high level API of working with commands. It is responsible for configuring the command and what to do with the data received after a command is executed. The fluent command interface also handles how to handle error, instrument progress of a command, map results to other values and much more.

**Note**, for demonstration purposes on this page, we will mainly use `EventCommand` but same exact `FluentCommand` usage applies to all concrete implementations of all the other concrete commands including `RemoteCommand`, `GwtDispatchCommand`, `LocalCommand` and `ExternalCommand`.

# How FluentCommand works
The main premise of `FluentCommand` that a command _action_ object is sent from command client to a command _handler_, where a _result_ or an error (i.e. _exception_) is generated and returned back to the client. The client _fluent command_ then notifies user _listeners_ of the _result_, _error_, _progress_ and other _events_ taking place.

## Builtin commands
The **Fluent Command** library comes with two simple commands fully implemented for usage in production code, testing and we will use here extensively for demonstration purposes.

The first command is `PingCommand` which sends action data (a string) over to a `PingHandler` which optionally prefixes the data string with another prefix string (supplied in the handler's constructor) and returns the result as a plain POJO String. The `PingHandler` is simple enough where we can use it on both client and server sides.

The second command is `EchoCommand` which also sends a action string data over to an `EchoHandler`, which again optionally prefixes the data string with supplied prefix string (supplied in the handler's constructor) and returns the result. The two commands are very similar with the following exception. The `PingHandler` returns a plain old java String as result and `EchoCommand` returns an DOA `EchoResult` object that has the echo result string as a field.

## Using the `FluentCommand` interface/pattern
First lets setup the ping command so we can use it. The `PingCommand` is already supplied with the library and we will get into the instructions how to build commands in another section. For now lets learn how to use commands.

Lets setup and GWT `EventBus` where we can fire `PingCommands` to event `PingHandler`. The action object will be dispatched over the `EventBus` and routed to our `PingHandler`. The result will be returned via `FluentCommand` methods used.

This is how we setup the event bus and add our `PingHandler`.
```java
EventBus bus = new CommandEventBus();
bus.addHandler(EventCommand.type(), new PingHandler());
```
`EventCommands` are pretty simple to setup and they work on both client and server sides. Great for testing as you easily simulate data being returned from the server without actually having to configure and remote calls in your test code.
```java
EventCommand.newInstance(new PingCommand("Hello World!"), bus)
    .onSuccess((String result) -> GWT.log(result))
    .onFailure((Throwable caught) -> GWT.log(caught.getMessage())
    .execute();
```
This last bit, creates a new instance of the fluent command `EventCommand`, initialized with the `PingCommand` action object and sent over the supplied `EventBus`, but only after the command is executed, not before. 

Then registers two user listeners with methods `onSucess` and `onFailure`. One to handle when the command succeeds with a result and the second to handle any errors or exceptions thrown by the `PingHandler`. Both handlers simply log the result data or the error message to the browser's console or log file. Lastly, the command is executed with the `execute()` method. Until the `execute()` method is actually invoked, all we are doing is configuring the `FluentCommand` to respond after the command call is made.

## Command factory methods
To make things more readable and hide as much of the mundane details as possible, Fluent Command library, encourages the use of factory methods. For this purpose, we named the action object of the ping command, the `PingCommand` instead of the `PingAction`. In essence, the `EventCommand` or `RemoteCommand` concrete instances are hidden from our view, as they are irrelevant to our purpose. The command will be executed over one of these communication channels.

Our command example above simplifies to the following:
```java
PingCommand.ping("Hello World!", bus)
  .toString(GWT::log, GWT::log)
  .execute();
```
The static method `PingCommand.ping(String data, EventBus bus)` is a factory method that returns an `EventCommand` and hides the details of command creation. Similarly the static method `PingCommand.ping(String data)` is a factory method and omitting the `EventBus` parameter, we create a `RemoteCommand` that will send the same ping command over _GWT's RPC mechanism_ to the serve. Factory methods make it convenient and hide unnecessary details in our code.

The second change is the `toString(Consumer<String> success, Consumer<String> failure)` command method, that takes two parameters functional interfaces both of which consume a string. Both parameters are invoked with `GWT::log` method references. This is a convenience method just like the normal `Object.toString` method is for converting the contents of an object to a string. Instead here we convert the ping result and if an error occurs the error to a string and log it a console. 

Hint, an even simpler `toString(GWT::log)` accomplishes the same thing by supplying the `GWT::log` method reference for both _success_ and _error_, which ever one happens to be after command execution.
```java
PingCommand.ping("Hello World!", bus)
  .toString(GWT::log)
  .execute();
```
At this point we can't make this command and shorter, but the intention is still very clear.

## Group of methods on `FluentCommand` interface
The `FluentCommand` interface methods are grouped by functionality and follow certain coding standards that when understood will make using the API much easier.
* on[Bi]Success*() - functional methods for when the command succeeds and returns a result. This command group operates on the result, provides mappings and conditional processing of the result
* on[Bi]Failure*() - functional methods for when the command fails and throws an exception. This command group operates on Throwable exception objects but also provides many conditional and mapping variations
* onProgress() and onBusy() - functional methods that monitor command progress or boolean busy state
* peekBefore() - allows listener to respond to a command action right before it is executed
* map() - on success, maps the returned command's result to another type, for example extracting a significant field out of the original result and all subsequent onSuccess, toString methods will operate on the new mapped type
* modify() - allows a command to modified, used for complex command chaining
* executeAfter*() - chains multiple command executions to a parent. The child command is only executed when the command succeeds. This is very effective where multiple commands needs to be executed but they are dependent on completion of the previous one.

## Variations on method names
The author hopes that the consistency in method naming proves to be useful and makes it easier to memorize all the different functions these methods provide. Having said that there here are the general conventions on the varioutions of these emthods.
* The **If** suffix (i.e. `onSuccessIf`) - the method is made up of 2 components a _functional action_ and a _boolean condition_. The functional action is performed only when the condition evaluates to `true`. A few examples:
```java
.onSuccessIf(GWT::log, this::isVerbose) // Only when verbose flag is set in the App
.onFailureIf(e -> GWT.log(e.getMessage), false) // Never executed
.executeAfterIf(aDifferentCommand, result -> result.userName != null) // Only when userName supplied
```
Where the `GWT.log(String)` will be invoked only if the command _succeeds_, we have a _result_ and the method `this.isVerbose()` returns `true`. Similar rule applies to `onFailureIf`, etc...
  * The `*If(..., boolean b)` - this types of functions can essentially be turned on or off directly with the _boolean_ flag `b`.
  * The `*if(..., BooleanSupplier predicate)` - the predicate has to be evaluated after the command completes to determine if the functional action/operator is to be performed, as in the example `this::isVerbose` which of course is a method reference to `this.isVerbose()` but at command runtime
  * The `*if(...,Predicate<R> predicate)` similar to previous predicate but the command's result is provided to determine if the functional action/operation should be performed.