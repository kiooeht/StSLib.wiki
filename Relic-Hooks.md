Interface Name | Description
--- | ---
ClickableRelic | Gives a relic right-click to activate functionality.
OnChannelRelic | Hook for when an Orb is Channeled.
BetterOnLoseHpRelic | An improvement to the onLoseHp hook. Includes the DamageInfo and allows you to change the damage amount.
BetterOnUsePotionRelic | An improvement to the onUsePotion hook. Includes what potion was used.
SuperRareRelic | Think Rare isn't rare enough? Make your relic super rare!
OnReceivePowerRelic | Hook for when a buff/debuff is applied to the player.
OnAfterUseCardRelic | Mirrors the AbstractPower hook `onAfterUseCard` to relics

For any of these, add them as an interface your relic implements.
```Java
public class MyRelic extends AbstractRelic implements OnChannelRelic
{
    ...
    @Override
    public void onChannel(AbstractOrb orb)
    {
        ...
    }
}
```