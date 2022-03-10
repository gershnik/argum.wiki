Defining options is conceptually very simple. You need to create and configure an `Option` (or `WOption`) object and add it to a parser via its `add()` method. An option consists of:

* A set of names such as: `"-C", "--cd", "--directory"`. The names are the only required part of an option, so they must be passed in the constructor. Order of names doesn't matter except for which one is the **first one**. The first name (also called the _main name_) is used as the identifier of the option when it needs to be referred to in other contexts. Names must start with one of the option prefixes configured for the parser.

* A _handler_, which is a function object (often a lambda) that is invoked when the option is parsed out. A handler is not strictly required - if you don't provide one a default handler simply does nothing. Since doing nothing for an option is rare (but happens) usually you do need to provide one. The handler also indicates whether the option accepts an argument and, if so, whether the argument is optional. It works like this:
  * If the handler doesn't have arguments then the option doesn't have an argument.
  * If the handler has an argument that is convertible from `std::string_view` (or `std::wstring_view` for `WOption`) then the option has a required argument. Its value will be passed as the argument to the handler.
  * If the handler has an argument that is convertible from `std::optional<std::string_view>` (substitute "w" as usual for wide options) then the option has an optional argument. Its value or `std::nullopt` will be passed as the argument to the handler.

  Pretty straightforward isn't it?

* A help string. This is the description of the option produced when generating help via `formatHelp` method. Not required but obviously highly desired if you use Argum's generated help.

* A name for the argument. This name is used as a placeholder for the argument in the generated usage string and help (e.g. output of `formatSyntax` and `formatHelp` methods). If not specified, by default it is set to `ARG`. Obviously this is only relevant for options that have an argument.

* Allowed number of occurrences. By default it is "zero or more", that is unrestricted. You can change that to anything you want including "once", "from 2 to 5" etc. Note that some people consider a "required option" to be a violation of normal command line expectations.


Putting it all together here is an example of an option with one arguments that must happen exactly once.

```cpp

std::string name;

parser.add(
        Option("--name", "-n").   //two names, --level is the main one
        argName("NAME").          //argument is named NAME in help output
        help("some kind of name"). 
        occurs(once).             //not specifying git or specifying it more than once will result in error
        handler([&](const string_view & value) {
            name = value;
    }));

```

Note that the configuration methods can be conveniently chained together.

 
