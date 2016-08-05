DLx coding styles largely follow those laid out in the AirBnB style guides for [JavaScript](https://github.com/airbnb/javascript) and [Ruby](https://github.com/airbnb/ruby). Linters for the DLx style guides are available [here](https://github.com/digitallinguistics/assets/tree/master/stylesheets):

Deviations from and additions to the AirBnB guide are as follows:
* [Using iterators is fine.](https://github.com/airbnb/javascript#iterators--nope) They can be useful for asynchronous flow control.
* [Using generators is fine.](https://github.com/airbnb/javascript#generators--nope)
* [Only use shortcuts or syntax tricks if the code remains readable.](https://github.com/airbnb/javascript#comparison--shortcuts) This helps make your code more [self-documenting](https://www.sitepoint.com/self-documenting-javascript/#dontusesyntaxtricks).
* [Blocks may have padding](https://github.com/airbnb/javascript#whitespace--padded-blocks) if they are more than one line, but if they consist of just one line, no padding is necessary.
* [ES6 getters/setters are okay](https://github.com/airbnb/javascript#accessors--no-getters-setters), but should be used sparingly, and perform simple functions without side effects. Do not use them for validation (consider using Proxy instead).
* Use at least one space after colons in object literals. Multiple spaces are fine if you'd like to align values for readability, but avoid doing this if it makes for extra long lines, or creates extremely large indents.
* Order things alphabetically whenever sensible, or group items into logical collections and then order alphabetically.
* Do not use `ALL_CAPS` for constants. Use regular `camelCase`.
* Do not use `console` methods when developing for the browser. (They are fine for Node, however.)
* Write [self-documenting code](https://www.sitepoint.com/self-documenting-javascript/) whenever possible.

How to work with these guidelines:
* Individual rules can be ignored on a line-by-line basis at the discretion of the programmer by using inline configuration comments (e.g. `// eslint-disable-line init-declarations`). This forces the programmer to explicitly document that they have considered the rule, and decided not to abide by it in that instance.
* ESLint rules that only raise a warning (as opposed to an error) are merely preferences, and can be ignored (with good justification) without adding an inline comment.
* ESLint rules that raise an error should not be ignored without adding an inline comment. It is strongly recommended that developers adhere to error-level rules whenever possible.
* If you think the stylesheet needs to be changed, and is too strict/lax for a certain rule, [open an issue for discussion](https://github.com/digitallinguistics/dlx-org/issues).