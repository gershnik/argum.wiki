Elsewhere on this wiki the usage and help text for a parser are obtained via parser's `formatUsage` and `formatHelp` methods. These are convenience methods, however, that delegate their functionality to `[W]HelpFormatter` class.

Using `HelpFormatter` directly allows you to customize its output or re-use some of its functionality in producing output of your own.

To construct `HelpFormatter` you need to give it a parser (held by reference so it should remain alive while `HelpFormatter` is alive), a name of the program (used in producing usage mstring) and an optional instance of `HelpFormatter::Layout` class that is described later on this page.

```cpp
Parser parser;
...
//use default layout
HelpFormatter formatter(parser, argc ? argv[0] : "prog");
//use default layout explicitly
HelpFormatter formatter1(parser, argc ? argv[0] : "prog", HelpFormatter::defaultLayout);
```

Public methods of `HelpFormatter` are described below:

| Function                                 | Semantics 
| --------------------                     | -------------
| `formatUsage()`                          | Produces usage string.  
| `formatUsage(const optional<string> & subCommand)` | If the parser has a [[subcommand| Subcommands]] registered via `addSubcommand`

