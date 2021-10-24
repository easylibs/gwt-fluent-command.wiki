Welcome to the **Fluent Command** wiki!

The _command pattern_ is nice way to allow decoupling of UI or business logic from actual implementation. Especially useful when the implementation is remote like when a client wants to invoke certain functions on a remote server. AJAX, RCP and other mechanism are great but they still hard-code the actual services that are involved on both the client and server sides.

The **Fluent Command** library, specifically in a GWT environment, fully abstracts, encapsulates and decouples the command function and its implementation. The command action object is created and it encapsulates all the information a remote command will need to fulfill the request. After the completion of the command, a result is sent back and delivered by the **Fluent Command** Interface to the caller.

The library design is inspired by Ray Ryan's Best Practices For Architecture Your GWT Application presentation at the Google I/O in 2009. Also the author here has been a heavy user of the excellent gwt-dispatch library by David Peterson. The Fluent Command library evolved from an overlay that simplified the use of the underlying command usage. However, you will find that Fluent Command is a new library that provides its own implementation as well as significantly updated API for use in modern GWT ui applications.

_Note: These pages are still under construction_