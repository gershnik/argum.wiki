As described in the page about [[depending on order]], handlers for [[options|Defining Options]] and [[positional arguments]] are invoked sequentially as the command line is being processed. Moreover, Argum allows you to modify its own definitions from inside a handler. Taken together these two facts allow you to easily define context sensitive or adaptive parsers without resorting to rigid constructs like subparsers.

The most familiar example of context sensitive command line is provided by utilities like `git` that have subcommand which generally have syntax like 
```
git [common options] <command> [command specific options] [command specific arguments]
```
Common options are always understood while command specific options depend on a given command. For such utilities it is also common to provide help for each individual command like `git help checkout` in addition to general help. 


## Simple subcommand

Coding something like this is, again, pretty straightforward with Argum. First a simplified example where help is obtained by `--help` either alone or after a command.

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
    parser.add(
        Option("--help", "-h").
        help("show this help message and exit"). 
        handler([&]() {
            cout << parser.formatHelp(progname);
            exit(EXIT_SUCCESS);
    }));

    ...
}

```

Runing this produces

```console
$ ./prog                
invalid arguments: positional argument command must be present
Usage: ./prog [--user USERNAME] [--help] command
$ ./prog --help
Usage: ./prog [--user USERNAME] [--help] command

positional arguments:
  command               command to perform

options:
  --user USERNAME, -u USERNAME
                        username to use. this option is common to all commands
  --help, -h            show this help message and exit
$ ./prog command1
invalid arguments: positional argument positional1 must be present
Usage: ./prog [--user USERNAME] [--help] [--option1] command positional1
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

$ ./prog command2                                       
invalid arguments: positional argument positional2 must be present
Usage: ./prog [--user USERNAME] [--help] [--option2] command positional2
$ ./prog command2 --help
Usage: ./prog [--user USERNAME] [--help] [--option2] command positional2

positional arguments:
  command               command to perform
  positional2           another positional

options:
  --user USERNAME, -u USERNAME
                        username to use. this option is common to all commands
  --help, -h            show this help message and exit
  --option2, -o2        option 2

```

## Help as a subcommand

Making `help` its own command is a bit tricker but also possible

```cpp
```
 