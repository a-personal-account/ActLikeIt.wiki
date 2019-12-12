To add your own enemy encounters, refer to [the basemod wiki](https://github.com/daviscook477/BaseMod/wiki/Custom-Monsters). Everything there that works for the basegame acts will also work for the custom acts.

# Registering your act
```java
    @Override
    public void receivePostInitialize() {
        ...
        CustomDungeon.addAct(2, new YOURACTHERE(...));
        //or
        CustomDungeon.addAct(CustomDungeon.THECITY, new YOURACTHERE(...));
        //or
        CustomDungeon.addAct(TheCity.ID, new YOURACTHERE(...));
        ...
    }
```
This way, your act is placed at the same actnumber as The City (act 2).
That means after finishing the Exordium, you get an event that lets you choose if you want to go to the city, or to your act. Another option to choose a random act at this level will also be displayed.
