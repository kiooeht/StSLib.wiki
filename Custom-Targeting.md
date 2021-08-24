In some cases, you may want a card that you can aim (targeting arrow) at something other than an enemy.
This is what custom targeting is for.

Three things are required.
1. A TargetingHandler.
2. A CardTarget enum.
3. Registering your custom targeting.

For an example, this is an implementation of targeting the player or an enemy, which you can use if it happens to be what you need.
https://github.com/kiooeht/StSLib/blob/master/src/main/java/com/evacipated/cardcrawl/mod/stslib/cards/targeting/SelfOrEnemyTargeting.java#L23

At the top, you can see
```
    @SpireEnum
    public static AbstractCard.CardTarget SELF_OR_ENEMY;
```
This is the CardTarget for this handler.

To properly create a [TargetingHandler](https://github.com/kiooeht/StSLib/blob/master/src/main/java/com/evacipated/cardcrawl/mod/stslib/cards/targeting/TargetingHandler.java), you need these things:
```
    /* Assigns the current target to a card.
     * Can be stored in a SpireField on the card, or if this targeting is exclusively for your own cards, you could store it in your card class.
     * After this, you just need to access it from wherever it is stored in the use method.
     */
    public abstract void lockTarget(AbstractCard c);

    public abstract void updateHovered(); //Update/check what valid target is currently hovered
    public abstract void clearHovered(); //Clear current target when leaving targeting mode
    public abstract boolean hasTarget(); //Whether a valid target is hovered
```

Everything else is optional. Some of it for keyboard input support, and some of it for visuals.

In sts, targeting works in two steps.
First, while you're dragging the card and aiming the arrow, it tracks what target you're currently hovering.
Then, when you release, the card is queued with that currently hovered target.

So, the first step is to create a tracking variable in your class that extends `TargetingHandler` to store the currently hovered target.
You can see this [here](https://github.com/kiooeht/StSLib/blob/master/src/main/java/com/evacipated/cardcrawl/mod/stslib/cards/targeting/SelfOrEnemyTargeting.java#L36) in the example.

Next, is the `updateHovered` method. This is the method that actually will check the possible targets to see what's currently hovered.
In [this](https://github.com/kiooeht/StSLib/blob/master/src/main/java/com/evacipated/cardcrawl/mod/stslib/cards/targeting/SelfOrEnemyTargeting.java#L49) case, the targets are the player or an enemy, so it checks those and stores the first one that's hovered.

Then there's the [clearHovered](https://github.com/kiooeht/StSLib/blob/master/src/main/java/com/evacipated/cardcrawl/mod/stslib/cards/targeting/SelfOrEnemyTargeting.java#L70) and [hasTarget](https://github.com/kiooeht/StSLib/blob/master/src/main/java/com/evacipated/cardcrawl/mod/stslib/cards/targeting/SelfOrEnemyTargeting.java#L44) methods. These are very simple, simply clearing the tracking variable and checking whether there's anything currently hovered respectively.

The last one is `lockTarget`. Since we can't change the use method itself, we need another way to pass the final target to the card when it's used.
In the case of the example, it uses a [SpireField on AbstractCard] (https://github.com/kiooeht/StSLib/blob/master/src/main/java/com/evacipated/cardcrawl/mod/stslib/cards/targeting/SelfOrEnemyTargeting.java#L30) to store the target, which can be accessed from that SpireField in the `use` method of the card, directly or using this [convenience method](https://github.com/kiooeht/StSLib/blob/master/src/main/java/com/evacipated/cardcrawl/mod/stslib/cards/targeting/SelfOrEnemyTargeting.java#L32).

If you're only expecting to use this custom targeting for your own cards, I would instead recommend having a variable in your own card abstract to store it in rather than adding an unnecessary field to all cards.

Then the last step: registering it. This can be done at basically any time, but `postInitialize` is a good option.
You can see this [here](https://github.com/kiooeht/StSLib/blob/master/src/main/java/com/evacipated/cardcrawl/mod/stslib/StSLib.java#L61); register your `CardTarget` and an instance of your `TargetHandler`.

For an example of how a card would actually use this custom targeting:

First, it would need to use the `CardTarget`. Set the card's CardTarget to your defined enum like you would with any other targeting option.
Then, in the `use` method, access where you've stored the card's target. In the case of `SelfOrEnemyTargeting`, it might look like
```
    public void use(AbstractPlayer p, AbstractMonster m) {
        AbstractCreature target = SelfOrEnemyTargeting.getTarget(this);

        if (target == null)
            target = AbstractDungeon.player;

        addToBot(new GainBlockAction(target, p, this.block));
    }
```

I recommend always including a null check, for safety. It's hard to guarantee that the card won't get played through some unusual method that doesn't target it, such as Mayhem, which only assigns a random monster target. In the future, maybe I'll add support to generate a random target for cases like this.