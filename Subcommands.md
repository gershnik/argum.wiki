As described in the page about [[depending on order]], handlers for [[options|Defining Options]] and [[positional arguments]] are invoked sequentially as the command line is being processed. Moreover, Argum allows you to modify its own definitions from inside a handler. Taken together these two facts allow you to easily define context sensitive or adaptive parsers without resorting to rigid constructs like subparsers.

The most familiar example of context sensitive command line is provided by utilities like `git` that have subcommand which generally have syntax like 
```
git [common options] <command> [command specific options] [command specific arguments]
```
Common options are always understood while command specific options depend on a given command. For such utilities it is also common to provide help for each individual command like `git help checkout` in addition to general help. 


## Simple subcommand

Coding something like this is, again, pretty straightforward with Argum. First a simplified example with no help.

```cpp
void configureCommand1(Parser & parser) {
    parser.add(
        Option("--option1", "-o1").
        help("option 1").
        handler([&]() { 
            //do something
    }));
    parser.add(
        Positional("positional1").
        help("some positional").
        handler([&](const std::string_view & value) { 
            //do something
    }));
}

void configureCommand2(Parser & parser) {
    parser.add(
        Option("--option2", "-o2").
        help("option 2").
        handler([&]() { 
            //do something
    }));
    parser.add(
        Positional("positional2").
        help("another positional").
        handler([&](const std::string_view & value) { 
            //do something
    }));
}

void configureCommand(Parser & parser, string_view command) {
    if (command == "command1") 
        configureCommand1(parser);
    else if (command == "command2")
        configureCommand2(parser);
    else
        throw Parser::ValidationError("invalid command: " + string(command));
}

int main(int arc, char * argv[]) {
    //global option
    string username;
    ...

    parser.add(
        Option("--user", "-u").
        argName("USERNAME").
        help("username to use. this option is common to all commands").
        handler([&](string_view value) { 
            username = value;
    }));
    parser.add(
        Positional("command").
        help("command to perform").
        handler([&](string_view value) { 
            configureCommand(parser, value);
    }));

    ...
}

```

This works perfectly but you cannot use simple `parser.formatUsage()` and `parser.formatHelp()` with such a parser. **If you do the results will be pretty bad**:

```console
$ ./prog command1 --help
Usage: ./prog [--user USERNAME] [--help] [--option1] command positional1

positional arguments:
  command               command to perform
  positional1           some positional

options:
  --user USERNAME, -u USERNAME
                        username to use. this option is common to all commands
  --help, -h            show this help message and exit
  --option1, -o1        option 1
```

And similar for `command2`. This is obviously incorrect and misleading for a user. 

To provide help in such scenario you need to use more advanced help machinery as described in more detail in [[Customizing usage and help]].

Using `HelpFormatter` class described there we can do the following

## Subcommand with help

```cpp
int main(int argc, char * argv[]) {

    //global option
    string username;
    //the command to execute, if any
    optional<string> command;
    
    //command to provide help about, if any
    optional<string> helpCommand;
    //dummy parser to generate help
    Parser helpParser;
    //regular parser
    Parser parser;
    
    const char * progname = (argc ? argv[0] : "prog");
    //formatter for error based on normal parser
    HelpFormatter errorFormatter(parser, progname);
    //formatter for help based on help parser
    HelpFormatter helpFormatter(helpParser, progname);
    
    
    //first add global options as usual
    parser.add(
            Option("--user", "-u").
            argName("USERNAME").
            help("username to use. this option is common to all commands").
            handler([&](const std::string_view & value) { 
                username = value;
        }));
    
    //"topic" positional for help command
    //we will use it twice to deal with "help help" recursion
    auto helpTopic = Positional("topic").
                        occurs(neverOrOnce).
                        help("command to provide help about");

    parser.add(Positional("command").
        help("command to perform").
        handler([&](const std::string_view & value) { 
            //record desired command
            command = value;
            if (value == "help") {
                //for "help help" command use helpTopic positional with special handler 
                helpTopic.handler([&](const std::string_view & value) { 
                    //record command to provide help for
                    helpCommand = value;
                    if (value != "help") {
                        //if the command to provide help for is not "help" itself
                        //configure help parser like regular parser would be for that command
                        configureCommand(helpParser, value);
                    } else {
                        //otherwise configure help parser for "help" command
                        helpParser.add(helpTopic);
                    }
                });
                parser.add(helpTopic);
            } else {
                //otherwise configure both parser and help parser for command
                configureCommand(parser, value);
                //parsers can be simply copied
                helpParser = parser;
            }
    }));

    //parsers can be simply copied
    helpParser = parser;
    //mark last positional as subcommand in formatters
    helpFormatter.markSubCommand();
    errorFormatter.markSubCommand();

    try {
        parser.parse(argc, argv);
    } catch (ParsingException & ex) {
        cerr << ex.message() << '\n';
        //use actual command here
        cerr << errorFormatter.formatUsage(command) << '\n';
        return EXIT_FAILURE;
    }

    assert(bool(command)); //it is guaranteed that command will be populated here

    if (*command == "help") {
        //use help command here
        cout << helpFormatter.formatUsage(helpCommand) << '\n';
        cout << helpFormatter.formatHelp(helpCommand) << '\n';
    } else {
        cout << "executing command: " << *command << '\n';
    }
}
```

Running this produces

```console
$ ./prog
invalid arguments: positional argument command must be present
Usage: ./prog [--user USERNAME] command
$ ./prog help                                           
Usage: ./prog [--user USERNAME] command
positional arguments:
  command               command to perform

options:
  --user USERNAME, -u USERNAME
                        username to use. this option is common to all commands

$ ./prog help help
Usage: ./prog [--user USERNAME] help [topic]
positional arguments:
  topic                 command to provide help about

options:
  --user USERNAME, -u USERNAME
                        username to use. this option is common to all commands

$ ./prog help command1
Usage: ./prog [--user USERNAME] command1 [--option1] positional2
positional arguments:
  positional2           some positional

options:
  --user USERNAME, -u USERNAME
                        username to use. this option is common to all commands
  --option1, -o1        option 1

```

As you can see, the main complexity here lies in dealing with the fact that `help` is itself a command and not an options and the resultant `help help` recursion.

This code is obviously just an example. In real production code you would probably want to use `ChoiceParser` for command (see [[Parsing common data types]]) and extend help with description of what the command does. It is also often convenient to omit common options (especially if there are many of them) from individual commands help and usage. The code could be further simplified by encapsulating data used for `formatUsage` and `formatHelp` in a class of their own.


 