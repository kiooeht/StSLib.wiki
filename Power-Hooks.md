Interface Name | Description
--- | ---
OnReceivePowerPower | Hook for when a buff/debuff is applied to the owner.
InvisiblePower | Not a hook, makes a power not appear in a creature's list of powers.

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