As described in the [[summary of settings|Syntax-Description#summary-of-settings]] Argum parser can be configured to understand option syntax different from the default. 

To configure a `Parser` pass it a `Parser::Settings` object in the constructor. You can create `Parser::Settings` in multiple ways.

* Use factory methods for [[pre-defined configurations|Syntax-Description#pre-defined-configurations]]:
  ```cpp
  Parser parser1(Parser::Settings::commonUnix()); //this is the default
  Parser parser2(Parser::Settings::unixLongOnly());
  Parser parser3(Parser::Settings::windowsShort());
  Parser parser4(Parser::Settings::windowsLong());
  ```
* Use pre-defined factory methods and tweak their output
  ```cpp
  //add + as a valid short option prefix
  Parser parser(Parser::Settings::commonUnix().addShortPrefix('+'));
  ```
* Build it from scratch
  ```cpp
  Parser parser(Parser::Settings()
      .addLongPrefix("::", ":")  
      .addShortPrefix('+', '_')
      .addShortPrefix('/', '&')
      .addValueDelimiter('|')
      .addValueDelimiter('*')
      .addOptionTerminator("^^", "%%")
  );
  ```

Note that each call to `addLongPrefix` or `addShortPrefix` adds a new equivalence set. Thus in the last example `+` and `_` are equivalent and so are `/` and `&`.

When multiple prefixes are equivalent you can add an option to the parser using either of them.

```cpp
Parser parser(Parser::Settings::windowsShort()); //`-` and `/` are equivalent in this syntax

parser.add(Option("/c").handler([]() {
    cout << "encountered /c\n";
}));
```

Using this:

```console
$ ./prog -c
encountered /c
$ ./prog /c
encountered /c
```
