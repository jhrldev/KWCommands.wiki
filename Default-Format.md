
***
Default format of KWCommands. This format may change between versions, we will keep a changelog here.

## Commands

| Key          | Data type | Description                           |
| ------------ | --------- | ------------------------------------- |
| name         | string    | Name of the command                   |
| description  | string    | Description of command (what it does) |
| alias        | string[]  | Aliases to command                    |
| arguments    | object[]  | Arguments of command (see below)      |
| requirements | object[]  | Requirements of command (see below)   |
| requiredInfo | object[]  | Required information ids (see below)  |
| handler      | string    | Qualified name of command handler¹     |
| subcommands  | object[]  | Sub commands (this format)            |

## Arguments

| Key             | Data type | Description                                                |
| --------------- | --------- | ---------------------------------------------------------- |
| id              | string    | Argument identification                                     |
| name?           | string    | Argument name (set to id if not specified)                  |
| optional        | boolean   | Whether the argument is optional or not                    |
| requirements    | object[]  | Argument requirements (see below)                          |
| requiredInfo    | object[]  | Required information ids (see below)                       |
| validator       | string    | Qualified name of validator of argument input¹              |
| transformer     | string    | Qualified name of transformer of argument input to object¹  |
| possibilities   | string    | Qualified name of possibilities function of argument input¹ |
| handler         | string    | Qualified name of handler of argument value¹                |


## Requirements

| Key             | Data type | Description                                                |
| --------------- | --------- | ---------------------------------------------------------- |
| info            | object    | Required information id (see below)                        |
| infoType        | string    | Qualified name of information type (issue #4)               |
| tester¹         | string    | Qualified name of requirements tester                       |
| data            | string    | Required data                                              |

## Information id

| Key             | Data type | Description                                                |
| --------------- | --------- | ---------------------------------------------------------- |
| tags            | string[]  | Tags used to identify information                          |
| id              | string    | Qualified name of information id¹                           |

## Ref

`¹` - Qualified names are resolved to class, using `ClassResolver`, or `ClassLoader` if the first fails.
`?` - Optional

## Example

```json
{
  "name": "register",
  "description": "Registers the user",
  "handler": "my.test.RegisterCommandHandler",
  "arguments": [
    {
      "name": "name",
      "type": "String"
    },
    {
      "name": "email",
      "type": "String",
      "validator": "my.test.EmailValidator"
    }
  ],
  "requiredInfo": [
    {
      "tags": ["player"], "id": "my.test.Player"
    }
  ]
}
```