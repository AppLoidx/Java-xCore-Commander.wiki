
All commands must extend abstract class `Command` [Source code](https://github.com/AppLoidx/Java-xCore-Commander/blob/master/src/xcore/commander/commands/Command.java)

The main elements are the commandName field and the exec() method.

* Use the **commandName** field as an identifier to invoke the command
* Use **exec()** method as the command initializer

***
Then the simplest command:

    public class MyCommandExample extends Command {

        @Override
        public String exec(String input) {
            return "You called a custom command";
        }

        @Override
        protected void setName() {
            commandName = "myCommand";
        }
    }

See source code [weather command example](https://github.com/AppLoidx/Java-xCore-Commander/blob/master/src/xcore/commander/commands/Weather.java) or [another example](https://github.com/AppLoidx/Java-xCore-Commander/blob/master/src/xcore/commander/commands/Example.java)

See also: [How to add command?](https://github.com/AppLoidx/Java-xCore-Commander/wiki/How-to-add-Command%3F)