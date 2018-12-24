Interface Name | Description
--- | ---
OnReceivePowerPower | Hook for when a buff/debuff is applied to the owner.
OnCardDrawPower | Hook for when a card is drawn.
InvisiblePower | Not a hook, makes a power not appear in a creature's list of powers.
HealthBarRenderPower | Not a hook, allows powers to render on the hp bar like Poison.
OnLoseTempHpPower | Hook for when the owner loses Temporary HP.
OnLoseBlockPower | Hook for when the owner loses Block.

For any of these, add them as an interface your power implements.
```Java
public class MyPower extends AbstractPower implements OnReceivePowerPower
{
    ...
    @Override
    public boolean onReceivePower(AbstractPower power, AbstractCreature target, AbstractCreature source)
    {
        ...
    }
}
```