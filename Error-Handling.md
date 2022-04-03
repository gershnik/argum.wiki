## General

Argum can operate in 3 modes selected at compile time:

* Using exceptions (this is the default). In this mode parsing errors produce exceptions.
* Using expected values, with exceptions enabled. In this mode parsing errors are reported via `Expected<T>` return values. This class similar to proposed `std::expected` or `boost::outcome`. Trying to access a `result.value()` when it contains an error throws an equivalent exceptions. This mode is enabled via `ARGUM_USE_EXPECTED` macro.
* With exceptions disabled. In this mode expected values used as above but trying to access a `result.value()` when it contains an error calls `std::terminate`. This mode can be manually enabled via `ARGUM_NO_THROW` macro. On Clang, GCC and MSVC Argum automatically detects if exceptions are disabled during compilation and switches to this mode. 

Note that these modes only affect handling of _parsing_ errors. Logic errors such as passing incorrect parameters to configure parser always `assert` in debug and `std::terminate` in non-debug builds.

Also note that, unless you are building with exceptions disabled, various standard library facilities may throw exceptions (e.g. `std::bad_alloc`) that will propagate out of `Parser` methods.

## Error/Exception Safety 

Whether you use exceptions or expected values Argum's parser provides the following safety guarantees:
 
* Non-const methods of parser provide **basic** safety guarantee. If an exception is thrown/error returned the only safe thing to do is to destroy the parser object. (There is no `clear` or `reset` method to bring it to a known state).
* Const methods, notably `parse`, provide **strong** safety guarantee. If an exception is thrown the state of the parser is unchanged

## Expected Values

Since there is currently no standard expected value type, Argum uses its own. It is called `BasicExpected<Char, T>` where `Char` argument specifies the character type for the errors it can hold and `T` is the expected type. For convenience, as usual, there are two typedefs: `Expected<T>` and `WExpected<T>` that use `char` and `wchar_t` respectively. In what follows we will use `Expected` as a shorthand for either of these. Here is how to use it:





