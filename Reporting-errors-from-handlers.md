What should your option or positional argument handler do if it discovers a problem with the positional value? There are two possible ways of doing so:
* Throw an exception. This is only available if you are using exceptions mode (see [[Error Handling]])
* Return an `[W]Expected<void>` value. This is available in all modes though it is less efficient when using exceptions (your error return will be simply converted to an exception).

Using either approach will stop `parse()` call and let you handle the exception/error outside of it. If using exceptions, to plug in into the existing error handling machinery you already have anyway it is probably best to throw an object of class directly or indirectly derived from `ParsingException`. Of course, using `Expected` forces you to use error derived from `ParsingException` anyway.
The most convenient base class for any kind of validation errors is `Parser::ValidationError`. 

As an example consider a positional argument that must be a filename with ".jpg" extension. Here is how to report incorrect filename immediately during parsing using an exception:

```cpp
std::filesystem::path destination;
...
parser.add(
    Positional("destination").
    help("destination file"). 
    handler([&](const std::string_view & value) { 
        destination = value;
        if (destination.extension().string() != ".jpg")
            throw Parser::ValidationError("invalid destination extension, must be \".jpg\"");
}));
```

and here is the equivalent using expected value

```cpp
std::filesystem::path destination;
...
parser.add(
    Positional("destination").
    help("destination file"). 
    handler([&](const std::string_view & value) -> Expected<void> { 
        destination = value;
        if (destination.extension().string() != ".jpg")
            return Expected<void>(Failure<Parser::ValidationError>, "invalid destination extension, must be \".jpg\"");
        return {};
}));
```

Running either with invalid input produces

```console 
./prog filename.gif
invalid arguments: invalid destination extension, must be ".jpg"
Usage: ./prog [--help] destination
```

Of course, you aren't limited to this way of handling errors. As an alternative, you can throw your own exception and handle it differently, or perhaps store the fact that error occurred somewhere and report it after parsing is complete. 

## Further Reading
[[Error Handling]] \
[[Parsing common data types]] \
[[Validation]]

