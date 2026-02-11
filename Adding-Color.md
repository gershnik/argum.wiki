Argum itself deliberately doesn't do output - there are many different ways of printing strings and it doesn't know which one
is appropriate to your application. Instead methods like `formatUsage` and `formatHelp` give you strings to print. 

Still, the most common destination for those strings is a terminal and, nowadays, the terminals almost all support [ANSI colors](https://en.wikipedia.org/wiki/ANSI_escape_code). Argum provides full support for these but, as usual, it lets you decide when 
and how to use it and allows you to customize every step.

First a minimal example of coloring the output:

```cpp
const ColorStatus envColorStatus = environmentColorStatus();

Parser parser;
...
parser.add(
    Option("--help", "-h").
    help("show this help message and exit"). 
    handler([&]() {
        auto colorizer = colorizerForFile(envColorStatus, stdout);
        cout << parser.formatHelp(progname, terminalWidth(stdout), colorizer);
        exit(EXIT_SUCCESS);
    }));

try {
    parser.parse(argc, argv);
} catch (ParsingException & ex) {
    auto colorizer = colorizerForFile(envColorStatus, stderr);
    cerr << colorizer.error(ex.message()) << "\n\n";
    cerr << parser.formatUsage(progname, terminalWidth(stderr), colorizer) << '\n';
    return EXIT_FAILURE;
}
```

As you can see, the changes required compared with non colored output are very small. All you need to do is 
to call `environmentColorStatus` and `colorizerForFile`. What they do, and how to customize things further is explained below.

## Details

In order to use colors in the output you need to:

1. Find out information about your application environment:
  * Whether the user wants you [**not** to color](https://no-color.org), or, alternatively, [requires you to color](https://force-color.org) no matter what
  * Whether the current terminal does, in fact, support colors.
2. Given the info above, find out whether sending output to the _desired destination_ should be colored. For example,
  normally, you don't want to color if your output is being redirected to a file or a pipe unless the user forces you to.
3. If you decide to use colors, tell what colors to use to `formatUsage` and/or `formatHelp`
4. Optionally, use the same info to color _your own output_

The first item is handled by calling `environmentColorStatus()` function. It returns a `ColorStatus` enum which can be:

| Value         | Meaning
|---------------|--------------------
| **unknown**   | Uh-oh, `environmentColorStatus()` cannot figure it out.
| **forbidden** | Don't use colors. Either the user doesn't want you to, or the terminal does not support them.
| **allowed**   | You can use colors if the output goes to the terminal.
| **required**  | The user wants you to use colors, no matter what.

To answer the 2nd question, Argum provides `bool shouldUseColor(ColorStatus envColorStatus, FILE * fp)` call. 
The first argument to this function is the `ColorStatus` usually returned from `environmentColorStatus()`. 
The second argument is a `FILE *` into which you plan to send the output. Normally you would pass `stdout` or `stderr` to it.
The answer is a simple boolean - it tells you whether to use color or not.

Note that the only portable way to refer to an output destination in C++ is via `FILE *`. If you use some unrelated
mechanism, Windows `HANDLE` perhaps, you would need to implement something like `shouldUseColor` for it.

To deal with the 3rd item you need to pass an instance of `Colorizer` (or `WColorizer` for `wchar_t`) class 
to `formatUsage`/`formatHelp`. A default-constructed `Colorizer` is a no-op - it does not produce any colors.

A default `Colorizer` - it uses color scheme shamelessly borrowed from Python 3.14 Argparse module - can be obtained
by calling `defaultColorizer()` (or `defaultWColorizer()`) function.

Because 2nd and 3rd items are commonly done together, Argum provides a convenience call: 
`Colorizer colorizerForFile(ColorStatus envColorStatus, FILE * fp)`. All it does is this:

```cpp
Colorizer colorizerForFile(ColorStatus envColorStatus, FILE * fp) {
    if (shouldUseColor(envColorStatus, fp))
        return defaultColorizer();
    return {};
}
```

For `wchar_t` there is a similar `wideColorizerForFile`

### Coloring your own output

You can reuse the Argum machinery to color your own output. The example at the beginning of this page
does so for the exception message. `Colorizer` provides convenience methods `error()` and `warning` that
wrap a given string in necessary ANSI sequences. There are other methods you can reuse, if desired.

You can also wrap any text in a custom color using `colorize` function. You use it like this:

```cpp
std::string colored = colorize<Color::bold, Color::magenta>("my string");
```

Refer to `Color` enum for possible values.

### Custom colorizers

If you don't like the default coloring scheme it is easy to define your own.
Here is an example of something approximating `uv` style

```cpp
constexpr ColorScheme myColorScheme {
    .heading =              makeColor<Color::bold, Color::green>(),
    .progName =             makeColor<Color::bold, Color::cyan>(),
    .shortOptionInUsage =   makeColor<Color::cyan>(),
    .longOptionInUsage =    makeColor<Color::cyan>(),
    .optionArgInUsage =     makeColor<Color::cyan>(),
    .positionalInUsage =    makeColor<Color::cyan>(),
    .shortOption =          makeColor<Color::bold, Color::cyan>(),
    .longOption =           makeColor<Color::bold, Color::cyan>(),
    .optionArg =            makeColor<Color::cyan>(),
    .positional =           makeColor<Color::bold, Color::cyan>(),
    .error =                defaultColorScheme().error,
    .warning =              defaultColorScheme().warning,
};

auto myColorizer = Colorizer{myColorScheme};
```

(For `wchar_t` use `WColorScheme`, `makeWColor` and `defaultWColorScheme `)


