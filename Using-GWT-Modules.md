The Fluent Command library comes distributed in a jar file, that contains several GWT _modules_. The entire API is broken up so that only the pieces that are needed should be inherited in your `.gwt.xml` module files. This plays well with GWT's _differed binding_ and its linker to limit the amount of code the web client has to download in your application.

# Provided modules
* `Command` module - is the base module implemention of only the Fluent Command client side interfaces without any dispatching capabilities
* `CommandDispatch` module - provides the core dispatch engine without an actual deployment implementation
* `CommandRemote` module - provides _GWT RPC Service_ implementation for dispatching commands from client to server
* `CommandEvent` module - provides a _GWT EventBus_ implementation when commands are sent over the standard GWT `EventBus` from clients to handlers, on either client or server side
* `ExtCommandGwtDispatch` module - provides compatibility and extension for the external **gwt-dispatch** library for use with existing deployments. The `FluentCommand` integrates effortlessly with any of your existing **gwt-dispatch** infrastructure.

## How to include a module?
To include any of the above modules, you must inherit those modules into your own _module descriptor_ with the `NAME.gwt.xml` file name at the top package of your module. Here is an example:
```xml
<module rename-to='command_event'>
  <inherits name='com.google.gwt.user.User'/>
  <inherits name="com.google.gwt.http.HTTP"/>

  <inherits name="org.easylibs.gwt.command.base.Command"/>
  <inherits name="org.easylibs.gwt.command.dispatcher.CommandDispatcher"/>


  <!-- Specify the paths for translatable code -->
  <source path='client'/>
  <source path='shared'/>
  <source path='server'/>

  <!-- allow Super Dev Mode -->
  <add-linker name="xsiframe"/>
</module>
```