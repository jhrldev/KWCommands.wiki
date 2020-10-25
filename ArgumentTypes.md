Now that you've declare your own argument, lets understand ArgumentTypes, an important component of KWCommands.

### Argument types

Argument types configures the argument parsing behavior, there are some builtin Argument Types: SingleArgumentType, ListArgumentType, PairArgumentType, and so on. The responsibility of ArgumentType is to define:

- ArgumentParser: Converts ArgumentInput into a defined Object.
- Possibilities: Provides the possibilities of input of the ArgumentType.
- defaultValue: The default value of argument, if the argument is absent.
- InputType: The type of argument input.
