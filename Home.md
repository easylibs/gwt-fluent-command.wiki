_Note: These pages are still under construction_

Welcome to the **Fluent Command** wiki!

# About
The _command pattern_ is nice way to allow decoupling of UI or business logic from actual implementation. Especially useful when the implementation is remote like when a client wants to invoke certain functions on a remote server. AJAX, RCP and other mechanism are great but they still hard-code the actual services that are involved on both the client and server sides.

The **Fluent Command** library, specifically in a GWT environment, fully abstracts, encapsulates and decouples the command function and its implementation. The command action object is created and it encapsulates all the information a remote command will need to fulfill the request. After the completion of the command, a result is sent back and delivered by the **Fluent Command** Interface to the caller.

## Inspirations
The library design is inspired by Ray Ryan's _Best Practices For Architecting Your GWT Application_ presentation at the Google I/O in 2009. Also the author here has been a heavy user of the excellent **gwt-dispatch** library by David Peterson. The `Fluent Command` library evolved from an overlay that simplified the use of the **gwt-dispatch** library. 

However, you will find that **Fluent Command** is a new library that provides its own more powerful implementation, as well as significantly updated client side API for use in modern GWT user interface applications. Saving both time and code size.

## What is Fluent programming style?
Fluent programming, or command chaining as it is sometimes called, is a programming style which allows complex objects to be configured in a fluent way. All the configuration is done concisely without disjointed programming. Another words, all the related configurations are grouped together by function and thus cleaner to write and understand, as all the fluent methods are written closely together and tied to the `FluentCommand` object being created.

**Fluent Command** also utilizes _functional programming_ with many special purpose _functional interfaces_ and _lambda expressions_ to tie everything together. _Lambda expressions_ especially make code very clean and readable. **Fluent Command** takes full advantage of the _lambda_ expressions.

Here is an real life example, from some of the author's live product code, that shows how **FluentCommand** can simplify, somewhat complex UI behavior on a client. This command fetches a listed item from an online _ecommerce_ store and then updates various states of the UI, including an full screen overlay, the grays out the screen and displays an animated busy indicator, all controlled by the `FluentCommand` object. When the command first executes, the busy state is set to `true`, and when it completes, successfully or not, the busy state is changed to `false` or not busy and the overlay disappears. Besides all the other actions that take place such as updating the view and reporting failure:
```java
GetItemListingAction.getItem(ClientSecurity.getToken(), itemID)
	.onBusy(BusyOverlay::setBusy)
	.onFailure(ClientUtils::logFailure)
	.onFailure(ClientUtils::showAlertDialog)
	.map(GetItemListingResult::getItem)
	.onSuccess(getView()::setItem)
	.onSuccess(this::setItem)
	.execute();
```
We'll get to explaining what each method does and the behavior a bit later.


