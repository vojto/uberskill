# General Programming
## ✨ Simplicity
1. Always pick the simpler solution requiring less code.
2. Don't prematurely try to handle all edge cases. Start with the simpler solution and ask the user whether they want to handle specific edge cases before introducing complexity.
***
## 🧩 Classes
Prefer a class when related operations share state, especially when a function returns nested functions that capture that state. Give each step a named method. Keep standalone calculations as simple functions.
***
## 🔎 Helper Names
Start every helper function or method name with a verb that describes what it does. Reserve noun phrases for the values it returns.
Every helper that filters a collection must start with Ruby’s `select` or `reject`. Name what it keeps with `selectNonEmptyTranscripts()` or what it excludes with `rejectEmptyTranscripts()`. A name like `speechSegments()` omits the action. Follow the language’s casing conventions and keep using its built-in filtering methods.
***
## ❓ Boolean Naming
All booleans should be prefixed with `is`, `was`, `wants`, `has`, or a similar predicate prefix. This applies to booleans in code and database fields.
Example: use `wantsAutoUpdate` instead of `autoUpdate`.
***
## 🪵 Logging
1. When I ask you to add logging to debug a specific problem, add only the minimum needed to debug the issue. Don't add extra log messages just for good measure.
