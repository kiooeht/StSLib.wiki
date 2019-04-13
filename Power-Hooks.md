Interface Name | Description
--- | ---
OnReceivePowerPower | Hook for when a buff/debuff is applied to the owner.
OnCardDrawPower | Hook for when a card is drawn.
InvisiblePower | Not a hook, makes a power not appear in a creature's list of powers.
HealthBarRenderPower | Not a hook, allows powers to render on the hp bar like Poison.
OnLoseTempHpPower | Hook for when the owner loses Temporary HP.
OnLoseBlockPower | Hook for when the owner loses Block.
OnMyBlockBrokenPower | Hook for when the owner's block is completely broken.
BetterOnApplyPowerPower | An improvement to the onApplyPower hook. Allows you to negate the power being applied.
TwoAmountPower | Not a hook, allows a power to have two numbers on it.
NonStackablePower | Not a hook, allows the same power to non stack and choose when to stack or not stack.
BetterOnExhaustPower | An improvement to the onExhaust hook. Includes what CardGroup the card comes from and works for powers on monsters.
OnPlayerDeathPower | Hook for when the player dies. Can stop the player from dying.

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