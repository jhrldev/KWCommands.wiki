# Reflection

Reflection is simplest and cleanest way of creating commands:

```java
public void foo() {
    CommandManager commandManager = new CommandManagerImpl();
    CommandProcessor processor = Processors.createCommonProcessor(commandManager);
    ReflectionEnvironment reflection = new ReflectionEnvironment(commandManager);

    // Using Link and Invokable to avoid try-catch in lambda
    Function1<Class<?>, Object> f = aClass -> Links.ofInvokable(Invokables.fromConstructor(aClass.getConstructors()[0])).invoke();

    reflection.registerCommands(reflection.fromClass(Play.class, f, this), this);

    InformationProviders informationProviders = new InformationProvidersImpl();

    informationProviders.registerInformation(SPEAKER_INFO_ID, (Speaker) System.out::println,
            TypeInfo.of(Speaker.class), null);

    processor.handle(processor.process(Collections3.listOf("play", "a", "c"), this), informationProviders);
}


public enum Instrument {
    A, B, C
}


public enum Music {
    A,
    B,
    C
}

public interface Speaker {
    void speak(String s);
}

@Cmd(name = "play", description = "Play a music on a instrument")
public static class Play {

    @CmdHandler
    public void play(@Arg("music") Music music,
                     @Arg("instrument") Instrument instrument,
                     @Info Speaker speaker) {
        speaker.speak(String.format("Playing %s on %s", music.name().toLowerCase(), instrument.name().toLowerCase()));
    }

}
```

You can also use `@Cmd` on functions/methods, `@Arg` in fields of classes to use them as argument of classes. `@Require` to specify requirements and use can also use `Information<>` type, like `@Info Information<Speaker> speaker` instead of `@Info Speaker speaker`.