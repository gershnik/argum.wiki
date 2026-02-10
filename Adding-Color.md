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

1. Find out whether the user wants you [**not** to do it](https://no-color.org), or, alternatively, [requires you to do it](https://force-color.org) no matter what.
2. Find out whether the output terminal does, in fact, support colors
3. Find out whether your output actually goes to the terminal (as opposed to being redirected to a file or a pipe)
4. If you decide to use colors, tell what colors to use to `formatUsage` and/or `formatHelp`
5. Optionally, use the same info to color _your own output_

The first two items are answered by calling `environmentColorStatus()` function. It returns a `ColorStatus` enum which can be:

| Value         | Meaning
|---------------|--------------------
| **unknown**   | Uh-oh, `environmentColorStatus()` cannot figure it out.
| **forbidden** | Don't use colors. Either the user doesn't want you to, or the terminal does not support them
| **allowed**   | You can use colors if the output goes to the terminal.
| **required**  | The user want's you to use colors, no matter what.

To answer the 3rd question alone, Argum provides `bool isAtTty(FILE * fp)` call. The name derives from classic 
Unix `isatty` function that tells whether a file descriptor refers to a terminal. Note that the argument is a `FILE *`.
Normally you would pass `stdout` or `stderr` to it depending on where your output is going to go. 

To deal with the 4th item you need to pass an instance of `Colorizer` (or `WColorizer` for `wchar_t`) class 
to `formatUsage`/`formatHelp`. A default-constructed `Colorizer` is a no-op - it does not produce any colors.



