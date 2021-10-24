The `FluentCommand` interface is the high level API of working with commands. It is responsible for configuring the command and what to do with the data received after a command is executed. The fluent command interface also handles how to handle error, instrument progress of a command, map results to other values and much more.

**Note**, for demonstration purposes on this page, we will mainly use `EventCommand` but same exact `FluentCommand` usage applies to all concrete implementations of all the other concrete commands including `RemoteCommand`, `GwtDispatchCommand`, `LocalCommand` and `ExternalCommand`.

# How FluentCommand works
The main premise of `FluentCommand` that a command _action_ object is sent from command client to a command _handler_, where a _result_ or an error (i.e. _exception_) is generated and returned back to the client. The client _fluent command_ then notifies user _listeners_ of the _result_, _error_, _progress_ and other _events_ taking place.

## Builtin commands
The **Fluent Command** library comes with two simple commands fully implemented for usage in production code, testing and we will use here extensively for demonstration purposes.

The first command is `PingCommand` which sends action data (a string) over to a `PingHandler` which optionally prefixes the data string with another prefix string (supplied in the handler's constructor) and returns the result as a plain POJO String. The `PingHandler` is simple enough where we can use it on both client and server sides.

The second command is `EchoCommand` which also sends a action string data over to an `EchoHandler`, which again optionally prefixes the data string with supplied prefix string (supplied in the handler's constructor) and returns the result. The two commands are very similar with the following exception. The `PingHandler` returns a plain old java String as result and `EchoCommand` returns an DOA `EchoResult` object that has the echo result string as a field. 
 