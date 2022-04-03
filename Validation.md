<!-- TOC -->

- [General](#general)
- [Validators](#validators)
- [Groups and mutual exclusion](#groups-and-mutual-exclusion)
- [If this, then that](#if-this-then-that)
- [Custom conditions](#custom-conditions)

<!-- /TOC -->

## General
There are two ways in which your code will often need to perform additional validation of the command line input. 

**Immediate validation.** This is validation done right inside your handler. Examples include making sure that the argument can be converted to a required data type, is one of the expected choices, is a valid filename etc. See [[Reporting errors from handlers]] and [[Parsing common data types]] for more information on how to do these. 

Immediate validation has some limitations, however, with structural constraints such as "if this option is specified then that one must be specified also" or "these options are mutually exclusive". Since handlers are invoked sequentially, as the parser processes the command line, the code in the handler only knows about its own input and "what happened before" but not "what will be coming next". So while you can, with lots of effort, enforce something like "if foo is specified then bar must not be" inside the handlers for "foo" and "bar", doing so is tedious and error prone. 

**Aggregate validation**, on the other hand, is the one that is performed _after_ all the command line was processed and has visibility into everything. It is most useful to enforce structural and inter-argument constraints. 

Argum provides a simple and extensible framework for aggregate validation. 

## Validators

To perform aggregate validation you add one or more _validators_ to a parser. A validator is a function object that takes one argument of type `const ValidationData &` (or `const WValidationData &`) and returns a boolean value. If it returns true, the validation is successful. Otherwise, validation is considered to have failed and a `Parser::ValidationError` is thrown.
All added validators are executed in turn after parser finishes processing the command line. (You can observe that this means that their outcomes are logically AND-ed).

This might seem to be very simple but where the power comes from is the fact that, being boolean predicates, validators can be combined into compound expressions using Boolean algebra.

While you can, if desired, write your own custom validators there is a large number of pre-defined validators provided that should (hopefully) cover most common scenarios. The predefined validators for options are returned by functions listed below. In all of them, `name` stands for the option's _main name_, e.g. the first argument of the `Option` constructor (see [[Defining Options]])

| Function                                 | Semantics 
| --------------------                     | -------------
| `optionPresent(name)`                    | the option was specified at least once. equivalent to `optionOccursAtLeast(name, 1)`
| `optionAbsent(name)`                     | the option was not specified
| `optionOccursAtLeast(name, count)`       | number of option occurrences >= count
| `optionOccursAtMost(name, count)`        | number of option occurrences <= count
| `optionOccursMoreThan(name, count)`      | number of option occurrences > count
| `optionOccursLessThan(name, count)`      | number of option occurrences < count
| `optionOccursExactly(name, count)`       | number of option occurrences == count
| `optionDoesntOccurExactly(name, count)`  | number of option occurrences != count

Similarly for positionals the following functions exist. Here `name` stands for the `Positional` constructor argument (see [[Positional Arguments]])

| Function                                     | Semantics 
| --------------------                         | -------------
| `positionalPresent(name)`                    | the positional was specified at least once. equivalent to `positionalOccursAtLeast(name, 1)`
| `positionalAbsent(name)`                     | the positional was not specified
| `positionalOccursAtLeast(name, count)`       | number of positional occurrences >= count
| `positionalOccursAtMost(name, count)`        | number of positional occurrences <= count
| `positionalOccursMoreThan(name, count)`      | number of positional occurrences > count
| `positionalOccursLessThan(name, count)`      | number of positional occurrences < count
| `positionalOccursExactly(name, count)`       | number of positional occurrences == count
| `positionalDoesntOccurExactly(name, count)`  | number of positional occurrences != count

All of these return validators of an unspecified type. These (and any other) validators can be combined using the following expressions

| Expression                                   | Semantics 
| --------------------                         | -------------
| `!validator`                                 | negation. E.g. `!optionPresent(name)` is equivalent to `optionAbsent(name)`
| `oppositeOf(validator)`                      | same as `!validator` but spelled out
| `v1 && v2`                                   | AND of both validators just like the operator implies
| `allOf(v1, v2, ...)`                         | same as `&&` but allows more than 2 arguments
| `v1 \|\| v2`                                 | OR of both validators just like the operator implies
| `anyOf(v1, v2, ...)`                         | same as `\|\|` but allows more than 2 arguments
| `noneOf(v1, v2, ...)`                        | same as `!anyOf(v1, v2, ...)`. True if none of v1, v2, ... is true
| `onlyOneOf(v1, v2, ...)`                     | true if one and only one of v1, v2, ... is true. Note that this is equivalent to XOR only for 2 operands
| `oneOrNoneOf(v1, v2, ...)`                   | true if either exactly one or none of the v1, v2, ... is true
| `allOrNoneOf(v1, v2, ...)`                   | true if either all or none of the v1, v2, ... is true

The final piece of the puzzle is the parser's `addValidator(validator, errorMessage)` method. It takes two arguments: the validator and the error message to produce if validation fails. The need for custom error message for the user is why you usually might want multiple separate `addValidator` calls rather than a single call with all validators `&&`-ed together.

With these described, let's see some applications.

## Groups and mutual exclusion

Mutual exclusion and grouping - features that require special facilities in many other libraries - are really easy. 
Here is an example.

```cpp
parser.add(Option("-a1"));
parser.add(Option("-a2"));
parser.add(Option("-a3"));
parser.add(Option("-b1"));
parser.add(Option("-b2"));
parser.add(Option("-b3"));
parser.addValidator(
    oneOrNoneOf(
        anyOf(optionPresent("-a1"), optionPresent("-a2"), optionPresent("-a3")),
        anyOf(optionPresent("-b1"), optionPresent("-b2"), optionPresent("-b3"))
    ), 
    "option groups (-a1, -a2, -a2) and (-b1, -b2, -b3) are mutually exclusive"
);
```

Note the usage of `oneOrNoneOf` rather than `onlyOneOf` above. It allows for _neither_ group to be specified - usually what you want with options. Use `onlyOneOf` if one of the groups must be present.

Running this results in:

```console
$ ./prog
$ ./prog -a1
$ ./prog -a1 -a2
$ ./prog -a1 -b2
invalid arguments: option groups (-a1, -a2, -a2) and (-b1, -b2, -b3) are mutually exclusive
Usage: ./prog [-a1] [-a2] [-a3] [-b1] [-b2] [-b3] [--help]
```

## If this, then that

Rules like "if this option is specified, then that also must be" are pretty common in complicated command lines. You can concisely code this as:

```cpp
parser.add(Option("-a1"));
parser.add(Option("-a2"));
parser.add(Option("-b1"));
parser.add(Option("-b2"));
parser.addValidator(
    !optionPresent("-a1") || optionPresent("-b1"), 
    "if -a1 is specified then -b1 must be specified also"
);
```

This uses the Boolean algebra identity that `if (a) b` being equivalent to `!a || b`.
Running it produces:

```console
./prog -a1                                            
invalid arguments: if -a1 is specified then -b1 must be specified also
Usage: ./prog [-a1] [-a2] [-b1] [-b2] [--help]
```

Of course, if you prefer you could have coded the above with an explicit `if` like this:

```cpp
parser.addValidator([](const ValidationData & data) {
        if (optionPresent("-a1")(data))
            return optionPresent("-b1")(data);
        return true;
    },
    "if -a1 is specified then -b1 must be specified also"
);
```

## Custom conditions

Finally, let's see how validators can be used to enforce completely custom condition that has nothing to do with argument presence.
Here is an example that enforces both positional arguments being either files or directories:

```cpp
filesystem::path src;
filesystem::path dst;

parser.add(
    Positional("source").
    help("Source file or directory. Must exist").
    handler([&](const string_view & value) { 
        src = value;
}));
parser.add(
    Positional("destination").
    help("Destination file or directory. Must exist and be a file"
         " if the source is a file and a directory if the source is a directory").
    handler([&](const string_view & value) { 
        dst = value;
}));
parser.addValidator([&](const ValidationData &) {
        return exists(src);
    },
    "source must exist"
);
parser.addValidator([&](const ValidationData &) {
        return exists(dst);
    },
    "destination must exist"
);
parser.addValidator([&](const ValidationData &) {
        auto srcIsDir = is_directory(src);
        auto dstIsDir = is_directory(dst);
        return (srcIsDir && dstIsDir) || (!srcIsDir && !dstIsDir);
    },
    "either both source and destination must be files or both must be directories"
);
```

 