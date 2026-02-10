There isn't a special provision to add `--help` option in Argum, unlike some other libraries. Adding one is easy, though, just like any other kind of option. 

```cpp
#include <cstdlib>

int main(int argc, char * argv[]) {

    const char * progname = (argc ? argv[0] : "prog");

    Parser parser;
    parser.add(
        Option("--help", "-h"). 
        help("show this help message and exit"). 
        handler([&]() {  

            std::cout << parser.formatHelp(progname);
            std::exit(EXIT_SUCCESS);
    }));

    try {
        parser.parse(argc, argv);
    } catch (ParsingException & ex) {
        std::cerr << ex.message() << '\n';
        std::cerr << parser.formatUsage(progname) << '\n';
        return EXIT_FAILURE;
    }
}
```

Running this code produces
```console
$ ./prog
$ ./prog --help
Usage: ./prog [--help]

options:
  --help, -h  show this help message and exit

$ ./prog  -h
Usage: ./prog [--help]

options:
  --help, -h  show this help message and exit

$ ./prog --help=foo
extraneous argument for option: --help
Usage: ./prog [--help]
$ ./prog --help foo bar
Usage: ./prog [--help]

options:
  --help, -h  show this help message and exit
```

Note the last invocation. The parser seem to have ignored the invalid arguments following `--help`. Why?

What is very important to understand is that argument handlers are **invoked sequentially, as they are parsed** - not after the whole 
command line was validated like most other parsers do. Thus when the handler for `--help` is invoked, the invalid arguments `foo` and `bar` haven't been handled yet. The `--help` handler we specified prints the help message and _exits the program_ so no error is ever discovered.

### Wrapping long lines

By default long help (and usage) lines are simply printed as-is. This can result in an ugly looking output in smaller terminal Windows
due to lines wrapping around. It is possible to tell `formatUsage`/`formatHelp` calls to wrap text at a given width. 
To find out the desired width for a given destination to which you will print the string Argum provides
`unsigned terminalWidth(FILE * fp)` call. 

If the `FILE *` refers to a terminal, it will return the current terminal width if it is possible to determin. Otherwise, it will return `unsigned(-1)` which means "unlimited". The function should work on all Known Unix flavors as well as on Windows.

Thus to better print the output in the example above it should be modified as follows:

```cpp
Parser parser;
parser.add(
    Option("--help", "-h"). 
    help("show this help message and exit"). 
    handler([&]() {  

        std::cout << parser.formatHelp(progname, terminalWidth(stdout));
        std::exit(EXIT_SUCCESS);
    }));

try {
    parser.parse(argc, argv);
} catch (ParsingException & ex) {
    std::cerr << ex.message() << '\n';
    std::cerr << parser.formatUsage(progname, terminalWidth(stderr)) << '\n';
    return EXIT_FAILURE;
}
```

Note, that "word wrapping" in a context of terminal is a tricky issue when non-English characters are involved. Characters
in some scripts can take **2** terminal columns instead of 1. Many terminals have issues with the width of emojis for example.
Generally, Argum will do the right thing for common scripts but issues and incompatibilities with specific terminals are possible. 

## Further Reading

[[Adding Color]] \
[[Defining Options]] \
[[Positional Arguments]]

