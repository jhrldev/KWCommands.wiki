# Repo

[jitpack](https://jitpack.io/#JonathanxD/KWCommands)

# Basic classes

## Command manager

Command manager is responsible to manager commands and command owners.

```java
CommandManager manager = new CommandManagerImpl();
```

###### Registering commands

```java
manager.registerCommand(commandInstance, this);
```

###### Un-registering commands

```java
manager.unregisterCommand(commandInstance, this);
```

###### Un-registering all commands of a owner

```java
manager.unregisterAllCommandsOfOwner(this)
```

###### Arguments

`commandInstance` is the instance of the command, that will be explained soon, and `this` is the command owner, must be a non-`null` reference.


###### Find command and get command

There are two types of command "query" functions, `findCommand` and `getCommand`.

- `findCommand`
  - Finds the command in registered commands or in sub-commands

- `getCommand`
  - Finds the command only in registered commands.
  
There is a variant of `getCommand` that accepts `String[] path`, this finds command based on a path, which the first element of path is the main command, the second is the sub-command of main command, the third is the sub-command of the last command found (sub-command of sub-command of main command), and so on.


## Command processor

Command processor is responsible to transform command string list into command instances, and to sending these instances to `handlers` and `processors`.


###### Process

Process command string and transform into a list of processed command instances.

```java
processor.process(Collections3.listOf("c", "v"), null)
```

Where the first argument is the command string list, and the second argument is the owner of the commands, if `null`, then processor will ignore command owner, if defined to an instance, the processor will only match commands that was registered with the same *reference* provided to `process`. You may also prefer `processWithOwnerFunction` that allows a function to be used to determine command owner based on

###### Handle

Handle processed command instances and dispatch them to `handlers` and `processors`. Also checks requirements.

```java
processor.handle(process, InformationProvidersVoid.INSTANCE);
```

Where first argument is the list of processed commands, and the second argument is the information manager, atm we will use a void manager (a manager that does literally nothing).