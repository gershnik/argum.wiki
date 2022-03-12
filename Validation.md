There are two ways in which your code will often need to perform additional validation of the command line input. 

**Immediate validation.** This is validation done right inside your handler. Examples include making sure that the argument can be converted to a required data type, is one of the expected choices, is a valid filename etc. See [[Reporting errors from handlers]] and [[Parsing common data types]] for more information on how to do these. 

Immediate validation has some limitations, however, with structural constraints such as "if this option is specified then that one must be specified also" or "these options are mutually exclusive". Since handlers are invoked sequentially, as the parser processes the command line, the code in the handler only knows about its own input and "what happened before" but not "what will be coming next". So while you can, with lots of effort, enforce something like "if foo is specified then bar must not be" inside the handlers for "foo" and "bar", doing so is tedious and error prone. 

**Aggregate validation**, on the other hand, is the one that is performed _after_ all the command line was processed and has visibility into everything. It is most useful to enforce structural and inter-argument constraints. 

Argum provides a simple and extensible framework for aggregate validation. 

## Validators

To perform aggregate validation you add one or more _validators_ to a parser. A validator is a function object that takes one argument of type `const ParsingValidationData<Char> &` and returns a boolean value. If it returns true, the validation is successful. Otherwise, validation is considered to have failed and a `Parser::ValidationError` is thrown.
All added validators are executed in turn after parser finishes processing the command line. (You can observe that this means that their outcomes are logically AND-ed).
This might seem to be very simple but where the power comes from is the fact that, being boolean predicates, validators can be combined into compound expressions using Boolean algebra.



 