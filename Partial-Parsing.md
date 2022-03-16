Sometimes, when your command line utility wraps and invokes another, it's desirable to only partially parse command line. That is process arguments meant for your utility in the beginning and pass the rest to the wrapped one.

Argum supports this scenario via `parseUntilUnknown` method of the `Parser` class. Unlike regular `parse` it, as the name implies, successfully finishes parsing when it encounters an unknown option or an unexpected positional argument. The rest of the command line arguments are returned as `std::vector<std::string>`.

You might ask why a vector of strings rather than an index of the next argument or some such? The reason for this is that short command like options can be "coalesced" into one. For example if you have two options `-a` and `-c` they can be both specified as `-ac`. If, for example, `-a` is a known one and `-c` is unknown the method needs a way to return `-c` as the remaining part.

It is also important to not that apart from stopping at the unknown rather than throwing an exception `parseUntilUnknown` does everything else just like regular `parse`. This includes running validation on the arguments it processed. 

Here is an example of a utility that does partial processing

