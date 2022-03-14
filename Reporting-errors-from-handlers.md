What should your option or positional argument handler do if it discovers a problem with the positional value? The canonical way of handling such situation is to throw an exception. This will abort `parse()` call and let you handle the exception outside of it. To plug in into existing haling you already have you should throw an object directly or indirectly derived from `ParsingException`. The most convenient base class for any kind of validation errors is `Parser::ValidationError`. 

As an example consider a positional argument that must be a filename with ".jpg" extension. Here is how to report incorrect filename immediately during parsing:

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

Running this with invalid input produces

```console 
./prog filename.gif
invalid arguments: invalid destination extension, must be ".jpg"
Usage: ./prog [--help] destination
```

Of course, you aren't limited to this way of handling errors. As an alternative, you can throw your own exception and handle it differently, or perhaps store the fact that error occurred somewhere and report it after parsing is complete. 

## Further Reading
[[Parsing common data types]] \
[[Validation]]

