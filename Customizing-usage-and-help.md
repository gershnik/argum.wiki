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

<dl>
<dt>formatSyntax()</dt>
<dd>Equivalent to <code>formatSyntax(nullopt)</code></dd>

<dt>formatSyntax(const optional<string> & subCommand)</dt>
<dd>Produces syntax string. This is the part of usage string following the program name. If the argument is <code>nullopt</code> produces syntax for the main parser. Otherwise, (if the parser has a [[subcommand|Subcommands]] registered via <code>addSubcommand</code>) produces syntax for the specified subcommand.
</dd>

<dt>formatUsage()</dt>
<dd>Equivalent to <code>formatUsage(nullopt)</code></dd>

<dt>formatUsage(const optional<string> & subCommand)</dt>
<dd>Produces usage string. Usage string consists of "Usage: &lt;program name> &lt;syntax&gt;". If the argument is <code>nullopt</code> produces usage for the main parser. Otherwise, (if the parser has a [[subcommand|Subcommands]] registered via <code>addSubcommand</code>) produces usage for the specified subcommand.
</dd>

<dt>formatHelp()</dt>
<dd>Equivalent to <code>formatHelp(nullopt)</code></dd>

<dt>formatHelp(const optional<string> & subCommand)</dt>
<dd>Produces help content. Unlike <code>Parser</code>s method <code>formatHelp()</code> it does not include the usage string. If the argument is <code>nullopt</code> produces help for the main parser. Otherwise, (if the parser has a [[subcommand|Subcommands]] registered via <code>addSubcommand</code>) produces help for the specified subcommand.
</dd>

</dl>


TBD

