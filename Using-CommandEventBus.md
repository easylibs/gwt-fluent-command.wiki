# Using `CommandEventBus`
Fluent command provides full implementation of GWT `EventBus` dispatcher. You can fire command actions over the `EventBus` and register your command handlers as long as they extend `EventHandler` interface. This is another way you can decouple action from implementation in a GWT application. This implementation works on both the client and server sides.

## EventBus example
```java
package org.easylibs.gwt.command.examples.client;

import static org.easylibs.gwt.command.base.shared.testing.PingCommand.ping;
import static org.easylibs.gwt.command.event.shared.EventCommand.type;

import java.util.logging.Logger;

import org.easylibs.gwt.command.base.shared.testing.PingCommand;
import org.easylibs.gwt.command.base.shared.testing.PingHandler;
import org.easylibs.gwt.command.event.shared.CommandActionEvent;
import org.easylibs.gwt.command.event.shared.CommandEventBus;
import org.easylibs.gwt.command.event.shared.EventCommand;

import com.google.gwt.event.shared.EventBus;

public class ExampleProgressMonitor {

  private final static Logger log = Logger.getLogger("examples");

  public static void main(String[] args) {
		log.info("ExampleProgressMonitor");

		final EventBus bus = new CommandEventBus();

		final Object source1 = "source1";
		final Object source2 = "source2";

		bus.addHandler(type(), new PingHandler("any-src: "));
		bus.addHandlerToSource(type(), source1, new PingHandler("source1: "));
		bus.addHandlerToSource(type(), source2, new PingHandler("source2: "));

		ping("cmd1", bus).toString(log::info)
				.executeAfter(ping("..cmd2", bus).toString(log::info))
				.executeAfter(ping("..cmd3", bus).toString(log::info)
						.executeAfter(ping("....cmd4", bus, source2).toString(log::info))
						.executeAfter(ping("....cmd5", bus).toString(log::info)))
				.execute();

		bus.fireEventFromSource(new CommandActionEvent<>(
				new PingCommand("cmd6"), log::info),
				source1);

		bus.fireEventFromSource(new CommandActionEvent<>(
				new PingCommand("cmd7"), log::info),
				source2);

		EventCommand.newInstance(new PingCommand("cmd8"), bus, source2)
				.toString(log::info)
				.execute();

	}
}
```
**Output:**
```
ExampleProgressMonitor
any-src: cmd1
any-src: ..cmd2
any-src: ..cmd3
source2: ....cmd4
any-src: ....cmd4
any-src: ....cmd5
source1: cmd6
any-src: cmd6
source2: cmd7
any-src: cmd7
source2: cmd8
any-src: cmd8
```