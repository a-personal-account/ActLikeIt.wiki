To add your own enemy encounters, refer to [the basemod wiki](https://github.com/daviscook477/BaseMod/wiki/Custom-Monsters).

# Registering your act
```java
    @Override
    public void receivePostInitialize() {
        ...
        YOURACTHERE act = new YOURACTHERE(...);
        act.addAct(TheCity.ID);
        //or
        CustomDungeon.addAct(TheCity.ID, new YOURACTHERE(...));
        ...
    }
```
This way, your act is placed at the same actnumber as The City (act 2).
That means after finishing the Exordium, you get an event that lets you choose if you want to go to the city, or to your act. Another option to choose a random act at this level will also be displayed.

# Optional things in receivePostInitialize()
### To set your main music theme for your act:
```java
        act.setMainMusic("FILEPATH_OF_YOUR_MUSICFILE.ogg");
```

### And to set additional music you wish to use in particular scenarios:
```java
        act.addTempMusic("UNIQUE_ID", "FILEPATH_OF_ANOTHER_MUSICFILE.ogg");
```
To then play your situational music:
```java
        AbstractDungeon.getCurrRoom().playBgmInstantly("UNIQUE_ID");
```
If you want this to play during an elite fight, you need a custom monster, and put the above in its usePreBattleAction() method.
```java
    public void usePreBattleAction() {
        ...
        AbstractDungeon.getCurrRoom().playBgmInstantly("UNIQUE_ID");
    }
```

### If you want your act to require the 3 keys to the ending:
Sidenotes: This only works when you have access to the door, so only when replacing act 4 or higher.
When you enter a custom act through the keydoor, you will lose your 3 keys.
Approaching the heart will be an option at the end of every act after 3, but you can only go to "the ending" if you have all 3 keys.
```java
    @Override
    public void receivePostInitialize() {
        ...
        act.finalAct = true;
        ...
    }
```

### If you want your act to start off with an event:
(Note: if no event is specified and your act replaces the Exordium, you will start with the Neow event in your act)
```java
    @Override
    public void receivePostInitialize() {
        ...
        act.onEnterEvent(YOUR_EVENT.class);
        ...
    }
```
