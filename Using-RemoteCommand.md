The most frequently used command will be the `org.easylibs.gwt.command.remote.client.RemoteCommand` found in the `CommandRemote` module. This is the command that performs a remote call from the client to the server to execute your command. 

# How it works
The client creates a command action, a subclass of a `CommandAction` interface which contains the details about the command call.

Here are the steps:
1. Create a concrete _POJO_ class that implements the `CommandAction` interface. The `CommandAction` interface extends GWT `IsSerializable` interface which makes the action object serializable.
2. Under `RemoteCommand`, the commands result does not require implementation of any predefined interface as long as its serializable by either `IsSerializable` or standard `java.io.Serializable` interface. However it is common to extend the `CommandResult` interface for all except the most trivial commands. Two such trivial commands are included with the base **Fluent Command** library implementation, the `PingCommand` and the `EchoCommand`. More about those two commands later.
3. Create a command handler by creating a concrete class that implements the `CommandHandler` interface. The handler provides the implemention of the logic for the command. This new handler class resides on the server side only for a `RemoteCommand`.
4. Add the new command handler to a command registry on the server
5. Create a `RemoteCommand` on the client side and configure it for receiving a response or error from the remote server
6. Finally `execute():void` or `call():CommandStatus` the command. Two methods are provided for initiating a command call from the client to the server. Notice that the `execute` method doesn't return anything immediately but the `call` method returns a `CommandStatus` object which allows tracking progress of the command call, including cancelling it, if it is supported.