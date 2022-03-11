Defining positional arguments is very similar to [[options|Defining Options]]. You need to create and configure a `Positional` (or `WPositional`) object and add it to a parser via its `add()` method. A definition of a positional argument consists of:

* Name. This is the constructor argument. The name is only visible to user in usage/help strings - otherwise positional arguments are identified by their position (duh!). The name is also used to refer to this positional elsewhere income, such is when using validators.

* A handler, which is a function object (often a lambda) that is invoked when the position argument is encountered during parsing. A handler is not strictly required - if you don't provide one a default handler simply does nothing. Since doing nothing for a positional is exceedingly rare, usually you do need to provide one. Unlike those for options, handlers for positionals always have one form: they accept an `std::string_view` (or `std::wstring_view`) argument containing the value of the positional.

* A help string. This is the description of the option produced when generating help via `formatHelp` method. Not required but obviously highly desired if you use Argum's generated help.

* Allowed number of occurrences. By default it is "once". You can change that to anything you want including "zero or more", "from 2 to 5" etc. 

Putting it all together here is an example of a positional argument that must occur exactly once.

```cpp
std::string filename;

parser.add(
        Positional("filename").
        help("name of the file to process").
        handler([&](const std::string_view & value) { 
            filename = value;
    }));
```

Note that the configuration methods can be conveniently chained together. Assuming nothing else, other than [[help|Adding Help]] option is defining running this program will produce:

```console
$ ./prog --help                                         
Usage: ./prog [--help] filename

positional arguments:
  filename    name of the file to process

options:
  --help, -h  show this help message and exit
```

