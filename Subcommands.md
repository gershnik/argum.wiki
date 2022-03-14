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

int main(int arc, char * argv[]) {
    //global option
    string username;
    ...

    parser.add(
        Option("--user", "-u").
        argName("USERNAME").
        help("username to use. this option is common to all commands").
        handler([&](const std::string_view & value) { 
            username = value;
    }));
    parser.add(
        Positional("command").
        help("command to perform").
        handler([&](const std::string_view & value) { 
            if (value == "command1") 
                configureCommand1(parser);
            else if (value == "command2")
                configureCommand2(parser);
            else 
                throw Parser::ValidationError("invalid command: " + string(value));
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

Generally, this isn't a huge limitation because for a complicated command line like this you are likely to want to create custom help and usage messages anyway. Having said that it is possible to reuse Argum help machinery for this using low-level help formatting. You can find more details about custom formatting in [[Customizing usage and help]]. Using `HelpFormatter` class described there we can do the following

## Subcommand with help

```cpp
//return options and positionals for command1
tuple<vector<Option>, vector<Positional>> configForCommand1() {
    return {
        vector<Option>{
            Option("--option1", "-o1").
                help("option 1").
                handler([&]() { 
                    //do something
            })
        },
        vector<Positional>{
            Positional("positional2").
                help("some positional").
                handler([&](const std::string_view & value) { 
                    //do something
            })
        }
    };
}

//return options and positionals for command2
tuple<vector<Option>, vector<Positional>> configForCommand2() {
    return {
        vector<Option>{
            Option("--option2", "-o2").
                help("option 2").
                handler([&]() { 
                    //do something
            })
        },
        vector<Positional>{
            Positional("positional2").
                help("another positional").
                handler([&](const std::string_view & value) { 
                    //do something
            })
        }
    };
}

//return options and positionals for all commands except help
tuple<vector<Option>, vector<Positional>> configForCommand(string_view command) {
    if (command == "command1") 
        return configForCommand1();
    else if (command == "command2")
        return configForCommand2();
    
    throw Parser::ValidationError("invalid command: " + string(command));
}

string formatUsage(
    const string & progname, 
    //common/global options
    const vector<Option> & commonOptions, 
    //the positional that performs command selection
    const Positional & switchPositional,
    //selected command if non-empty
    const string & command, 
    //options for selected command
    const vector<Option> & commandOptions,
    //positionals for selected command
    const vector<Positional> & commandPositionals) {

    
    vector<Positional> basePositionals; //always empty - exists to provide a reference
    HelpFormatter baseFormatter(progname, commonOptions, basePositionals);
    string ret = baseFormatter.formatUsage();
    ret += ' ';

    if (command.empty()) {
        //if we don't have a command format switch positional
        ret.append(switchPositional.formatSyntax());
    } else {
        //otherwise use the selected command and its options and positionals
        HelpFormatter commandFormatter(progname, commandOptions, commandPositionals);
        ret.append(command).append(" ").append(commandFormatter.formatSyntax());
    }
    return ret;
}

string formatHelp(
    const string & progname,
    //common/global options 
    const vector<Option> & commonOptions, 
    //the positional that performs command selection
    const Positional & switchPositional,
    //selected command if non-empty
    const string & command, 
    //options for selected command
    const vector<Option> & commandOptions,
    //positionals for selected command
    const vector<Positional> & commandPositionals) {

    if (!command.empty()) {
        //merge common and command-specific options
        vector<Option> allOptions = commonOptions;
        allOptions.insert(allOptions.end(), commandOptions.begin(), commandOptions.end());
        //format help for merged options and command-specific positionals
        HelpFormatter mergedFormatter(progname, allOptions, commandPositionals);
        return mergedFormatter.formatHelp();
    } else {
        //one element vector of base positional
        vector<Positional> positionals = {switchPositional};
        //format help for common options and switch positionals
        HelpFormatter mergedFormatter(progname, commonOptions, positionals);
        return mergedFormatter.formatHelp();
    }
}

int main(int argc, char * argv[]) {

    //a common option
    string username;
    //selected command if non-empty
    string command;
    //options for selected command
    vector<Option> commandOptions;
    //positionals for selected command
    vector<Positional> commandPositionals;
    //command to display help for if not empty
    string helpCommand;
    
    const char * progname = (argc ? argv[0] : "prog");

    Parser parser;
    //we store common options in a vector for later use
    auto commonOptions = vector<Option>{ 
        Option("--user", "-u").
            argName("USERNAME").
            help("username to use. this option is common to all commands").
            handler([&](const std::string_view & value) { 
                username = value;
        })
    };
    for(auto & option: commonOptions)
        parser.add(option);
        

    //"topic" positional for help command
    //we will use it twice to deal with "help help" recursion
    auto helpTopic = Positional("topic").
                        occurs(neverOrOnce).
                        help("command to provide help about");

    //positional to select the command
    //we store it in a variable since we will need it for usage/help formatting
    auto switchPositional = Positional("command").
        help("command to perform").
        handler([&](const std::string_view & value) { 
            //record used command
            command = value;
            if (value == "help") {
                //for "help" command use helpTopic positional with special handler 
                helpTopic.handler([&](const std::string_view & value) { 
                    //record command to provide help for
                    helpCommand = value;
                    if (value == "help") {
                        //add ourselves to the list of per-command positionals
                        //in "help help" scenario
                        commandPositionals.emplace_back(helpTopic);
                    } else {
                        //otherwise record per-command options and 
                        //positionals for formatting
                        tie(commandOptions, commandPositionals) = configForCommand(value);
                    }
                });
                parser.add(helpTopic);
            } else {
                //otherwise record per-command options and positionals 
                //for formatting and add them to parser
                tie(commandOptions, commandPositionals) = configForCommand(value);
                for(auto & opt: commandOptions)
                    parser.add(opt);
                for(auto & pos: commandPositionals)
                    parser.add(pos);
            }
    });

    parser.add(switchPositional);

    //the usual parser try/catch but use our method to format usage
    try {
        parser.parse(argc, argv);
    } catch (ParsingException & ex) {
        cerr << ex.message() << '\n';
        cerr << formatUsage(progname, commonOptions, switchPositional, 
                            command, //we use actual command here
                            commandOptions, commandPositionals) << '\n';
        return EXIT_FAILURE;
    }

    //if help is selected use our methods to format it
    if (command == "help") {
        cout << formatUsage(progname, commonOptions, switchPositional, 
                            helpCommand, //but the command for help here
                            commandOptions, commandPositionals) << '\n';
        cout << formatHelp(progname, commonOptions, switchPositional, 
                           helpCommand, //and here
                           commandOptions, commandPositionals) << '\n';
        return EXIT_SUCCESS;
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


 