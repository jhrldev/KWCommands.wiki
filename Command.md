# Commands

Simple command:

```java
Command command = Command.builder()
        .name(CommandName.name("play"))
        .description("Play a music on instrument")
        .handler((commandContainer, informationProviders, resultHandler) -> {
                System.out.println("...");
                return Unit.INSTANCE;
         })
        .build();
```

Let register and test it:

```java
CommandProcessor processor = Processors.createCommonProcessor();
Command command = Command.builder()
        .name(CommandName.name("play"))
        .description("Play a music on instrument")
        .handler((commandContainer, informationProviders, resultHandler) -> {
            System.out.println("...");
            return Unit.INSTANCE;
        })
        .build();

processor.getCommandManager().registerCommand(command, this);
processor.handle(processor.process(Collections3.listOf("play"), null), InformationProvidersVoid.INSTANCE);
```

Prints: `...`

You can also provide aliases for the command through `alias` function.

## Arguments

### Simple enum argument

```java
Command command = Command.builder()
        .name(CommandName.name("play"))
        .description("Play a music on instrument")
        .handler((commandContainer, informationProviders, resultHandler) -> {
            System.out.println("...");
            return Unit.INSTANCE;
        })
        .addArgument(Argument.<Music>builder()
                .id("music")
                .type(TypeInfo.of(Music.class))
                .validator(new EnumValidator<>(Music.class))
                .transformer(new EnumTransformer<>(Music.class))
                .handler((argumentContainer, commandContainer, informationProviders, resultHandler) -> {
                    System.out.printf("Playing %s%n", argumentContainer.getValue().name());
                    return Unit.INSTANCE;
                })
                .build())
        .build();

public enum Music {
    A,
    B,
    C
}
```

You are not limited to enum arguments, arguments require at least one `id`, a `type`, and a `validator` that is a predicate that test a argument value string and a `transformer` function that converts argument string into a value. So you can provide your own `validator` and `transformer` to construct any type of data.

Argument handlers are invoked before command handler, so registering and dispatching command you output:

```
Playing A
...
```

## Information

Sometimes you need to provide some values to command handlers that may vary on each dispatch, so `InformationProviders` provide a way to do that.

- Information.Id
  - Identification of information, used to retrieve the information later.
- Value
  - Value to provide

```java
private static final Information.Id SPEAKER_INFO_ID = new Information.Id(Speaker.class, new String[]{"speaker"});

InformationProviders manager = new InformationProvidersImpl();

manager.<Speaker>registerInformation(SPEAKER_INFO_ID, System.out::println, TypeInfo.of(Speaker.class), null);
```

Now we will access the information in listener:

```java
Information<Speaker> speakerInfo = informationProviders.findOrEmpty(SPEAKER_INFO_ID, TypeInfo.of(Speaker.class));
if (!speakerInfo.isEmpty()) {
    speakerInfo.getValue().speak("...");
}
```

You can also add this information as required, if the information is not present, command will not be dispatched.

```java
command.builder()
    ...
    .addRequiredInfo(new RequiredInformation(SPEAKER_INFO_ID, TypeInfo.of(Speaker.class)))
    ...
```

Provided information:

```java
manager.registerInformationProvider(InformationProvider.Companion.safeFor(TypeInfo.of(Speaker.class), (id, type) -> {
    if (id.getId() == Speaker.class)
        return new Information<>(id, System.out::println, type, null).cast();
    return null;
}));
```

Because that lambdas can not be used with generic methods, the `InformationProvider` should be implemented, or you can use `safeFor` and `unsafe` factory methods. The `safeFor` filter only request of information of the same type as the provided as `first argument` (in this case `TypeInfo.of(Speaker.class)`), the `unsafe` only converts the input function to the `InformationProvider` interface.

## Requirements

Requirements are conditions that must be met, and only if they are met, command is dispatched. Requirements depends on `Information`, and have a `RequirementTester` that tests `required value` against `information value`, and returns true if the `Requirement` is met.

Simple requirement example:

```java
final Information.Id LIST_INFO_ID = new Information.Id(List.class, new String[]{"list"});
final TypeInfo<List<String>> LIST_INFO_TYPE = new AbstractTypeInfo<List<String>>() {};

RequirementTester<List<String>, Boolean> tester = (requirement, information) ->
        information.getValue().isEmpty() == requirement.getRequired();

Requirement<List<String>, Boolean> req = new Requirement<>(false, LIST_INFO_ID, LIST_INFO_TYPE,
        TypeInfo.of(Boolean.TYPE), tester);
```

You can specify requirements on constructor of `Command` and `Argument` or using `addRequirement` function of `Builder`. Remember that `Information` must be provided/registered or command will not be dispatched.

## Result

Result is the class used to store result of command handling, this include missing information and unsatisfied requirements, the `Result` instance is returned by the `handle` function of `CommandProcessor`.