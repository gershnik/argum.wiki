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

Generally, this isn't a huge limitation because for a complicated command line like this you are likely to want to create custom help and usage messages anyway. Having said that it is possible to reuse Argum help machinery for this using low-level help formatting. The details are given in [[Customizing usage and help]] but here is one approach

```cpp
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

tuple<vector<Option>, vector<Positional>> configForCommand(string_view command) {
    if (command == "command1") 
        return configForCommand1();
    else if (command == "command2")
        return configForCommand2();
    
    throw Parser::ValidationError("invalid command: " + string(command));
}

string formatUsage(const string & progname, 
                   const vector<Option> & commonOptions, 
                   const Positional & switchPositional,
                   const string & command, 
                   const vector<Option> & commandOptions,
                   const vector<Positional> & commandPositionals) {

    
    vector<Positional> basePositionals;
    HelpFormatter baseFormatter(progname, commonOptions, basePositionals);
    string ret = baseFormatter.formatUsage();
    ret += ' ';

    if (command.empty()) {
        ret.append(switchPositional.formatSyntax());
    } else {
        HelpFormatter commandFormatter(progname, commandOptions, commandPositionals);
        ret.append(command).append(" ").append(commandFormatter.formatSyntax());
    }
    return ret;
}

string formatHelp(const string & progname, 
                   const vector<Option> & commonOptions, 
                   const vector<Option> & commandOptions,
                   const vector<Positional> & commandPositionals) {

    
    vector<Option> allOptions = commonOptions;
    allOptions.insert(allOptions.end(), commandOptions.begin(), commandOptions.end());
    HelpFormatter mergedFormatter(progname, allOptions, commandPositionals);
    return mergedFormatter.formatHelp();
}

int main(int argc, char * argv[]) {

    string username;
    string command;
    vector<Option> commandOptions;
    vector<Positional> commandPositionals;
    string helpCommand;
    
    const char * progname = (argc ? argv[0] : "my_utility");

    Parser parser;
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
        

    auto helpTopic = Positional("topic").
                        occurs(neverOrOnce).
                        help("command to provide help about");

    auto switchPositional = Positional("command").
        help("command to perform").
        handler([&](const std::string_view & value) { 
            command = value;
            if (value == "help") {
                helpTopic.handler([&](const std::string_view & value) { 
                    helpCommand = value;
                    if (value == "help") {
                        commandPositionals.emplace_back(helpTopic);
                    } else {
                        tie(commandOptions, commandPositionals) = configForCommand(value);
                    }
                });
                parser.add(helpTopic);
            } else {
                tie(commandOptions, commandPositionals) = configForCommand(value);
                for(auto & opt: commandOptions)
                    parser.add(opt);
                for(auto & pos: commandPositionals)
                    parser.add(pos);
            }
    });

    parser.add(switchPositional);

    try {
        parser.parse(argc, argv);
    } catch (ParsingException & ex) {
        cerr << ex.message() << '\n';
        cerr << formatUsage(progname, commonOptions, switchPositional, command, commandOptions, commandPositionals) << '\n';
        return EXIT_FAILURE;
    }

    if (command == "help") {
        cout << formatUsage(progname, commonOptions, switchPositional, helpCommand, commandOptions, commandPositionals) << '\n';
        cout << formatHelp(progname, commonOptions, commandOptions, commandPositionals) << '\n';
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