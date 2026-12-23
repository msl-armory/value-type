# Architecture

ValueTypes is one small .NET library of contracts for types that wrap a primitive. You implement the contracts, and the library supplies one helper. The [README](README.md) explains the approach and shows a complete wrapper.

## Parts

- **`IParse<TSelf>`**: `Parse` turns text into a `Result<TSelf>`. Any type can implement it, including a record made of several parts.
- **`IValueType<TSelf, TValue>`**: the contract for a struct that wraps one primitive. It extends `IParse<TSelf>` with `Checked`, `Unchecked` and `Value`, and with equality and comparison.
- **`ITryParse<TSelf>`**: adds the `TryParse` method that ASP.NET Core's parameter binding looks for.
- **`ValueParser`**: the standard body for `TryParse`, written over `Parse`.

The library depends on [MSL.Results](https://github.com/msl-armory/result) for `Result<T>`.

## Tests

`tests/ValueTypes.Tests` tests the contracts through a sample wrapper, and holds the architecture tests. `tests/Architecture.Testing` holds the shared architecture rules.

## Design decisions

- **A rejection is a value.** `Parse` and `Checked` return a `Result`, so a caller can collect every error from several inputs.
- **Validation lives in `Checked`.** `Parse` converts the text to the primitive and defers to it, so the rules exist once.
- **`Unchecked` is explicit.** It skips validation, and its name puts the caller's claim in writing.
- **The members are static and abstract.** They resolve through the type parameter at compile time, without reflection.
- **`TryParse` is optional.** Binding from a route is a transport concern, so only the types that need it implement `ITryParse<TSelf>`.
