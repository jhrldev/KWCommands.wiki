It is time to understand ArgumentTypes, one of the most important aspect of KWCommands.

# Argument types

Argument types configures the argument parsing behavior, there are some builtin Argument Types: SingleArgumentType, ListArgumentType, PairArgumentType, and so on. The responsibility of ArgumentType is to define:

- ArgumentParser: Converts ArgumentInput into a defined Object.
- Possibilities: Provides the possibilities of input of the ArgumentType.
- defaultValue: The default value of argument, if the argument is absent.
- InputType: The type of argument input.
- type: The target value type that argument translates to.

## SingleArgumentType

**Evaluates into a single value**. In other words, it requests only one argument that matches the `ArgumentParser` constraints and translates into only one value. The SingleArgumentType is the default for the majority of `ArgumentTypes` provided by `CommonArgTypesKt`.

## ListArgumentType

**Evaluates into a list of values that respects ArgumentParser constraints**. This is used when you want more than one value of the specific `ArgumentType`, lets take the example of [Basics](https://github.com/JonathanxD/KWCommands/wiki/Basics) and change it a bit:

```java
public class KwDocsArgTypes {

    public static void main(String[] args) {
        CommandProcessor processor = Processors.createCommonProcessor();
        Command command = Command.builder()
                .name("play")
                .addAlias("request")
                .description(Text.of("Request a song"))
                .staticArguments()
                .addArgument(Argument.builder()
                        .name("song")
                        .argumentType(
                                new ListArgumentType<>(
                                        CommonArgTypesKt.enumArgumentType(Music.class),
                                        TypeInfo.builderOf(List.class).of(Music.class).buildGeneric()
                                )
                        )
                        .build()
                )
                .build()
                .handler((commandContainer, informationProviders, resultHandler) -> {
                    List<String> songs = commandContainer.<List<Music>>getArgumentValue("song").stream()
                            .map(it -> it.name().toLowerCase())
                            .collect(Collectors.toList());

                    System.out.printf("...Requested songs: %s ...%n", String.join(", ", songs));
                    return Unit.INSTANCE;
                })
                .build();


        processor.getCommandManager().registerCommand(command, new KwDocsArgTypes());

        processor.parseAndDispatch("play this is beautiful", null, InformationProvidersVoid.INSTANCE);

    }

}
```

Output: `...Requested songs: this, is, beautiful ...`

ListArgumentType will continue to evaluate the argument until it does not respect the constraints of the `ArgumentParser` anymore.

## MapArgumentType

MapArgumentType uses an `ArgumentType` as a key and another `ArgumentType` as a value, providing a way to have key-value pair arguments, lets tweak your example again:

```java
public class KwDocsArgTypes {

    public static void main(String[] args) {
        CommandProcessor processor = Processors.createCommonProcessor();
        Command command = Command.builder()
                .name("play")
                .addAlias("request")
                .description(Text.of("Request a song"))
                .staticArguments()
                .addArgument(Argument.builder()
                        .name("song")
                        .argumentType(
                                new MapArgumentType<>(
                                        CommonArgTypesKt.enumArgumentType(Music.class),
                                        CommonArgTypesKt.enumArgumentType(CoverAuthor.class),
                                        TypeInfo.builderOf(Map.class).of(Music.class, CoverAuthor.class).buildGeneric()
                                )
                        )
                        .build()
                )
                .build()
                .handler((commandContainer, informationProviders, resultHandler) -> {
                    List<String> songs = commandContainer.<Map<Music, CoverAuthor>>getArgumentValue("song").entrySet().stream()
                            .map(it -> "\\" + it.getKey().name().toLowerCase() + "\\ covered by '" + it.getValue().name().toLowerCase() + "'")
                            .collect(Collectors.toList());

                    System.out.printf("...Requested songs: %s ...%n", String.join(", ", songs));
                    return Unit.INSTANCE;
                })
                .build();


        processor.getCommandManager().registerCommand(command, new KwDocsArgTypes());

        processor.parseAndDispatch("play {this=master, is=in, beautiful=cover}", null, InformationProvidersVoid.INSTANCE);

    }

}
```

Output: `...Requested songs: \this\ covered by 'master', \is\ covered by 'in', \beautiful\ covered by 'cover' ...`.

MapArgumentType provides an easy way of having key-value pair argument. Also, instead of `=` you could use `:`, but they are the only supported types of assignment of key-value for Maps. Also you could use `"` and `'` for providing strings with spaces, for example:

```java
processor.parseAndDispatch("register user {name='User name', email='test@test.test', 'Total time spent'='0m'}", null, InformationProvidersVoid.INSTANCE);
```

This applies not only to `MapArgumentType`, but for other ArgumentTypes too (even the custom ones, which we will discuss later on this guide).

## ComplexMapArgumentType

Now lets talk about something a bit more complex, ComplexMapArgumentType (as the name states). The last one ArgumentType we seen, only allows a key and a value of one type, in other words, if you define an ArgumentType X for key, keys could only be of this type, the same applies to value, but sometimes we want to have key and value of different types, is here were ComplexMapArgumentType takes into action.

It is not really Complex as it says, in actually, it uses a List of PairArgumentType which defines the allowed key-value pair ArgumentTypes, lets see it in action:

```java
public class KwDocsComplexMapArgTypes {

    public static void main(String[] args) {
        CommandProcessor processor = Processors.createCommonProcessor();
        Command command = Command.builder()
                .name("play")
                .addAlias("request")
                .description(Text.of("Request a song"))
                .staticArguments()
                .addArgument(Argument.builder()
                        .name("song")
                        .argumentType(
                                new ComplexMapArgumentType<>(
                                        Arrays.asList(
                                                ArgumentTypeKt.pairArgumentType(
                                                        CommonArgTypesKt.enumArgumentType(Music.class),
                                                        CommonArgTypesKt.stringArgumentType()
                                                ),
                                                ArgumentTypeKt.pairArgumentType(
                                                        CommonArgTypesKt.stringArgumentType(),
                                                        CommonArgTypesKt.getIntArgumentType()
                                                )
                                        ),
                                        TypeInfo.builderOf(Map.class).of(Object.class, Object.class).buildGeneric()
                                )
                        )
                        .build()
                )
                .build()
                .handler((commandContainer, informationProviders, resultHandler) -> {
                    List<String> songs = commandContainer.<Map<Object, Object>>getArgumentValue("song").entrySet().stream()
                            .map(it -> {
                                if (it.getKey() instanceof Music) {
                                    return String.format("Music '%s': %s", ((Music) it.getKey()).name().toLowerCase(), it.getValue());
                                } else {
                                    return String.format("Word '%s' appears %s times", it.getKey(), it.getValue());
                                }
                            })
                            .collect(Collectors.toList());

                    for (String song : songs) {
                        System.out.printf("... %s ...%n", song);
                    }
                    return Unit.INSTANCE;
                })
                .build();


        processor.getCommandManager().registerCommand(command, new KwDocsComplexMapArgTypes());

        processor.parseAndDispatch("play {beautiful='You are a beautiful beauty command lib', beaut=2}", null, InformationProvidersVoid.INSTANCE);

    }

}
```

Output:
```
... Music 'beautiful': You are a beautiful beauty command lib ...
... Word 'beaut' appears 2 times ...
```

`ComplexMapArgumentType` could cover most of the cases where you need to have more than one type of key or value (or both), the only drawback is that, if `ComplexMapArgumentType` is used to cover too much cases, unexpected behaviors could happen, such as having more than one pair of key-value ArgumentType that could translate the same argument (you could call it a conflict), only one of them will translate, and the other will left with nothing, which could be unexpected. Also, `ComplexMapArgumentType` does not have mechanisms to set that some key-value ArgumentType pair is required in order to command execute, for these cases, a custom ArgumentType must be implemented.


## Custom ArgumentType

Implementing a custom ArgumentType is not hard, but must be made with care, lets say that you want to translate a Map into a Java Object, for example, you want to take this from a command line: `register user {name=...,email-..., age=...}` and create an object of the following type:

```java
public class User {
    private String name;
    private String email;
    private int age;

...
}
```

Yes, you could use `ComplexArgumentType`, but it will not allow you to take advantage of all features of KWCommands, such as error handling and command completion, so lets implement our own ArgumentType to translate this.