The process for creating new commands is very simple, they are simply an annotated Java class.

## Writing the plugin
### Create the class
Firstly, you need to create your new Java class. This can be in any package but for consistancy they are being stored in the package `uk.co.unitycoders.pircbotx.commands`. This class doesn't need to extend any other classes.

```java
package uk.co.unitycoders.pircbotx.commands;

public class HelloCommand {

}
```

### Write your method signatures
Next you need to create some methods for the bot. The method singature for command actions is as follows:
`public void onInfo(Message message)` where Info is the name of the action you want to implement. It's attually not important what the method is named, but naming it in this fasion will help you find it again if you need to later.

```java
package uk.co.unitycoders.pircbotx.commands;

import uk.co.unitycoders.pircbotx.commandprocessor.Command;
import uk.co.unitycoders.pircbotx.commandprocessor.Message;

public class HelloCommand {

    public void onHello(Message message) {
    }

}
```

### Write your methods
Next write your action logic in the method. If you want to know what methods are available to you as part of the event, see the [PircBotX documentation](http://site.pircbotx.googlecode.com/hg/testapidocs/org/pircbotx/hooks/events/MessageEvent.html)

```java
package uk.co.unitycoders.pircbotx.commands;

import uk.co.unitycoders.pircbotx.commandprocessor.Message;

public class HelloCommand {

    public void onHello(Messages message) {
        message.respond("Hello, World!");
    }

}
```

## Tell the bot about it
### Annotate your actions
Now we have a plugin, but we have to tell the bot about the plugin. Registering the plugin with the bot is a two step process, firstly you must tell the bot about the actions in your command. Then you must register the command with the bot so it looks for the actions.

Informing the bot about the actions is done with annotations. These take an optional argument which will be the name of the bot responds to. This defaults to "default" when no argument is supplied. I will demonstrate both uses.

```java
package uk.co.unitycoders.pircbotx.commands;

import org.pircbotx.PircBotX;
import org.pircbotx.hooks.events.MessageEvent;
import uk.co.unitycoders.pircbotx.commandprocessor.Command;
import uk.co.unitycoders.pircbotx.commandprocessor.Message;

public class HelloCommand {

    @Command
    public void onHello(Message message) {
        message.respond("Hello, World!");
    }

    @Command("goodbye")
    public void onGoodbye(Message message) {
        message.respond("Goodbye, World!");
    }

}
```

### Inform the bot the plugin exists
The next step is when we tell the bot the plugin exists. The bot's plugin list is hard coded at present, so this must be done by adding the command to the CommandProcessor in `bot.java`. This is done by using the line: `processor.register("pluginName", new MyCommandName());` (don't forget to import it!). This also allows you to inject any arguments you might want into the constructor.

The plugin name can be any value which you like, but this will be what the bot responds to to invoke this plugin, so keep it relativley sane.

```java
// Commands
processor.register("hello", new Command());
```

## Running the bot
Now recompile and run your bot.
```bash
mvn package
java -jar java -jar target/uc_pircbotx-0.2-SNAPSHOT-jar-with-dependencies.jar
```

You should now be able to use the command you wrote on irc.
```
<webpigeon> &hello
<bot> Hello, world!
<webpigeon> &hello goodbye
<bot> Goodbye, world!
```