This isn't a separate class, this all happens in your main modfile's receivePostInitialize method.
```java
    @Override
    public void receivePostInitialize() {
        YOURACT act = new YOURACT();

        
        act.addMonster("YOUR_UNIQUE_ENCOUNTERID_HERE",
                "ENCOUNTERNAME(Optional)", () -> new MonsterGroup(new AbstractMonster[]{
                        new Byrd(-400.0F, 0.0F),
                        new Byrd(-200.0F, 0.0F)
                }), CustomDungeon.Monstertype.Weak);
        /**
         * This would add a weak encounter containing two Byrds from the city.
         * Normally, you'd have to register your encounterIDs to your monstergroup callbacks in basemod, but this function does that for you.
         * So no additional work required to add this particular encounter. The same applies to all encounters added this way.
         * You generally want a small amount of these, 3 or 4.
        */

        act.addMonster("A_DIFFERENT_ENCOUNTERID_HERE",
                () -> new MonsterGroup(new AbstractMonster[]{
                        new Byrd(-400.0F, 0.0F),
                        new Byrd(-200.0F, 0.0F),
                        new Byrd(0.0F, 0.0F),
                        new Byrd(200.0F, 0.0F)
                }), CustomDungeon.Monstertype.Strong);
        /**
         * This would add a strong encounter containing four Byrds from the city. This is straightforward, isn't it?
         * You generally want a medium amount of these, like between 6 and 10.
        */


        act.addMonster("ANOTHER_ENCOUNTERID_BE_CREATIVE",
                () -> new MonsterGroup(new AbstractMonster[]{
                        new GremlinNob(-200.0F, 0.0F),
                        new GremlinNob(0.0F, 0.0F),
                        new GremlinNob(200.0F, 0.0F)
                }), CustomDungeon.Monstertype.Elite);
        /**
         * This would add an elite encounter made of three Gremlin Nobs. That sounds fun, doesn't it?
         * A small amount of these suffices. The basegame makes due with 3 per act.
        */


        act.addBoss("YET_ANOTHER_ENCOUNTERID",
                () -> new MonsterGroup(new Automaton()), "Filepath_to_what_will_be_displayed_on_the_map.png", "Filepath_to_what_will_be_displayed_on_the_mapOutline.png");
        /**
         * And that is how to add a boss to your act. This would add The City's Automaton as a boss to your dungeon.
         * As for how to make an outline image from a regular one, please refer to how the basegame does it.
        */

        ...
    }
```
# Registering your act
```java
    @Override
    public void receivePostInitialize() {
        ...
        act.addAct(TheCity.ID);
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
