Your dungeon class needs to fullfill a few requirements:
* It needs to be extended from actlikeit.dungeons.CustomDungeon
* It requires 3 constructors. One for initialization, one for encountering it anew, and one for loading a savefile from it
* Have a method that returns the Scene

# The constructors
This is a rather simple task, and more just needed so the gears in the background can turn than.
```java
public class YOURACT extends CustomDungeon {
    public static final String ID = MyAct.makeID("YOURACT"); //From the main mod file for best practices
    private static final UIStrings uiStrings = CardCrawlGame.languagePack.getUIString(ID);
    public static final String[] TEXT = uiStrings.TEXT;
    public static final String NAME = TEXT[0];

    public YOURACT() {
        super(NAME : String, ID : String);
    }

    public YOURACT(CustomDungeon cd, AbstractPlayer p, ArrayList<String> emptyList) {
        super(cd, p, emptyList);
    }
    public YOURACT(CustomDungeon cd, AbstractPlayer p, SaveFile sf) {
        super(cd, p, sf);
    }
}
```
This is the most barebones version of a custom act you can have. There are more super constructors available if you wish to change more parameters:
```java

    public CustomDungeon(String NAME, String ID, boolean genericEvents)
    /**
     * this boolean determins if the one-time events you can encounter in various acts, like the nasty potion shop lady event
     * can be encountered in your act. It is default "true".
    */

    public CustomDungeon(String NAME, String ID, String eventImg)
    /**
     * This string is the filepath to the modal where event images and text are displayed on
     * The default is "images/ui/event/panel.png" from the basegame.
    */

    public CustomDungeon(String NAME, String ID, String eventImg, boolean genericEvents)
    //Allows setting both of those at the same time.

    public CustomDungeon(String NAME, String ID, String eventImg, boolean genericEvents, int weakpreset, int strongpreset, int elitepreset)
    /**
     * The previous 2 options plus 3 combat-relevant options.
     * weakpreset determins how many "weak"-classified encounters you get before you start encountering stronger ones. Default is 2.
     * strongpreset is the number of "strong"-classified encounters the game prepares for the entire act. Default is 12.
     * elitepreset is the same for elite battles.
    */
```

For example, if you wanted to change the amount of weak encounters to 3, it would look like this.
```java
public class Gensokyo extends CustomDungeon {
    public static final String ID = Gensokyo.makeID("Gensokyo");
    private static final UIStrings uiStrings = CardCrawlGame.languagePack.getUIString(ID);
    public static final String[] TEXT = uiStrings.TEXT;
    public static final String NAME = TEXT[0];

    public Gensokyo() {
        super(NAME, ID, "images/ui/event/panel.png", true, 3, 12, 10);
    }

    public Gensokyo(CustomDungeon cd, AbstractPlayer p, ArrayList<String> emptyList) {
        super(cd, p, emptyList);
    }
    public Gensokyo(CustomDungeon cd, AbstractPlayer p, SaveFile sf) {
        super(cd, p, sf);
    }
    ...
}
```

# The scene
It's an unfortunate necessity, just like the 2 extra constructors.
```java
    ...
    @Override
    public AbstractScene DungeonScene() {
        return new YOURSCENE();
    }
    ...
```

# Music

### To set your main music theme for your act, add the following to your main constructor:
```java
    public YOURACT() {
        ...
        this.setMainMusic("FILEPATH_OF_YOUR_MUSICFILE.ogg");
        ...
    }
```

# Optional things
```java
    public String getBodyText() {
        return "blablabla";
    }
    public String getOptionText() {
        return "blablabla";
    }
    public String getAfterSelectText() {
        return "blablabla";
    }

    public String getActNumberText() {
        return "Act 9001";
    }
```
Overriding these methods allows you to customize the act-choice event.
* getBodyText(): The text displayed in the Textbox of the event. The basegame acts do provide their own 1-2 sentences, so don't overdo it even though you have plenty of space.
* getOptionText(): This is what is written on the button after "[Your Act Name] ".
* getAfterSelectText(): After selecting your act, if this String is not empty, the textbox will be refilled with whatever you specify here.
* getActNumberText(): The "Act X" that usually displays when entering a new act. By default when replacing act 1-3 uses the basegame's localization and The Ending's "Final Act" text for any other actnumber.

By default these are all empty. So no text in the textbox, only "[Your Act Name]" on the button, and it immediatly goes to your act after clicking it.

```java
    @Override
    protected void initializeLevelSpecificChances() {
        shopRoomChance = 0.05F;
        restRoomChance = 0.12F;
        treasureRoomChance = 0.0F;
        eventRoomChance = 0.22F;
        eliteRoomChance = 0.08F;
        smallChestChance = 50;
        mediumChestChance = 33;
        largeChestChance = 17;
        commonRelicChance = 50;
        uncommonRelicChance = 33;
        rareRelicChance = 17;
        colorlessRareChance = 0.3F;
        if (AbstractDungeon.ascensionLevel >= 12) {
            cardUpgradedChance = 0.25F;
        } else {
            cardUpgradedChance = 0.5F;
        }

    }
```
This method determins the random chances of ... stuff happening in your act. Written here are the default values. You can override the method and put in your own as you see fit.

```java
    @Override
    protected ArrayList<String> generateExclusions() {
        ArrayList<String> retVal = new ArrayList<>();
        switch (monsterList.get(monsterList.size() - 1)) {
            case "Spheric Guardian":
                retVal.add("Sentry and Sphere");
                break;
            case "3 Byrds":
                retVal.add("Chosen and Byrds");
                break;
            case "Chosen":
                retVal.add("Chosen and Byrds");
                retVal.add("Cultist and Chosen");
                break;
        }
        return retVal;
    }
```
This method lets you put constraints on the **first** encounter after the weak encounters have been exhausted. The returned encounternames **can't** be the first strong encounter. Example above is provided by The City from the basegame.

```java
    ...
    @Override
    public void makeMap() {
        ...
    }
    ...
```
Here you can create a custom map for your act. Examples of how to make a custom map can be found in the basegame's _The Ending_ act, in _The Animator_ mod, or the _Pale of the Ancients_ mod.
If this method is not overridden, it uses the basegame method _AbstractDungeon.generateMap()_.

```java
    ...
    @Override
    public void Ending() {
        ...
    }
```
When this method is overridden, the run ends after this act. Anything that you want to happen in your own ending needs to be put into this Ending() method. An example can be found in the _Pale of the Ancients_ mod.
(Note that this feature is only available if your act is at least act number 3. Everything still functions normally in Endless as the Ending() method is not called in Endless mode.)


```java
    @Override
    protected void initializeShrineList() {
        //shrineList is a static variable in AbstractDungeon
        shrineList.add("Match and Keep!");
    }
```
Here you can add the shrines that can pop up in the event rooms. By default it uses the shrinelist of the city.

# Optional things in the main constructor

### To set additional music you wish to use in particular scenarios:
```java
    public YOURACT() {
        ...
        this.addTempMusic("UNIQUE_ID", "FILEPATH_OF_ANOTHER_MUSICFILE.ogg");
        ...
    }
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
           The act will also be available in Endless mode regardless.
When you enter a custom act through the keydoor, you will lose your 3 keys.
Approaching the heart will be an option at the end of every act after 3, but you can only go to "the ending" if you have all 3 keys.
```java
    public YOURACT() {
        ...
        this.finalAct = true;
        ...
    }
```

### If you want your act to start off with an event:
(Note: if no event is specified and your act replaces the Exordium, you will start with the Neow event in your act)
```java
    public YOURACT() {
        ...
        this.onEnterEvent(YOUR_EVENT.class);
        ...
    }
```

### Conveniently adding enemy encounters:
Note that this registers the encounter and assigns it at the same time, with no check if it has been registered before.
```java
    public YOURACT() {
        ...
        //For a weak encounter
        addMonster(String ENCOUNTER_ID, (optional) String ENCOUNTER_NAME, () -> THE ACTUAL MONSTERS, (optional) float WEIGHT);
        //For a strong encounter
        addStrongMonster(String ENCOUNTER_ID, (optional) String ENCOUNTER_NAME, () -> THE ACTUAL MONSTERS, (optional) float WEIGHT);
        //For an elite
        addEliteEncounter(String ENCOUNTER_ID, (optional) String ENCOUNTER_NAME, () -> THE ACTUAL MONSTERS, (optional) float WEIGHT);
        //For a boss
        addBoss(String ENCOUNTER_ID, (optional) String ENCOUNTER_NAME, () -> THE ACTUAL MONSTERS, String MAPICON, String MAPICON_OUTLINE);
        ...
    }
```
