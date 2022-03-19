As described in the [[summary of settings|Syntax-Description#summary-of-settings]] Argum parser can be configured to understand option syntax different from the default. 

To configure a `Parser` pass it a `Parser::Settings` object in the constructor. You can create `Parser::Settings` in multiple ways.

* Use pre-defined factory methods:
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

